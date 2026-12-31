## Overview

The Tegra fragment shader ISA is not as straight forward as [[Vertex Shader ISA]].

The fragment shader is separated into five different instruction streams:
* PSEQ - fetching data from the memory and feeding it to the pipeline as registers data or instructions
* MFU - multi-function unit, varying interpolate and special functions
* TEX - texture lookups
* ALU - arithmetic logic unit
* DW - writing to the output surface / buffers

The different units seems to be synchronized by separate timing streams.

#### Instructions flow

| Sequence: |   1  |  2  |  2  |  2  |  3  |  4  |  4  |  4  |  5 |
|----------:|:----:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:--:|
|  Stage 1: | PSEQ |     |     |     |     |     |     |     |    |
|  Stage 2: |      | MFU | MFU | MFU |     |     |     |     |    |
|  Stage 3: |      |     |     |     | TEX |     |     |     |    |
|  Stage 4: |      |     |     |     |     | ALU | ALU | ALU |    |
|  Stage 5: |      |     |     |     |     |     |     |     | DW |

## Program sequencer

PSEQ controls recirculation of pixel over the fragment shader pipeline. This allows a shader to be split into multiple chunks, uploaded and executed sequentially. Row/global registers and pixel state survive across chunks.

Patents:
- https://www.google.com/patents/US8411096
- https://www.google.com/patents/US8659601

## Instructions scheduling

Patent: https://www.google.com/patents/US8856499

The instruction schedule specifies the number of MFU instructions or ALU instruction packets (with an ALU packet encoding up to 4 scalar instructions, see below) executed by the respective stage, with a count of 0 being a NOP (see below).

There are two scheduling streams, one for ALU packets and one for MFU instructions. The ALU schedule has narrow and wide format; the wide format is used on GPU version 0x35. The MFU schedule uses the narrow format. The maximum count depends on the scheduling format (see encodings below).

`alu_buffer_size` specifies the number of batches in an ALU group. The parameter determines the number of row-registers available to each thread and affects how many threads can be scheduled concurrently.

| ALU buffer size | Available row-registers |
|----------------:|:------------------------|
|               1 | R0 ... R3               |
|               2 | R0 ... R7               |
|               3 | R0 ... R11              |
|               4 | R0 ... R15              |

The schedule must contain a whole number of ALU buffer groups. If the final group is incomplete, it needs to be padded with empty batches to complete the group.

### Encoding

#### SCHED (narrow)

| Bits | Meaning |
|-----:|:--------|
| 2..7 | Address |
| 0..1 | Count   |

#### WIDE\_SCHED (wide)

|   Bits | Meaning |
|-------:|:--------|
| 29..31 | Unknown |
| 23..28 | ???     |
| 16..22 | Address |
| 11..15 | ???     |
|  8..10 | Count   |
|   0..7 | ???     |

### Fields

`Count` is the number of entries to execute, where an entry is either an MFU instruction or an ALU instruction packet. If Count is 0, then the pipeline stage is NOP, however still takes 1 clock cycle.

`Address` is the number of entries pushed before the first entry to execute, so unit[Address] ... unit[Address + Count - 1] will be executed, where unit stands for MFU or ALU. The driver schedules a single MFU instruction with a count of 1.

The `Unknown` field is always set to `0x7` for WIDE\_SCHED.

## Registers

Registers / embedded constants can either be treated as one FP20 register, or two FX10 values. Their encoding is like so:

### FP20

The FP20 format is similar to [IEEE 754 FP32](https://en.wikipedia.org/wiki/Single-precision_floating-point_format) and [IEEE 754 FP16](https://en.wikipedia.org/wiki/Half-precision_floating-point_format), but with both range and precision somewhere in the middle of the two.

|   Bits | Meaning     |
|-------:|:------------|
|     19 | Sign        |
| 13..18 | Exponent    |
|  0..12 | Significand |

This means that there's a 14 bit significand, with 13 bits explicitly stored. A 6 bit exponent gives an exponent bias of 31, with a minimum exponent value of -31, and a maximum exponent value of 32. The exact value 2^-31 has the same encoding as zero; values slightly above it are representable. The format has no infinities, NaNs, or denormals.

### FX10

The FX10 format is similar to [most signed fixed-point formats](https://en.wikipedia.org/wiki/Fixed-point_arithmetic), using 10 bits of storage, and a scaling-factor of 1/256.

This means we have a minumum value of -4.0, and a maximum value of ~3.996.

## ALU instruction word encoding

The ALU instructions comes in packets of 3 or 4 scalar instructions (the fourth instruction can be traded for embedded constants). Ordinary row-register writes are not forwarded between scalar slots; the `recv` modifier replaces operand C with the preceding slot's result. Slot 0 receives from slot 3.

|   Bits | Meaning                  |
|-------:|:-------------------------|
| 62..63 | opcode                   |
|     61 | send                     |
|     60 | recv                     |
|     59 | addition disable         |
| 57..58 | scale result             |
|     56 | saturate result          |
| 54..55 | condition code           |
| 47..53 | destination register     |
|     46 | write high subregister   |
|     45 | write low subregister    |
| 32..44 | operand A                |
| 19..31 | operand B                |
|  6..18 | operand C                |
|   0..5 | operand D                |

The destination modifiers are applied in this order:

1. Scale
2. Saturate to 0.0..1.0 range
3. Condition-code evaluation

#### ALU buffer and pixel packet:

Patent: https://www.google.com/patents/US7710427

#### ALU embedded constants:

Patent: https://www.google.com/patents/US8775777

Unlike a regular ALU instruction, the ALU3 instruction words, constituting immediate constants, shouldn't be swapped. Constant is either one fp20 or two fx10.

|   Bits | Meaning              |
|-------:|:---------------------|
| 44..63 | Immediate constant 2 |
| 24..43 | Immediate constant 1 |
|  4..23 | Immediate constant 0 |

#### Opcodes:

| opcode | Mnemonic | Meaning            | pseudo-code            |
|-------:|:--------:|:-------------------|:-----------------------|
|      0 |    MAD   | Multiply-Add       | A * B + C * D          |
|      1 |    MIN   | Minimum            | min(A * B, C * D)      |
|      2 |    MAX   | Maximum            | max(A * B, C * D)      |
|      3 |   CSEL   | Compare and select | (A < 0) ? B : (C * D)  |

The results of the operations are truncated towards zero rather than rounding to the nearest number. MAD is non-fused: the multiplication result is truncated to FP20 before the addition.

Multiple writes to the same part of a destination register within one ALU packet produce undefined results.

#### Scale result:

| Value | Factor |
|------:|:-------|
|     0 | 1      |
|     1 | 2      |
|     2 | 4      |
|     3 | 0.5    |

#### Condition code:

The conditional operation is applied to the ALU's result, so the final result is either 0.0 (false) or 1.0 (true).

| Value | Meaning                  |
|------:|:-------------------------|
|     0 | no comparison            |
|     1 | zero                     |
|     2 | greater than zero        |
|     3 | greater or equal to zero |

#### Condition registers:

The condition register comprises two fixed10 values, 0.0 or 1.0. In order to write a value to the condition register, the destination register should be selected to the condition register 64..71. To write to the higher part of the condition register, "write high subregister" bit needs to be set; otherwise lower part will be written regardless of the "write low subregister" bit state.

    Condition register stored value = !!(ALU result)

Looks like ALU can address up to 2 source CR's in one ALU[0-3] sub-instruction.

Condition-register writes are not visible to subsequent instructions in the same execution batch.

#### Kill register:

Non-zero value written to the KILL register discards the fragment, zero keeps it alive and doesn't resurrect the killed fragment. Destination register write mask (low/high halves) is ignored.

#### Position registers:

The position registers contain window coordinates with a fixed 8192.0 bias. This bias places the values in the exponent range needed by the ALU's FP normalization path. The origin is top-left.

    pos.x = 8192 + frag.x
    pos.y = 8192 + (target_height - 1) - frag.y

#### Operands (A, B, C):

|  Bits | Meaning               |
|------:|:----------------------|
| 12..6 | register selector     |
|     5 | sub-register selector |
|     4 | fixed10 minus one     |
|     3 | fixed10               |
|     2 | absolute value        |
|     1 | negate                |
|     0 | scale by two          |

The source modifiers are applied in this order:

1. Scale by two
2. Fixed10 minus one
3. Absolute value
4. Negate

#### Operand D:

|   Bits | Meaning                            |
|-------:|:-----------------------------------|
|      5 | register selector (0 = rB, 1 = rC) |
|      4 | sub-register selector              |
|      3 | fixed10 minus one                  |
|      2 | enable                             |
|      1 | absolute value                     |
|      0 | fixed10                            |

Operand D doesn't have a full register selector. Instead, it reuses the register selected for operand B or operand C. If D is disabled, the value 1.0 is used.

The source modifiers are applied in the same order as for A, B and C, except there's no negate or scale by two.

#### Registers:

Patents:
* https://www.google.com/patents/US7659909
* https://www.google.com/patents/US8599208

|  Value | Meaning                 |
|-------:|:------------------------|
|  0..15 | row registers           |
| 16..23 | global registers        |
| 24..27 | ALU result registers    |
| 28..30 | embedded constants      |
|     31 | lowp vec2(0, 1)         |
| 32..63 | uniform registers       |
| 64..71 | condition registers     |
|     72 | fragment x-position     |
|     73 | fragment y-position     |
|     74 | primitive coverage (?)  |
|     75 | polygon face            |
|     76 | kill (discard) fragment |

Register 75 contains the primitive winding in the low FX10 half.

#### ALU result registers

`alu0..alu3` are pipeline latches.

Reading `aluN` returns slot N's result from the preceding packet in the same group. The first packet reads the last packet's result.

When a group contains only one packet, each slot can read the other slots' results, but not its own.

Do not rely on row-register writes to pass values between ALU packets in the same batch.

#### Result accumulation:

Patent: https://www.google.com/patents/US8521800

When "recv" is set, operand C is replaced with the preceding slot's result. When "send" is set, the slot also routes its result as shown below.

|       | recv            | send             |
|-------|-----------------|------------------|
| ALU0: | ALU0 += ALU3    | No action        |
| ALU1: | ALU1 += ALU0    | ALU0 += ALU1     |
| ALU2: | ALU2 += ALU1    | ALU0 += ALU2     |
| ALU3: | ALU3 += ALU2    | ALU2 += ALU3     |

Both paths are packet-local; no value is transferred across packet boundaries.

#### Addition disable

When bit "addition disable" is set, the Multiply-Add operation turns into two multiplies. The fx10 result of each multiply goes to the low/high subregisters of the destination register.

| write high subregister | write low subregister | destination low | destination high |
|:----------------------:|:---------------------:|:---------------:|:----------------:|
|            1           |           0           |       C\*D      |        A\*B      |
|            0           |           1           |       A\*B      |        C\*D      |

## MFU instruction word encoding

The MFU unit can fetch and interpolate 4 component vectors per instruction and/or evaluate scalar special functions. Based on [this design](http://pctuning.tyden.cz/ilustrace3/soucek/g80/paper-164.pdf).

|   Bits | Meaning   |
|-------:|:----------|
| 61..63 | ???       |
| 58..60 | selector  |
| 54..57 | opcode    |
| 43..53 | mul1      |
| 32..42 | mul0      |
| 28..31 | ???       |
| 21..27 | var3      |
| 14..20 | var2      |
|  7..13 | var1      |
|   0..6 | var0      |

| selector | SFU input               | SFU output        |
|---------:|:------------------------|:------------------|
|     0..3 | row register 0..3       | row register 0..3 |
|        4 | perspective denominator | none              |
|     5..7 | ???                     | none              |

The SFU result is also available to the MFU multipliers through their `SFU result` source, independently of the `SFU output` setting above.

| opcode | Mnemonic | Meaning                      | pseudo-code   |
|-------:|:--------:|:-----------------------------|:--------------|
|      0 |    NOP   | No operation                 |               |
|      1 |    RCP   | Reciprocal                   | 1.0 / x       |
|      2 |    RSQ   | Reciprocal square root       | 1.0 / sqrt(x) |
|      3 |    LG2   | Logarithm base 2             | log2(x)       |
|      4 |    EX2   | Exponent base 2, second step | pow(2.0, x)   |
|      5 |   SQRT   | Square root                  | sqrt(x)       |
|      6 |    SIN   | Sine, second step            | sin(x)        |
|      7 |    COS   | Cosine, second step          | cos(x)        |
|      8 |    FRC   | Fractional value             | x - floor(x)  |
|      9 |  PREEX2  | Exponent base 2, first step  | pow(2.0, x)   |
|     10 |  PRESIN  | Sine, first step             | sin(x)        |
|     11 |  PRECOS  | Cosine, first step           | cos(x)        |

In the pseudo-code above, x is the value read from the input named in the `selector` field, and the result is written according to the selector (see above).

PREEX2, PRESIN and PRECOS each perform only part of the operation. The final result is available only after the corresponding EX2, SIN or COS instruction has finished. The result of the PRE variants is undocumented.

`perspective denominator` is 2^16 / W, where W is the interpolated clip-space W coordinate.

#### var0..3:

The varying id corresponds to the TRAM component: var0 is TRAM.x, var1 is TRAM.y, var2 is TRAM.z, var3 is TRAM.w.

| Bits | Meaning                  |
|-----:|:-------------------------|
| 3..6 | TRAM index to fetch from |
| 1..2 | opcode                   |
|    0 | saturate                 |

| opcode | Mnemonic | Meaning                        |
|-------:|:--------:|:-------------------------------|
|      0 |   NOP    | No operation                   |
|      1 |   VAR1   | Interpolate one float20 value  |
|      2 |   VAR2   | Interpolate two fixed10 values |

#### mul0..1

| Bits  | Meaning              |
|------:|:---------------------|
| 8..10 | destination register |
|  4..7 | source register 1    |
|  0..3 | source register 0    |

##### mul0..1 destination registers:

| Value | Meaning            |
|------:|:-------------------|
|     0 | no write           |
|  1..3 | barycentric weight |
|  4..7 | row register 0..3  |

##### mul0..1 source registers:

The SFU result is evaluated first and is available to use by MUL's via "SFU result" register.

|  Value | Meaning                 |
|-------:|:------------------------|
|   0..3 | row register 0..3       |
|   4..9 | ???                     |
|     10 | SFU result              |
|     11 | barycentric coef 0      |
|     12 | barycentric coef 1      |
|     13 | 1.0                     |
| 14..15 | ???                     |

#### Interpolation

The barycentric interpolation weights are the MUL's results written to the "barycentric weight" destination register. The weight w0 (related to the first triangle vertex - the "barycentric coef 0" source register) is hardwired to the result of the mul0, the second vertex w1 ("barycentric coef 1" source register) to the mul1. Again, only destination "barycentric weight" registers are hardwired, "barycentric coef" sources are not. The third vertex weight is derived from the w0 and w1 as "1.0 - w0 - w1". The SFU operation should be `RCP`, with `selector` set to `perspective denominator`.

	barycentric weight = barycentric coef * rcp(perspective denominator)

Both interpolation weights (bar0 and bar1) must be set before the varying fetch.

#### Fragment w component

The r4 register contains the perspective correct interpolated reciprocal clip-space w, scaled by 2^16. It is available to the first scheduled MFU instruction.

#### Fragment z component

The position export carries clip-space z and w in the z and w lanes of the linked row. Window-space depth is `(z / w) * depth_scale + depth_bias`, using the viewport's depth scale and bias.

## TEX instruction word encoding

The TEX instruction takes the texture coordinates and LOD value from the first row of the pixel packet (i.e. R0-R3 registers) and writes the sampled data to that first row as well.

|   Bits | Meaning                               |
|-------:|:--------------------------------------|
| 14..31 | ???                                   |
|     13 | explicit LOD                          |
|     12 | enable LOD bias                       |
|     11 | ???                                   |
|     10 | enable                                |
|   6..9 | ???                                   |
|      5 | sampled data destination regs select  |
|      4 | texcoords / LOD regs select           |
|   0..3 | sampler index                         |

If LOD bias is enabled, the value from the LOD register is added to the computed LOD.

If explicit LOD is enabled, the value from the LOD register overwrites the computed LOD instead.

If both LOD bias and explicit LOD are enabled, LOD bias wins.

The `sampler index`-field selects a bound sampler state. Texture dimensions, format and sampling parameters are properties of the associated state, not fields in the TEX instruction.

#### Texture coordinates and LOD registers select:

The texture coordinate components (S, T, R) and LOD are loaded from the row registers as fp20's.

|  Value | Meaning (S, T, R, LOD order) |
|-------:|:-----------------------------|
|      1 | R2, R3, R0, R1               |
|      0 | R0, R1, R2, R3               |

#### Sampled data destination registers select:

The sampled RGBA data is stored in the two registers as four fx10's.

|  Value | Meaning |
|-------:|:--------|
|      1 | R2-R3   |
|      0 | R0-R1   |

## DW instruction word encoding

|  Bits | Meaning |
|------:|:--------|
| 2..31 | ???     |
|  0..1 | opcode  |

| opcode | Mnemonic | Meaning                  |
|-------:|:---------|:-------------------------|
|      0 | NOP      | Do nothing               |
|      1 | STORE    | render-target store      |
|      2 | SPILLM   | spill multiple registers |
|      3 | SPILL    | spill single register    |

### STORE encoding

Data write instruction controls write of values contained in the row registers R0-R1 / R2-R3 to the destination render target.

|   Bits | Meaning                 |
|-------:|:------------------------|
| 18..31 | ???                     |
| 16..17 | render target class     |
|     15 | source registers select |
|     14 | force zero write        |
| 11..13 | ???                     |
|     10 | stencil write           |
|   6..9 | ???                     |
|   2..5 | render target index     |
|   0..1 | 0x1 (opcode)            |

The `render target index`-field selects a bound render-target state. The destination surface's format and layout are properties of that state, not fields in the DW instruction.

| Class | Meaning |
|------:|:--------|
|     0 | ???     |
|     1 | Depth   |
|     2 | Other   |
|     3 | ???     |

### SPILL encoding

|  Bits | Meaning      |
|------:|:-------------|
| 2..31 | ???          |
|  0..1 | 0x2 (opcode) |

### SPILLM encoding

|   Bits | Meaning            |
|-------:|:-------------------|
| 26..31 | ???                |
|     25 | single-word spill  |
|     24 | ???                |
| 18..23 | spill offset       |
|     17 | ???                |
| 10..16 | half-register mask |
|   2..9 | ???                |
|   0..1 | 0x3 (opcode)       |

#### Source registers select:

Seems have no effect when the depth or stencil write enabled.

|  Value | Meaning |
|-------:|:--------|
|      1 | R2-R3   |
|      0 | R0-R1   |

#### Render targets usage

Some of the render targets have an additional special purpose, like depth/stencil store. They are hardwired and their special purpose is active under certain conditions, like when depth/stencil test is enabled.

| Render target | Usage             |
|--------------:|:------------------|
|             0 | Depth buffer      |
|             1 | Color buffer 0    |
|             2 | Stencil buffer    |
|             3 | Coverage buffer ? |
|             4 | Spill buffer      |
|         5..12 | Color buffer N+1  |

## PSEQ instruction word encoding

PSEQ stands for Program Sequencer. It fetches raw data from a selected render target, converts that data into FX10 [FP20(?)] format and loads it into registers.

PSEQ fetches observe preceding DW stores to the selected render target, including stores from earlier batches and earlier draws in the same submission. A DW store issued after a fetch does not affect that fetch.

|   Bits | Meaning                 |
|-------:|:------------------------|
| 24..31 | ???                     |
|     23 | enable (?)              |
| 20..22 | ???                     |
| 16..19 | render target index     |
|  4..15 | ???                     |
|      3 | enable (?)              |
|      2 | ???                     |
|      1 | dest registers select   |
|      0 | ???                     |

Note: bit 3 and bit 23 seems to usually be set together. It's not known which one is the actual enable-bit.

The `render target index`-field selects a bound render-target state. The source surface's format and layout are properties of that state, not fields in the PSEQ instruction.

#### Destination registers select:

| Value | Meaning   |
|------:|:----------|
|     1 | R2 - R3   |
|     0 | R0 - R1   |

## More patents

These seems to be for Tegra:
- [US8314803: "Buffering deserialized pixel data in a graphics processor unit pipeline"](https://patents.google.com/patent/US8314803)
- [US9183607: "Scoreboard cache coherence in a graphics pipeline"](https://patents.google.com/patent/US9183607)
- [US7808512: "Bounding region accumulation for graphics rendering"](https://patents.google.com/patent/US7808512)
- [US8441497: "Interpolation of vertex attributes in a graphics processor"](https://patents.google.com/patent/US8441497)

These seems to be for GoForce (based on filing dates):
- [US7969446: "Method for operating low power programmable processor"](https://patents.google.com/patent/US7969446)
- [US8749576: "Method and system for implementing multiple high precision and low precision interpolators for a graphics pipeline"](https://patents.google.com/patent/US8749576)
- [EP1759380: "Low power programmable processor"](https://patents.google.com/patent/EP1759380)
- [US7298375: "Arithmetic logic units in series in a graphics pipeline"](https://patents.google.com/patent/US7298375)
- [US7724263: "System and method for a universal data write unit in a 3-D graphics pipeline including generic cache memories"](https://patents.google.com/patent/US7724263)
- [EP1665165: "Pixel processing system and method"](https://patents.google.com/patent/EP1665165)
- [US8711155: "Early kill removal graphics processing system and method"](https://patents.google.com/patent/US8711155)
- [US7199799: "Interleaving of pixels for low power programmable processor"](https://patents.google.com/patent/US7199799)

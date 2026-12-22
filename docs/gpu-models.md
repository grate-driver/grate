# GPU Models

There are three different models of the GoForce GPU. These are identified by the "channel version" in the UAPI. The version is the same for both the GR2D and GR3D models. These correspond 1:1 with Tegra generations.

| Version | SoC        | Chip IDs       | 3D cores (split)          |
|--------:|:-----------|:---------------|:--------------------------|
|    0x20 | Tegra 2    | T20, T25       | 8  (4 pixel + 4 vertex)   |
|    0x30 | Tegra 3    | T30, T30L, T33 | 12 (8 pixel + 4 vertex)   |
|    0x35 | Tegra 4    | T114           | 72 (48 pixel + 24 vertex) |

Later Tegra SoCs contain GeForce GPUs, which are out of scope for this project.

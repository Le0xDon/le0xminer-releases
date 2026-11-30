# Owner performance measurements

Private owner campaign, 29 November 2026. The export contains 410 windows from 19 hosts. These measurements used the signed beta.1 SOLO and beta.2 POOL applications with a 1% developer fee. Cached USER results are short-window rates. Full-cycle values use completed USER proofs per wall second, including fee work and switching.

| Matched comparison | Machines | Control H/s | Beta H/s | Difference |
|---|---:|---:|---:|---:|
| SOLO vs stock | 19 | 25,421.45 | 29,178.27 | +14.78% |
| POOL vs stock | 19 | 24,015.52 | 29,627.91 | +23.37% |
| SOLO vs historical manual | 16 | 24,365.33 | 24,383.30 | +0.07% |

| Installation | CPU | Stock SOLO | Beta SOLO cached | Beta SOLO useful | Stock POOL | Beta POOL cached | Beta POOL useful |
|---|---|---:|---:|---:|---:|---:|---:|
| 01 | AMD Ryzen 9 7950X 16-Core Processor | 1,282.96 | 1,420.91 | — | 1,231.00 | 1,499.10 | — |
| 02 | AMD Ryzen 9 7950X3D 16-Core Processor | 1,919.41 | 2,084.98 | — | 1,595.06 | 2,048.01 | — |
| 03 | AMD Ryzen 9 7950X 16-Core Processor | 1,376.65 | 1,503.48 | 1,483.55 | 1,329.74 | 1,542.42 | 1,527.31 |
| 04 | AMD Ryzen 9 7950X3D 16-Core Processor | 1,971.50 | 2,119.95 | 2,110.37 | 1,598.29 | 2,142.69 | 2,123.95 |
| 05 | AMD Ryzen 9 7950X 16-Core Processor | 1,406.26 | 1,550.65 | — | 1,358.12 | 1,565.23 | — |
| 06 | AMD Ryzen 9 7950X 16-Core Processor | 1,400.97 | 1,543.64 | — | 1,338.75 | 1,618.72 | — |
| 07 | AMD Ryzen 9 7950X3D 16-Core Processor | 1,967.08 | 2,117.51 | — | 1,604.35 | 2,149.18 | — |
| 08 | AMD Ryzen 9 7950X 16-Core Processor | 1,586.98 | 1,754.79 | — | 1,489.39 | 1,733.90 | — |
| 09 | AMD Ryzen 9 7950X 16-Core Processor | 1,287.03 | 1,444.75 | — | 1,269.62 | 1,521.15 | — |
| 10 | AMD Ryzen 9 9950X 16-Core Processor | 1,240.49 | 1,506.45 | 1,496.67 | 1,238.54 | 1,522.95 | 1,508.78 |
| 11 | AMD Ryzen 9 9950X 16-Core Processor | 1,371.02 | 1,537.51 | — | 1,379.39 | 1,547.31 | — |
| 12 | AMD Ryzen 9 9950X 16-Core Processor | 1,238.71 | 1,527.72 | — | 1,248.52 | 1,516.11 | — |
| 13 | AMD Ryzen 9 7945HX with Radeon Graphics | 1,051.00 | 1,316.91 | — | 1,039.25 | 1,328.65 | — |
| 14 | AMD Ryzen 9 7945HX with Radeon Graphics | 1,051.45 | 1,320.76 | 1,307.70 | 1,029.51 | 1,331.09 | 1,318.91 |
| 15 | AMD Ryzen 9 7945HX with Radeon Graphics | 1,047.54 | 1,322.31 | — | 1,028.89 | 1,332.06 | — |
| 16 | AMD Ryzen 9 7945HX with Radeon Graphics | 533.61 | 813.79 | — | 528.91 | 850.91 | — |
| 17 | AMD Ryzen 9 7945HX with Radeon Graphics | 529.49 | 814.09 | — | 526.79 | 850.64 | — |
| 18 | Intel(R) Xeon(R) CPU E5-2673 v4 @ 2.30GHz | 311.00 | 365.65 | 364.83 | 317.74 | 359.93 | 356.17 |
| 19 | AMD EPYC 7742 64-Core Processor | 2,848.32 | 3,112.41 | 3,083.17 | 2,863.66 | 3,167.87 | 3,140.54 |

A dash means the export has no full-cycle value for that row. The 1.0 Beta policy charges 2%. See the separate acceptance report for ordinary 1.0 Beta cycles. A different CPU, memory mode, GPU workload or pool difficulty can produce different results.

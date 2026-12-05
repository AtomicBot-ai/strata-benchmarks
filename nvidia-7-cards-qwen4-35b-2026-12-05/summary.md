### Full card, container RAM, all CPUs

| Card | Atomic (q4_lite build) | Atomic r2 release | Strata (UD-IQ3_XXS) | llama.cpp | llama.cpp MTP2 | Atomic vs Strata | vs llama.cpp | vs llama MTP2 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RTX 5090 | 417.2 | 201.0 | 283.8 | 206.7 | 291.6 | 1.47x | 2.02x | 1.43x |
| RTX 4090 | 299.3 | 198.0 | 238.2 | 147.5 | 235.8 | 1.26x | 2.03x | 1.27x |
| RTX 3090 | 221.3 | 156.5 | 191.2 | 118.3 | 178.8 | 1.16x | 1.87x | 1.24x |
| RTX 4070 | 117.3 | 95.2 | 122.9 | 39.1 | 19.5 | 0.95x | 3.00x | 6.03x |
| RTX 3060 | 77.8 | 71.0 | 83.5 | 24.9 | 23.6 | 0.93x | 3.12x | 3.30x |
| RTX 4060ti | 74.2 | 52.4 | 41.1 | 28.1 | 31.3 | 1.81x | 2.64x | 2.37x |
| RTX 4060 | 41.5 | 39.8 | — | 16.0 | 15.5 | — | 2.59x | 2.67x |

Warm request, decode tok/s (512 tokens of a Tetris HTML answer, temperature 0). * = stopped at the 300 s cap, client rate.

| Card | Engine | warm tok/s | cold tok/s | TTFT warm s | peak VRAM GiB | peak RSS GiB | MTP accept |
|---|---|---:|---:|---:|---:|---:|---:|
| 5090 | Atomic Engine (AD-IQ3_S) | 417.2 | 242.7 | 0.01 | 20.9 | 1.2 | 96% |
| 5090 | Atomic r2 release (AD-IQ3_S) | 201.0 | 151.6 | 0.02 | 20.8 | 1.1 | 97% |
| 5090 | Strata (UD-IQ3_XXS) | 283.8 | 247.2 | 0.01 | 19.0 | 17.1 | 35% |
| 5090 | llama.cpp (AD-IQ3_S) | 206.7 | 184.0 | 0.07 | 18.5 | 1.1 | — |
| 5090 | llama.cpp MTP2 (AD-IQ3_S) | 291.6 | 261.6 | 0.08 | 19.6 | 1.4 | 71% |
| 4090 | Atomic Engine (AD-IQ3_S) | 299.3 | 289.2 | 0.01 | 20.7 | 1.1 | 95% |
| 4090 | Atomic r2 release (AD-IQ3_S) | 198.0 | 183.7 | 0.02 | 20.7 | 1.3 | 96% |
| 4090 | Strata (UD-IQ3_XXS) | 238.2 | 253.2 | 0.02 | 18.4 | 25.0 | 37% |
| 4090 | llama.cpp (AD-IQ3_S) | 147.5 | 144.7 | 0.07 | 18.3 | 1.2 | — |
| 4090 | llama.cpp MTP2 (AD-IQ3_S) | 235.8 | 228.3 | 0.08 | 19.5 | 1.4 | 80% |
| 3090 | Atomic Engine (AD-IQ3_S) | 221.3 | 213.3 | 0.01 | 20.6 | 1.0 | 95% |
| 3090 | Atomic r2 release (AD-IQ3_S) | 156.5 | 147.5 | 0.02 | 20.6 | 1.2 | 96% |
| 3090 | Strata (UD-IQ3_XXS) | 191.2 | 195.5 | 0.02 | 18.2 | 28.7 | 47% |
| 3090 | llama.cpp (AD-IQ3_S) | 118.3 | 115.3 | 0.08 | 18.2 | 1.4 | — |
| 3090 | llama.cpp MTP2 (AD-IQ3_S) | 178.8 | 171.5 | 0.09 | 19.3 | 1.6 | 75% |
| 4070 | Atomic Engine (AD-IQ3_S) | 117.3 | 89.7 | 0.03 | 11.2 | 10.3 | 96% |
| 4070 | Atomic r2 release (AD-IQ3_S) | 95.2 | 70.3 | 0.04 | 11.2 | 10.3 | 97% |
| 4070 | Strata (UD-IQ3_XXS) | 122.9 | 116.7 | 0.06 | 11.0 | 28.8 | 36% |
| 4070 | llama.cpp (AD-IQ3_S) | 39.1 | 6.7 | 0.20 | 10.5 | 16.1 | — |
| 4070 | llama.cpp MTP2 (AD-IQ3_S) | 19.5 | 8.5 | 0.94 | 10.9 | 17.2 | 76% |
| 3060 | Atomic Engine (AD-IQ3_S) | 77.8 | 57.9 | 0.03 | 11.3 | 11.7 | 96% |
| 3060 | Atomic r2 release (AD-IQ3_S) | 71.0 | 60.0 | 0.03 | 11.3 | 11.7 | 97% |
| 3060 | Strata (UD-IQ3_XXS) | 83.5 | 75.4 | 0.05 | 11.1 | 28.9 | 45% |
| 3060 | llama.cpp (AD-IQ3_S) | 24.9 | 22.0 | 0.21 | 10.6 | 16.3 | — |
| 3060 | llama.cpp MTP2 (AD-IQ3_S) | 23.6 | 22.8 | 0.23 | 10.9 | 17.5 | 73% |
| 4060ti | Atomic Engine (AD-IQ3_S) | 74.2 | 51.5 | 0.06 | 7.1 | 10.7 | 97% |
| 4060ti | Atomic r2 release (AD-IQ3_S) | 52.4 | 41.1 | 0.08 | 7.1 | 10.6 | 97% |
| 4060ti | Strata (UD-IQ3_XXS) | 41.1 | 39.2 | 0.17 | 7.0 | 13.5 | 38% |
| 4060ti | llama.cpp (AD-IQ3_S) | 28.1 | 24.8 | 0.15 | 6.6 | 11.7 | — |
| 4060ti | llama.cpp MTP2 (AD-IQ3_S) | 31.3 | 27.4 | 0.19 | 6.9 | 13.3 | 73% |
| 4060 | Atomic Engine (AD-IQ3_S) | 41.5 | 36.9 | 0.07 | 7.4 | 13.4 | 97% |
| 4060 | Atomic r2 release (AD-IQ3_S) | 39.8 | 26.8 | 0.06 | 7.4 | 13.3 | 98% |
| 4060 | llama.cpp (AD-IQ3_S) | 16.0 | 15.1 | 0.32 | 6.7 | 15.4 | — |
| 4060 | llama.cpp MTP2 (AD-IQ3_S) | 15.5 | 15.2 | 0.34 | 7.0 | 16.1 | 76% |

### 8 GB VRAM, 16 GiB RAM, 6 CPUs

| Card | Atomic (q4_lite build) | Atomic r2 release | Strata (UD-IQ3_XXS) | llama.cpp | llama.cpp MTP2 | Atomic vs Strata | vs llama.cpp | vs llama MTP2 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RTX 5090 | 61.9 | 48.1 | — | 56.9 | 30.1 | — | 1.09x | 2.06x |
| RTX 4090 | 141.7 | 102.0 | 105.6 | 55.2 | 55.3 | 1.34x | 2.57x | 2.56x |
| RTX 3090 | 108.5 | 78.8 | 96.1 | 36.5 | 28.5 | 1.13x | 2.97x | 3.81x |
| RTX 4070 | 52.6 | 55.6 | 77.1 | 12.6 | 18.3 | 0.68x | 4.17x | 2.87x |
| RTX 3060 | 37.7 | 40.1 | 66.6 | 13.9 | 16.5 | 0.57x | 2.70x | 2.29x |
| RTX 4060ti | 65.5 | 46.8 | 42.4 | 24.0 | 21.1 | 1.54x | 2.73x | 3.11x |
| RTX 4060 | 37.6 | 34.6 | — | 16.2 | 15.3 | — | 2.33x | 2.45x |

Warm request, decode tok/s (512 tokens of a Tetris HTML answer, temperature 0). * = stopped at the 300 s cap, client rate.

| Card | Engine | warm tok/s | cold tok/s | TTFT warm s | peak VRAM GiB | peak RSS GiB | MTP accept |
|---|---|---:|---:|---:|---:|---:|---:|
| 5090 | Atomic Engine (AD-IQ3_S) | 61.9 | 25.2 | 0.13 | 6.6 | 11.1 | 98% |
| 5090 | Atomic r2 release (AD-IQ3_S) | 48.1 | 21.8 | 0.09 | 6.1 | 11.2 | 97% |
| 5090 | llama.cpp (AD-IQ3_S) | 56.9 | 15.5 | 0.15 | 6.2 | 10.8 | — |
| 5090 | llama.cpp MTP2 (AD-IQ3_S) | 30.1 | 12.0 | 0.67 | 6.5 | 12.7 | 77% |
| 4090 | Atomic Engine (AD-IQ3_S) | 141.7 | 105.4 | 0.03 | 6.6 | 12.7 | 96% |
| 4090 | Atomic r2 release (AD-IQ3_S) | 102.0 | 78.8 | 0.03 | 6.2 | 12.6 | 98% |
| 4090 | Strata (UD-IQ3_XXS) | 105.6 | 102.7 | 0.05 | 6.6 | 15.5 | 48% |
| 4090 | llama.cpp (AD-IQ3_S) | 55.2 | 37.0 | 0.12 | 6.3 | 14.3 | — |
| 4090 | llama.cpp MTP2 (AD-IQ3_S) | 55.3 | 35.6 | 0.13 | 6.6 | 14.4 | 71% |
| 3090 | Atomic Engine (AD-IQ3_S) | 108.5 | 84.8 | 0.03 | 6.6 | 12.6 | 96% |
| 3090 | Atomic r2 release (AD-IQ3_S) | 78.8 | 62.4 | 0.03 | 6.4 | 12.6 | 97% |
| 3090 | Strata (UD-IQ3_XXS) | 96.1 | 92.4 | 0.07 | 6.7 | 15.3 | 71% |
| 3090 | llama.cpp (AD-IQ3_S) | 36.5 | 1.9 | 1.18 | 6.4 | 13.6 | — |
| 3090 | llama.cpp MTP2 (AD-IQ3_S) | 28.5 | 2.4 | 0.61 | 6.7 | 15.1 | 71% |
| 4070 | Atomic Engine (AD-IQ3_S) | 52.6 | 41.9 | 0.08 | 6.7 | 12.7 | 99% |
| 4070 | Atomic r2 release (AD-IQ3_S) | 55.6 | 45.1 | 0.06 | 6.7 | 12.5 | 95% |
| 4070 | Strata (UD-IQ3_XXS) | 77.1 | 65.9 | 0.09 | 6.9 | 15.4 | 56% |
| 4070 | llama.cpp (AD-IQ3_S) | 12.6 | 7.5 | 1.84 | 6.5 | 14.0 | — |
| 4070 | llama.cpp MTP2 (AD-IQ3_S) | 18.3 | 8.1 | 1.43 | 6.7 | 14.9 | 76% |
| 3060 | Atomic Engine (AD-IQ3_S) | 37.7 | 41.0 | 0.10 | 6.8 | 12.9 | 98% |
| 3060 | Atomic r2 release (AD-IQ3_S) | 40.1 | 36.8 | 0.07 | 6.8 | 12.7 | 95% |
| 3060 | Strata (UD-IQ3_XXS) | 66.6 | 59.4 | 0.09 | 6.9 | 15.5 | 69% |
| 3060 | llama.cpp (AD-IQ3_S) | 13.9 | 15.4 | 0.29 | 6.4 | 14.3 | — |
| 3060 | llama.cpp MTP2 (AD-IQ3_S) | 16.5 | 14.6 | 0.30 | 6.8 | 14.5 | 76% |
| 4060ti | Atomic Engine (AD-IQ3_S) | 65.5 | 44.4 | 0.06 | 7.1 | 10.5 | 98% |
| 4060ti | Atomic r2 release (AD-IQ3_S) | 46.8 | 36.8 | 0.06 | 7.1 | 10.6 | 96% |
| 4060ti | Strata (UD-IQ3_XXS) | 42.4 | 35.7 | 0.15 | 7.0 | 13.4 | 72% |
| 4060ti | llama.cpp (AD-IQ3_S) | 24.0 | 21.4 | 0.22 | 6.6 | 11.5 | — |
| 4060ti | llama.cpp MTP2 (AD-IQ3_S) | 21.1 | 21.4 | 0.20 | 6.9 | 13.1 | 73% |
| 4060 | Atomic Engine (AD-IQ3_S) | 37.6 | 14.7 | 0.07 | 7.1 | 12.8 | 97% |
| 4060 | Atomic r2 release (AD-IQ3_S) | 34.6 | 15.1 | 0.09 | 7.1 | 12.5 | 98% |
| 4060 | llama.cpp (AD-IQ3_S) | 16.2 | 10.2 | 0.45 | 6.7 | 11.9 | — |
| 4060 | llama.cpp MTP2 (AD-IQ3_S) | 15.3 | 9.4 | 0.45 | 7.0 | 12.3 | 76% |


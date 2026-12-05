# Same boxes limited to about 7.8 GB VRAM, 16 GiB RAM and 6 CPUs

cudaMalloc hog (vhog.log), RAM hog (rhog.log), taskset to 6 CPUs (4 on the 4060, 5 on the 3060). Only the 4060 and the 4060 Ti are physical 8 GB cards. Same units as full-table.md. n/a = Strata not run.

| Card | Atomic Engine | Strata | llama.cpp | llama.cpp MTP 2 | vs best llama.cpp |
|:-|-:|-:|-:|-:|-:|
| RTX 5090 | **62** · 6.6 | n/a | 57 · 6.2 | 30 · 6.5 | 1.09x |
| RTX 4090 | **142** · 6.6 | 106 · 6.6 | 55 · 6.3 | 55 · 6.6 | 2.56x |
| RTX 3090 | **108** · 6.6 | 96 · 6.7 | 36 · 6.4 | 29 · 6.7 | 2.97x |
| RTX 4070 | 53 · 6.7 | **77** · 6.9 | 13 · 6.5 | 18 · 6.7 | 2.87x |
| RTX 3060 | 38 · 6.8 | **67** · 6.9 | 14 · 6.4 | 16 · 6.8 | 2.29x |
| RTX 4060 Ti | **66** · 7.1 | 42 · 7.0 | 24 · 6.6 | 21 · 6.9 | 2.73x |
| RTX 4060 | **38** · 7.1 | n/a | 16 · 6.7 | 15 · 7.0 | 2.33x |

# Full card

Warm decode tok/s · mean VRAM of the engine process in GiB while the answer streamed (nvidia-smi, 0.25 s samples). Bold = fastest on that card. n/a = Strata not run (small disk on the 4060 box).

| Card | Atomic Engine | Strata | llama.cpp | llama.cpp MTP 2 | vs best llama.cpp |
|:-|-:|-:|-:|-:|-:|
| RTX 5090 32GB | **417** · 20.9 | 284 · 19.0 | 207 · 18.5 | 292 · 19.6 | 1.43x |
| RTX 4090 24GB | **299** · 20.7 | 238 · 18.4 | 148 · 18.3 | 236 · 19.5 | 1.27x |
| RTX 3090 24GB | **221** · 20.6 | 191 · 18.2 | 118 · 18.2 | 179 · 19.3 | 1.24x |
| RTX 4070 12GB | 117 · 11.2 | **123** · 11.0 | 39 · 10.5 | 19 · 10.9 | 3.00x |
| RTX 3060 12GB | 78 · 11.3 | **84** · 11.1 | 25 · 10.6 | 24 · 10.9 | 3.12x |
| RTX 4060 Ti 8GB | **74** · 7.1 | 41 · 7.0 | 28 · 6.6 | 31 · 6.9 | 2.37x |
| RTX 4060 8GB | **42** · 7.3 | n/a | 16 · 6.7 | 16 · 7.0 | 2.59x |

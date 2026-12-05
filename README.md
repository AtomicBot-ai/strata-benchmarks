# Strata benchmarks

Speed, long-context and answer checks of [Strata](https://github.com/Niko1221/Strata) and our PolyStrata fork (Atomic Engine) against llama.cpp, MLX and Ollama, run by the [Atomic Chat](https://atomic.chat) team. Each folder is one machine with its results, raw files and the exact launch flags.

## Apple M5 Max, 64 GB (25 November 2026)

Folder: [`mac-m5-max-64gb-2026-11-25`](mac-m5-max-64gb-2026-11-25). Launch flags for every run: [`flags.md`](mac-m5-max-64gb-2026-11-25/flags.md).

MacBook Pro (Mac17,6), Apple M5 Max (18-core CPU, 40-core GPU), 64 GB, macOS 26.4.1.
Versions: Strata v0.2.21.1 (commit 2af30cc, engine 0.1.67), llama.cpp b12681, mlx-lm from PR #2086 (commit e2b5bbd) on mlx 0.32.4, Ollama 0.40.16.

Medians of 3 runs. Prompt and decode tok/s come from the engine's own timings unless marked (client). TTFT is the median for a short question. Peak memory is the highest `phys_footprint` of the engine's processes. llama.cpp maps the model file outside its footprint, so its rows also give the Metal buffers from its log. Context 32768 (34816 for speed runs), thinking off, temperature 0.

### Inkling 2 Mini

| Engine | File | 4K prompt tok/s | 16K prompt tok/s | Decode tok/s | TTFT s | Peak memory GiB | Needles A / B |
|---|---|---:|---:|---:|---:|---:|---|
| Strata (DSpark drafting on) | SQ-10 | 2,378 | 2,175 | 77.1 | 0.09 | 4.0 (TotalAlloc 13.11) | not run |
| Strata | UD-IQ3_XXS | 2,134 | 1,994 | 58.4 | 0.11 | 28.1 (TotalAlloc 18.04) | 9/9, 9/9 |
| llama.cpp | UD-IQ3_XXS | 790 | 622 | 39.5 | 0.22 | 13.5 (Metal buffers 15.4) | 9/9, 9/9 |
| llama.cpp | UD-Q4_K_XL | 782 | 618 | 38.9 | 0.21 | 13.9 (Metal buffers 20.8) | not run |
| mlx-lm | MLX 4-bit (mlx-community) | 2,173 (client) | 1,960 (client) | 41.5 (client) | 0.22 | 32.8 | 9/9, 9/9 |
| Ollama | UD-IQ3_XXS | did not load | | | | | |

Inkling 32K needles ran at context 40960 because the 32K haystack is about 34,500 Inkling tokens. Perplexity check, llama.cpp UD-IQ3_XXS vs UD-Q8_K_XL: same top token 95.673%, mean KLD 0.017214.

### Qwen3.8-Flash-Next

| Engine | File | 4K prompt tok/s | 16K prompt tok/s | Decode tok/s | TTFT s | Peak memory GiB | Needles A / B |
|---|---|---:|---:|---:|---:|---:|---|
| Strata (DFlash2 drafting on, default) | Q2_0 | 1,612 | 1,565 | 73.7 | 0.36 | 38.3 | 9/9, 9/9 |
| Strata (DFlash2 and MTP off) | Q2_0 | 1,994 | 1,786 | 28.8 | 0.83 | 40.6 | not run |
| llama.cpp | Q2_0 | 1,099 | 953 | 58.8 | 0.21 | 12.9 (Metal buffers 36.2) | 9/9, 9/9 |
| Ollama | Q2_0 | 1,097 | 991 | 58.3 | 0.21 | 49.2 (Metal buffers 36.2) | not run |
| Strata (default) | IQ3_S | 840 | 882 | 29.5 | 1.35 | 35.5 | not run |

IQ3_S runs only on Strata in 64 GB. Qwen on mlx-lm (smallest MLX build 73 GB) and the Q8_0 reference (188 GB) do not fit.

### Files in the folder

- `raw/speed/`: one folder per run with the full report and `results.json`, plus `speed-summary.csv`
- `raw/needles/`: needle-in-a-haystack results per run, plus `needles-summary.csv`
- `raw/quality/`: answers to 20 fixed prompts per engine, `answers-compare.csv` and the perplexity logs
- `raw/memory.csv`: peak memory per run
- `templates/inkling-nothink.jinja`: the Inkling chat template used with llama.cpp and mlx-lm so thinking stays off

## NVIDIA: Qwen4-35B-A3B on 7 cards (5 December 2026)

Folder: [`nvidia-7-cards-qwen4-35b-2026-12-05`](nvidia-7-cards-qwen4-35b-2026-12-05). What is where: [`README.md`](nvidia-7-cards-qwen4-35b-2026-12-05/README.md).

Seven vast.ai containers: RTX 4060 8 GB, 4060 Ti 8 GB, 3060 12 GB, 4070 12 GB, 3090 24 GB, 4090 24 GB, 5090 32 GB.
Engines: Atomic Engine (`strata-poly` from [AtomicBot-ai/atomic-engine](https://github.com/AtomicBot-ai/atomic-engine) at d4e2ec90f, our fork of [simplexai-labs/PolyStrata](https://github.com/simplexai-labs/PolyStrata), which is built on Strata) and llama.cpp v1.1.1 (1579b02) on [AtomicChat Qwen4-35B-A3B](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-GGUF) AD-IQ3_S (31.09 GB). Strata 0.1.74 ran Unsloth UD-IQ3_XXS (28.7 GB) because it does not load AD-IQ3_S.

One prompt (a Tetris game in one HTML file), 512 tokens out, temperature 0, thinking off. Each server start got one cold and one warm request. The table gives warm decode tok/s and the mean VRAM of the engine process while it wrote. Single runs, llama.cpp with default flags.

| Card | Atomic Engine | Strata | llama.cpp | llama.cpp MTP 2 |
|---|---:|---:|---:|---:|
| RTX 5090 32 GB | **417 tok/s** · 20.9 GiB | 284 tok/s · 19.0 GiB | 207 tok/s · 18.5 GiB | 292 tok/s · 19.6 GiB |
| RTX 4090 24 GB | **299 tok/s** · 20.7 GiB | 238 tok/s · 18.4 GiB | 148 tok/s · 18.3 GiB | 236 tok/s · 19.5 GiB |
| RTX 3090 24 GB | **221 tok/s** · 20.6 GiB | 191 tok/s · 18.2 GiB | 118 tok/s · 18.2 GiB | 179 tok/s · 19.3 GiB |
| RTX 4070 12 GB | 117 tok/s · 11.2 GiB | **123 tok/s** · 11.0 GiB | 39 tok/s · 10.5 GiB | 19 tok/s · 10.9 GiB |
| RTX 3060 12 GB | 78 tok/s · 11.3 GiB | **84 tok/s** · 11.1 GiB | 25 tok/s · 10.6 GiB | 24 tok/s · 10.9 GiB |
| RTX 4060 Ti 8 GB | **74 tok/s** · 7.1 GiB | 41 tok/s · 7.0 GiB | 28 tok/s · 6.6 GiB | 31 tok/s · 6.9 GiB |
| RTX 4060 8 GB | **42 tok/s** · 7.3 GiB | did not run (small disk) | 16 tok/s · 6.7 GiB | 16 tok/s · 7.0 GiB |

The same boxes limited to about 7.8 GB of VRAM are in [`budget-table.md`](nvidia-7-cards-qwen4-35b-2026-12-05/budget-table.md). Every run has its engine log, server log, full answers, streamed chunks with timestamps and VRAM samples.

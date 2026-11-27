# Strata benchmarks

Speed, long-context and answer checks of [Strata](https://github.com/Niko1221/Strata) against llama.cpp, MLX and Ollama, run by the [Atomic Chat](https://atomic.chat) team. Each folder is one machine with its results, raw files and the exact launch flags.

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

## NVIDIA

Results from the NVIDIA machine will be added here.

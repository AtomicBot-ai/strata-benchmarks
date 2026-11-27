# Community benchmark on Apple M5 Max

Measured on 2026-11-25 with `tools/strata_bench.py` (suite 1, 3 runs per test, medians with ranges). Speeds are the engine's own timings; first-token times are measured by the client over HTTP. Speed only: no correctness check was run.

## Hardware and software

- GPU and VRAM: Apple M5 Max, 52 GiB VRAM
- CPU: arm (18 cores, 18 threads); installed RAM: ? GiB; storage: APPLE SSD AP2048Z
- OS: Darwin 25.4.0; GPU driver: not read; CUDA (driver supports up to): not read
- Strata: project 0.1.68, commit not a git checkout; engine strata-inkling-0.1.67
- Background workloads: not recorded (GPU power limit/draw read above)

## Model and configuration

- Model and quantization: inkling-2-mini-sq-10
- Context: 34816 tokens; parallel slots: 1
- Settings: the install's own configuration, unchanged; thinking off for the suite; temperature 0

## Method

Run by `python tools/strata_bench.py --long` against the HTTP API of a Strata server (already running); model loading is not timed. One warm-up chat and a 1K prompt are discarded first. Every prompt starts with a unique tag, so the conversation cache cannot help the fresh-prompt tests.

- short chat: the three questions of `tools/ab_engine.py`, up to 100 new tokens, 3 runs
- 4K / 16K prompts: generated word lists sized by a calibration request, 24 new tokens, 3 fresh prompts each
- agent session: system prompt and four tools, then 5 turns that each add about 1500 words of a project file and continue from the model's own earlier answers (the way agent clients resend a conversation), 64 new tokens per turn, 3 sessions; the cache numbers come from the answer's usage (`cached_tokens`) and timings (`prompt_n`)
- concurrency (when run): N requests sent at the same moment, total tokens over the wall time of the burst, latency over all requests

## Results

| Configuration | Actual prompt tokens | Reused tokens | Generated tokens | Runs | Prompt tok/s median and range | Decode tok/s median and range | TTFT seconds median and range |
| --- | ---: | ---: | ---: | ---: | --- | --- | --- |
| short chat | 44 (43-50) | 0 | 100 (100-100) | 9 | not measured | 77.1 (72.5-118.8) | 0.09 (0.09-0.10) |
| 4K prompt, fresh | 4075 (4075-4075) | 0 (0-0) | 24 cap | 3 | 2377.6 (2375.1-2382.3) | not measured | 1.72 (1.72-1.73) |
| 16K prompt, fresh | 16128 (16128-16128) | 0 (0-0) | 24 cap | 3 | 2175.1 (2154.6-2185.6) | not measured | 7.43 (7.39-7.50) |
| 32K prompt, fresh | 32208 (32208-32208) | 0 (0-0) | 24 cap | 3 | 1931.3 (1928.3-1932.4) | not measured | 16.70 (16.69-16.73) |
| agent session, follow-up turns | 16095 (16075-16110) at the last turn | see below | up to 64 | 3 | see below | 67.0 (58.9-95.5) | 1.80 (0.95-2.75) |

Ranges are the lowest and highest of the runs; `Runs` counts requests that returned a token.

### Agent session (conversation cache)

Cache hit over the follow-up turns: 70.9 % (70.9-70.9); earlier-turn tokens read again per session: 197 (133-197) (earlier turns that the cache did not hold; the 15255 (15248-15269) new tokens of the files are read once); first turn (nothing cached) first token: 0.35 s (0.35-0.35). Corpus: `repo_docs` (2b296b05373b) [README.md, docs/HOW_IT_WORKS.md, docs/DETAILS.md, docs/INSTALL.md, docs/MODELS.md].

| Turn (run 1) | Prompt tokens | Reused | Read | Prompt tok/s | First token (s) | Decode tok/s |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 556 | 0 | 556 | 1418.7 | 0.351 | 85.7 |
| 1 | 5759 | 555 | 5204 | 1930.8 | 2.751 | 66.3 |
| 2 | 7400 | 5758 | 1642 | 1790.8 | 0.975 | 67.0 |
| 3 | 10780 | 7461 | 3319 | 1775.6 | 1.855 | 82.5 |
| 4 | 13016 | 10779 | 2237 | 1750.3 | 1.375 | 59.5 |
| 5 | 16095 | 13052 | 3043 | 1731.5 | 1.804 | 74.2 |

Per-request data: `results.json`. Engine log lines from the start: `engine-log-excerpt.txt` (when this run started the server).

## Correctness and limitations

Not measured: this is a speed suite. The conversation uses the model's own replies, so token counts differ a little between runs. Machine details come from the server, `nvidia-smi`/`rocm-smi` and the OS; background load is not recorded. Total time of the suite: 134 s.

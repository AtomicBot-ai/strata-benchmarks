# Community benchmark on CPU only

Measured on 2026-11-25 with `tools/strata_bench.py` (suite 1, 3 runs per test, medians with ranges). Speeds are the engine's own timings; first-token times are measured by the client over HTTP. Speed only: no correctness check was run.

## Hardware and software

- GPU and VRAM: CPU only, VRAM not read
- CPU: arm (? cores, 18 threads); installed RAM: ? GiB; storage: APPLE SSD AP2048Z
- OS: Darwin 25.4.0; GPU driver: not read; CUDA (driver supports up to): not read
- Strata: project 0.1.68, commit not a git checkout; engine not read
- Background workloads: not recorded (GPU power limit/draw read above)

## Model and configuration

- Model and quantization: model not read
- Context: not read tokens; parallel slots: 1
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
| short chat | 44 (43-50) | 0 | 100 (100-100) | 9 | not measured | 41.5 (41.2-41.7) | 0.22 (0.21-0.23) |
| 4K prompt, fresh | 4075 (4075-4075) | 0 (0-0) | 24 cap | 3 | 2172.6 (1984.7-2191.3) | not measured | 1.88 (1.86-2.05) |
| 16K prompt, fresh | 16128 (16128-16128) | 0 (0-0) | 24 cap | 3 | 1959.6 (1900.9-2014.1) | not measured | 8.23 (8.01-8.48) |
| 32K prompt, fresh | 32208 (32208-32208) | 0 (0-0) | 24 cap | 3 | 1645.1 (1590.5-1708.1) | not measured | 19.58 (18.86-20.25) |
| agent session, follow-up turns | 16187 (16178-16188) at the last turn | see below | up to 64 | 3 | see below | 43.6 (41.3-44.6) | 5.32 (2.52-8.30) |

Ranges are the lowest and highest of the runs; `Runs` counts requests that returned a token.

### Agent session (conversation cache)

Cache hit over the follow-up turns: 4.9 % (4.9-4.9); earlier-turn tokens read again per session: 35404 (35377-35415) (earlier turns that the cache did not hold; the 15365 (15364-15365) new tokens of the files are read once); first turn (nothing cached) first token: 0.48 s (0.48-0.75). Corpus: `repo_docs` (2b296b05373b) [README.md, docs/HOW_IT_WORKS.md, docs/DETAILS.md, docs/INSTALL.md, docs/MODELS.md].

| Turn (run 1) | Prompt tokens | Reused | Read | Prompt tok/s | First token (s) | Decode tok/s |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 556 | 0 | 556 | 743.4 | 0.748 | 39.9 |
| 1 | 5807 | 519 | 5288 | 2249.5 | 2.581 | 42.4 |
| 2 | 7450 | 519 | 6931 | 2167.4 | 3.437 | 41.3 |
| 3 | 10818 | 519 | 10299 | 2033.8 | 5.319 | 41.7 |
| 4 | 13102 | 519 | 12583 | 2033.3 | 6.444 | 41.9 |
| 5 | 16187 | 519 | 15668 | 1975.7 | 8.193 | 41.8 |

Per-request data: `results.json`. Engine log lines from the start: `engine-log-excerpt.txt` (when this run started the server).

## Correctness and limitations

Not measured: this is a speed suite. The conversation uses the model's own replies, so token counts differ a little between runs. Machine details come from the server, `nvidia-smi`/`rocm-smi` and the OS; background load is not recorded. Total time of the suite: 223 s.

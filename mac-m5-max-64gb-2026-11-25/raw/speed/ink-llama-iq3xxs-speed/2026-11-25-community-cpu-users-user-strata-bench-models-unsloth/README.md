# Community benchmark on CPU only

Measured on 2026-11-25 with `tools/strata_bench.py` (suite 1, 3 runs per test, medians with ranges). Speeds are the engine's own timings; first-token times are measured by the client over HTTP. Speed only: no correctness check was run.

## Hardware and software

- GPU and VRAM: CPU only, VRAM not read
- CPU: arm (? cores, 18 threads); installed RAM: ? GiB; storage: APPLE SSD AP2048Z
- OS: Darwin 25.4.0; GPU driver: not read; CUDA (driver supports up to): not read
- Strata: project 0.1.68, commit not a git checkout; engine b12681-d141011c2
- Background workloads: not recorded (GPU power limit/draw read above)

## Model and configuration

- Model and quantization: <home>/strata-bench/models/unsloth__Inkling-2-Mini-GGUF/Inkling-2-Mini-UD-IQ3_XXS.gguf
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
| short chat | 44 (43-50) | 0 | 100 (100-100) | 9 | not measured | 39.5 (39.4-39.6) | 0.22 (0.17-0.25) |
| 4K prompt, fresh | 4075 (4075-4075) | 10 (10-10) | 24 cap | 3 | 789.6 (775.9-789.9) | not measured | 5.17 (5.17-5.25) |
| 16K prompt, fresh | 16128 (16128-16128) | 10 (10-10) | 24 cap | 3 | 622.0 (616.5-623.0) | not measured | 25.97 (25.93-26.18) |
| 32K prompt, fresh | 32208 (32208-32208) | 10 (0-10) | 24 cap | 3 | 494.8 (492.1-497.5) | not measured | 65.17 (64.81-65.53) |
| agent session, follow-up turns | 16110 (16102-16126) at the last turn | see below | up to 64 | 3 | see below | 37.2 (36.4-37.9) | 5.92 (2.85-7.50) |

Ranges are the lowest and highest of the runs; `Runs` counts requests that returned a token.

### Agent session (conversation cache)

Cache hit over the follow-up turns: 70.6 % (70.6-70.7); earlier-turn tokens read again per session: 304 (281-312) (earlier turns that the cache did not hold; the 15262 (15262-15309) new tokens of the files are read once); first turn (nothing cached) first token: 0.79 s (0.79-1.01). Corpus: `repo_docs` (2b296b05373b) [README.md, docs/HOW_IT_WORKS.md, docs/DETAILS.md, docs/INSTALL.md, docs/MODELS.md].

| Turn (run 1) | Prompt tokens | Reused | Read | Prompt tok/s | First token (s) | Decode tok/s |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 556 | 0 | 556 | 606.3216667302796 | 1.011 | 38.90860738682999 |
| 1 | 5756 | 552 | 5204 | 700.2670138038992 | 7.505 | 37.75914460553681 |
| 2 | 7376 | 5752 | 1624 | 565.5815093852052 | 2.938 | 37.5279528060239 |
| 3 | 10743 | 7372 | 3371 | 574.1623208489221 | 5.942 | 37.22182057650874 |
| 4 | 13012 | 10739 | 2273 | 513.4744691593409 | 4.5 | 36.90701499015321 |
| 5 | 16102 | 13008 | 3094 | 490.5559263880719 | 6.385 | 36.44319085009816 |

Per-request data: `results.json`. Engine log lines from the start: `engine-log-excerpt.txt` (when this run started the server).

## Correctness and limitations

Not measured: this is a speed suite. The conversation uses the model's own replies, so token counts differ a little between runs. Machine details come from the server, `nvidia-smi`/`rocm-smi` and the OS; background load is not recorded. Total time of the suite: 434 s.

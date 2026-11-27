# Community benchmark on CPU only

Measured on 2026-11-25 with `tools/strata_bench.py` (suite 1, 3 runs per test, medians with ranges). Speeds are the engine's own timings; first-token times are measured by the client over HTTP. Speed only: no correctness check was run.

## Hardware and software

- GPU and VRAM: CPU only, VRAM not read
- CPU: arm (? cores, 18 threads); installed RAM: ? GiB; storage: APPLE SSD AP2048Z
- OS: Darwin 25.4.0; GPU driver: not read; CUDA (driver supports up to): not read
- Strata: project 0.1.68, commit not a git checkout; engine b12681-d141011c2
- Background workloads: not recorded (GPU power limit/draw read above)

## Model and configuration

- Model and quantization: <home>/strata-bench/models/unsloth__Inkling-2-Mini-GGUF/Inkling-2-Mini-UD-Q4_K_XL.gguf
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
| short chat | 44 (43-50) | 0 | 100 (100-100) | 9 | not measured | 38.9 (38.8-39.0) | 0.21 (0.17-0.21) |
| 4K prompt, fresh | 4075 (4075-4075) | 10 (10-10) | 24 cap | 3 | 781.5 (781.4-781.8) | not measured | 5.22 (5.21-5.23) |
| 16K prompt, fresh | 16128 (16128-16128) | 10 (10-10) | 24 cap | 3 | 617.7 (612.2-619.3) | not measured | 26.15 (26.09-26.36) |
| 32K prompt, fresh | 32208 (32208-32208) | 10 (0-10) | 24 cap | 3 | 492.9 (492.2-493.8) | not measured | 65.42 (65.31-65.49) |
| agent session, follow-up turns | 16049 (16032-16062) at the last turn | see below | up to 64 | 3 | see below | 36.7 (36.0-37.5) | 5.94 (2.87-7.64) |

Ranges are the lowest and highest of the runs; `Runs` counts requests that returned a token.

### Agent session (conversation cache)

Cache hit over the follow-up turns: 70.7 % (70.7-70.7); earlier-turn tokens read again per session: 305 (286-307) (earlier turns that the cache did not hold; the 15210 (15206-15221) new tokens of the files are read once); first turn (nothing cached) first token: 0.81 s (0.78-0.95). Corpus: `repo_docs` (2b296b05373b) [README.md, docs/HOW_IT_WORKS.md, docs/DETAILS.md, docs/INSTALL.md, docs/MODELS.md].

| Turn (run 1) | Prompt tokens | Reused | Read | Prompt tok/s | First token (s) | Decode tok/s |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 556 | 0 | 556 | 651.251374831477 | 0.946 | 38.49683898177694 |
| 1 | 5746 | 552 | 5194 | 699.7528231604442 | 7.494 | 37.48259736550887 |
| 2 | 7371 | 5742 | 1629 | 568.7390437433294 | 2.934 | 37.13768115942029 |
| 3 | 10728 | 7367 | 3361 | 572.8095276238716 | 5.94 | 36.592952197406774 |
| 4 | 12961 | 10724 | 2237 | 517.9972194409428 | 4.392 | 36.38612960739366 |
| 5 | 16032 | 12957 | 3075 | 489.73889511082916 | 6.357 | 35.9774349527976 |

Per-request data: `results.json`. Engine log lines from the start: `engine-log-excerpt.txt` (when this run started the server).

## Correctness and limitations

Not measured: this is a speed suite. The conversation uses the model's own replies, so token counts differ a little between runs. Machine details come from the server, `nvidia-smi`/`rocm-smi` and the OS; background load is not recorded. Total time of the suite: 434 s.

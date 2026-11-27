# Community benchmark on Apple M5 Max

Measured on 2026-11-25 with `tools/strata_bench.py` (suite 1, 3 runs per test, medians with ranges). Speeds are the engine's own timings; first-token times are measured by the client over HTTP. Speed only: no correctness check was run.

## Hardware and software

- GPU and VRAM: Apple M5 Max, 52 GiB VRAM
- CPU: arm (18 cores, 18 threads); installed RAM: ? GiB; storage: APPLE SSD AP2048Z
- OS: Darwin 25.4.0; GPU driver: not read; CUDA (driver supports up to): not read
- Strata: project 0.1.68, commit not a git checkout; engine 0.1.67-metal
- Background workloads: not recorded (GPU power limit/draw read above)

## Model and configuration

- Model and quantization: qwen3.8-flash-next-iq3_s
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
| short chat | 46 (43-51) | 0 | 100 (100-100) | 9 | not measured | 29.5 (25.0-33.3) | 1.35 (0.90-1.67) |
| 4K prompt, fresh | 4019 (4019-4019) | 0 (0-0) | 24 cap | 3 | 840.0 (773.8-872.3) | not measured | 4.81 (4.63-5.22) |
| 16K prompt, fresh | 16058 (16058-16058) | 0 (0-0) | 24 cap | 3 | 881.6 (869.5-892.3) | not measured | 18.25 (18.03-18.50) |
| 32K prompt, fresh | 32049 (32049-32049) | 0 (0-0) | 24 cap | 3 | 861.1 (787.2-861.5) | not measured | 37.25 (37.24-40.75) |
| agent session, follow-up turns | 14832 (14794-14872) at the last turn | see below | up to 64 | 3 | see below | 31.3 (21.7-36.9) | 6.51 (3.59-10.88) |

Ranges are the lowest and highest of the runs; `Runs` counts requests that returned a token.

### Agent session (conversation cache)

Cache hit over the follow-up turns: 70.9 % (70.9-70.9); earlier-turn tokens read again per session: 5 (5-5) (earlier turns that the cache did not hold; the 13995 (13995-13996) new tokens of the files are read once); first turn (nothing cached) first token: 2.51 s (2.49-2.57). Corpus: `repo_docs` (2b296b05373b) [README.md, docs/HOW_IT_WORKS.md, docs/DETAILS.md, docs/INSTALL.md, docs/MODELS.md].

| Turn (run 1) | Prompt tokens | Reused | Read | Prompt tok/s | First token (s) | Decode tok/s |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 609 | 0 | 609 | 247.8 | 2.488 | 27.6 |
| 1 | 5005 | 631 | 4374 | 403.3 | 10.878 | 21.7 |
| 2 | 6541 | 5068 | 1473 | 392.9 | 3.777 | 32.8 |
| 3 | 9838 | 6604 | 3234 | 414.1 | 7.855 | 31.3 |
| 4 | 11920 | 9887 | 2033 | 479.3 | 4.27 | 25.8 |
| 5 | 14832 | 11946 | 2886 | 437.1 | 6.656 | 34.5 |

Per-request data: `results.json`. Engine log lines from the start: `engine-log-excerpt.txt` (when this run started the server).

## Correctness and limitations

Not measured: this is a speed suite. The conversation uses the model's own replies, so token counts differ a little between runs. Machine details come from the server, `nvidia-smi`/`rocm-smi` and the OS; background load is not recorded. Total time of the suite: 374 s.

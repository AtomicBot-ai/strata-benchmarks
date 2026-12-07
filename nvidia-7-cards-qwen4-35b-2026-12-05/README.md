# Qwen4-35B-A3B on 7 NVIDIA cards: Atomic Engine vs Strata vs llama.cpp (05.12.2026)

Raw logs behind the r/LocalLLaMA post. Seven vast.ai containers (RTX 5090, 4090, 3090, 4070, 3060, 4060 Ti, 4060), rented on 05.12.2026 and destroyed after the runs.

![Qwen4-35B-A3B decode speed on 7 NVIDIA cards](speed-chart.png)

## Request
The same request for every engine through the OpenAI chat API. The prompt (80 tokens) asks for a complete Tetris game as one HTML file. max_tokens 512, temperature 0, thinking off, streamed. Each server start gets one cold request and one warm one. The post tables use the warm one: decode tok/s after the first token, as the server reports it.

## Where things are
- `speed-chart.png`: the chart for our X post. Warm request on the whole card, llama.cpp with default flags.
- `full-table.md`: the table from the post (whole card).
- `budget-table.md`: the same boxes limited to about 7.8 GB of VRAM, 16 GiB of RAM and 6 CPUs (4 on the 4060, 5 on the 3060). Not in the post.
- `summary.md`, `summary.json`: every card × mode × engine with warm and cold tok/s, TTFT, peak VRAM, peak host RSS and MTP acceptance.
- `report.html`: open in a browser. It replays the streams and the memory lines from the logs.
- `<card>/runs/<mode>-<UTC time>/<engine>/`, where mode is `full` (whole card) or `budget` (8 GB limit). When a config ran twice the latest run is the one in the tables.
  - `manifest.json`: the engine command line, the GPU, driver and host RAM, model and prompt sha256.
  - `requests.jsonl`: the full answers with token usage.
  - `events.jsonl`: every streamed chunk with its timestamp plus VRAM, RSS, GPU power and clocks every 0.25 s.
  - `engine.log` and `*.server.log`: what each engine printed. Atomic Engine's log has the expert placement it picked.
- `<card>/runs/<mode>-*/vhog.log`, `rhog.log`: the VRAM and RAM hogs of the budget runs.
- `<card>/logs/`: setup and build logs. `<card>/llamacpp-commit.txt`: the llama.cpp commit.

## Engine folders
- `atomic-q4`: Atomic Engine, the "our engine" column in the post. `strata-poly` built from AtomicBot-ai/atomic-engine (our fork of simplexai-labs/PolyStrata, which is built on Strata) at d4e2ec90f with `-DSTRATA_GEOMETRY=q4_lite`, run as `strata-poly --serve --model Qwen4-35B-A3B-AD-IQ3_S.gguf --max-context 32768`.
- `atomic`: the prebuilt atomic-v0.1.66-r2 release on the same GGUF. Not in the post tables. It is built without q4_lite.
- `strata`: Strata (Niko1221/Strata) 0.1.74 on Unsloth UD-IQ3_XXS, started with `strata launch --model ud-iq3_xxs --family qwen4-35b-a3b --vision off --context 32k`.
- `llama-default`: llama.cpp v1.1.1 (1579b02) with default flags on AD-IQ3_S.
- `llama-mtp2`: the same plus `--spec-type draft-mtp --spec-draft-n-max 2`.
- `4090/runs/test-*`: smoke tests before the matrix, not used.

The container-creation log is left out because it holds rental account details.

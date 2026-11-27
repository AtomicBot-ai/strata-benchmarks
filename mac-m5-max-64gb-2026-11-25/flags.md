# Launch flags

Exact server commands for every run on the Apple M5 Max (64 GB), 25 November 2026. Paths are shortened to file names.

Requests: temperature 0 with thinking off (`reasoning_effort: "none"` plus `chat_template_kwargs: {"enable_thinking": false}`). Answer set: max 200 tokens.

Context: 34816 for speed runs so the 32K prompt fits, 32768 for needles and answers, 40960 for the 32K needle reruns on Inkling.

## Strata: Inkling-2-Mini SQ-10, default (DSpark drafting on)

Runs: `ink-strata-sq10-speed` (ctx 34816)

```
strata-inkling --serve --native Inkling-2-Mini-SQ-10.strata --max-context 34816 --draft dspark --draft-beam 1 --draft-adapt
```

Strata config: drafting `dspark`, parallel 1, backend metal.

## Strata: Inkling-2-Mini UD-IQ3_XXS, default

Runs: `ink-strata-iq3xxs-speed` (ctx 34816), `ink-strata-iq3xxs-needleA` (ctx 32768), `ink-strata-iq3xxs-needleB` (ctx 32768), `ink-strata-iq3xxs-answers` (ctx 32768), `ink-strata-iq3xxs-needleA-32k-ctx40960` (ctx 40960), `ink-strata-iq3xxs-needleB-32k-ctx40960` (ctx 40960)

```
strata-inkling --serve --native Inkling-2-Mini-UD-IQ3_XXS.gguf --max-context 34816 --draft off
```

```
strata-inkling --serve --native Inkling-2-Mini-UD-IQ3_XXS.gguf --max-context 32768 --draft off
```

```
strata-inkling --serve --native Inkling-2-Mini-UD-IQ3_XXS.gguf --max-context 40960 --draft off
```

Strata config: drafting `off`, parallel 1, backend metal.

## llama.cpp: Inkling-2-Mini UD-IQ3_XXS

Runs: `ink-llama-iq3xxs-speed` (ctx 34816), `ink-llama-iq3xxs-needleA` (ctx 32768), `ink-llama-iq3xxs-needleB` (ctx 32768), `ink-llama-iq3xxs-answers` (ctx 32768), `ink-llama-iq3xxs-needleA-32k-ctx40960` (ctx 40960), `ink-llama-iq3xxs-needleB-32k-ctx40960` (ctx 40960)

```
llama-server -m Inkling-2-Mini-UD-IQ3_XXS.gguf -c 34816 --host 127.0.0.1 --port 8081 -np 1 --jinja --chat-template-file templates/inkling-nothink.jinja --chat-template-kwargs '{"reasoning_effort": "none"}' -lv 4
```

```
llama-server -m Inkling-2-Mini-UD-IQ3_XXS.gguf -c 32768 --host 127.0.0.1 --port 8081 -np 1 --jinja --chat-template-file templates/inkling-nothink.jinja --chat-template-kwargs '{"reasoning_effort": "none"}' -lv 4
```

```
llama-server -m Inkling-2-Mini-UD-IQ3_XXS.gguf -c 40960 --host 127.0.0.1 --port 8081 -np 1 --jinja --chat-template-file templates/inkling-nothink.jinja --chat-template-kwargs '{"reasoning_effort": "none"}' -lv 4
```

## llama.cpp: Inkling-2-Mini UD-Q4_K_XL

Runs: `ink-llama-q4kxl-speed` (ctx 34816)

```
llama-server -m Inkling-2-Mini-UD-Q4_K_XL.gguf -c 34816 --host 127.0.0.1 --port 8081 -np 1 --jinja --chat-template-file templates/inkling-nothink.jinja --chat-template-kwargs '{"reasoning_effort": "none"}' -lv 4
```

## llama.cpp: Inkling-2-Mini UD-Q8_K_XL (reference)

Runs: `ink-llama-q8kxl-answers` (ctx 32768)

```
llama-server -m Inkling-2-Mini-UD-Q8_K_XL.gguf -c 32768 --host 127.0.0.1 --port 8081 -np 1 --jinja --chat-template-file templates/inkling-nothink.jinja --chat-template-kwargs '{"reasoning_effort": "none"}' -lv 4
```

## Ollama: Inkling-2-Mini UD-IQ3_XXS

This run did not finish: Ollama 0.40.16 could not load the model (unknown model architecture `inkling2_loop`).

Runs: `ink-ollama-iq3xxs-speed` (ctx 34816)

```
OLLAMA_HOST=127.0.0.1:11500 OLLAMA_CONTEXT_LENGTH=<ctx> OLLAMA_KEEP_ALIVE=-1 OLLAMA_NUM_PARALLEL=1 OLLAMA_MAX_LOADED_MODELS=1 ollama serve
```

Ollama then started its own llama-server with:

```
llama-server --model <ollama blob> --port 58053 --host 127.0.0.1 --no-webui --offline -c 34816 -np 1 --log-verbosity 4 --no-log-prefix --no-log-timestamps --flash-attn auto -b 2048 -ub 2048 --context-shift --keep 4
```

## mlx-lm: Inkling-2-Mini MLX 4-bit (mlx-community), mlx-lm PR #2086

Runs: `ink-mlx-4bit-speed` (ctx 32768), `ink-mlx-4bit-needleA` (ctx 32768), `ink-mlx-4bit-needleB` (ctx 32768)

mlx-lm 0.32.2 does not support Inkling yet, so this runs mlx-lm from PR #2086 (commit e2b5bbd) on mlx 0.32.4.

```
python -m mlx_lm.server --model mlx-community/Inkling-2-Mini-4bit --port 8082 --chat-template @file:templates/inkling-nothink.jinja --chat-template-args '{"reasoning_effort": "none"}'
```

## Strata: Qwen3.8-Flash-Next IQ3_S, default (only Strata loads IQ3_S in 64 GB)

Runs: `qwen-strata-iq3s-speed` (ctx 34816)

```
strata --serve --pack packs/iq3_s --native Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S-00001-of-00002.gguf --ple-gguf Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S-00002-of-00002.gguf --expert-profile expert-profile.bin --expert-cache 64 --prefill auto --spec 2 --suffix-draft 0 --max-context 34816 --mmap-experts --prompt-cache-spread
```

## Strata: Qwen3.8-Flash-Next Q2_0, default

Runs: `qwen-strata-q2-speed` (ctx 34816), `qwen-strata-q2-needleA` (ctx 32768), `qwen-strata-q2-needleB` (ctx 32768), `qwen-strata-q2-answers` (ctx 32768)

```
strata --serve --pack packs/q2_0 --native Qwen3.8-Flash-Next-GSQ-RCO-Q2_0-00001-of-00002.gguf --ple-gguf Qwen3.8-Flash-Next-GSQ-RCO-Q2_0-00002-of-00002.gguf --expert-profile expert-profile.bin --expert-cache 64 --prefill auto --suffix-draft 0 --max-context 34816 --mmap-experts --prompt-cache-spread --draft dflash2 --draft-model dflash2/qwen3.8-flash-next-dflash2.q4_0-selq4.pack --draft-fallback none --mtp-draft-vocab dflash2/draft_vocab.bin --spec 6 --draft-conf 0.5
```

```
strata --serve --pack packs/q2_0 --native Qwen3.8-Flash-Next-GSQ-RCO-Q2_0-00001-of-00002.gguf --ple-gguf Qwen3.8-Flash-Next-GSQ-RCO-Q2_0-00002-of-00002.gguf --expert-profile expert-profile.bin --expert-cache 64 --prefill auto --suffix-draft 0 --max-context 32768 --mmap-experts --prompt-cache-spread --draft dflash2 --draft-model dflash2/qwen3.8-flash-next-dflash2.q4_0-selq4.pack --draft-fallback none --mtp-draft-vocab dflash2/draft_vocab.bin --spec 6 --draft-conf 0.5
```

## llama.cpp: Qwen3.8-Flash-Next Q2_0

Runs: `qwen-llama-q2-speed` (ctx 34816), `qwen-llama-q2-needleA` (ctx 32768), `qwen-llama-q2-needleB` (ctx 32768), `qwen-llama-q2-answers` (ctx 32768)

```
llama-server -m Qwen3.8-Flash-Next-GSQ-RCO-Q2_0-00001-of-00002.gguf -c 34816 --host 127.0.0.1 --port 8081 -np 1 --jinja -lv 4
```

```
llama-server -m Qwen3.8-Flash-Next-GSQ-RCO-Q2_0-00001-of-00002.gguf -c 32768 --host 127.0.0.1 --port 8081 -np 1 --jinja -lv 4
```

## Strata: Qwen3.8-Flash-Next Q2_0, DFlash2 and MTP drafting off

Runs: `qwen-strata-q2-off-speed` (ctx 34816), `qwen-strata-q2-off-answers` (ctx 32768)

```
strata --serve --pack packs/q2_0 --native Qwen3.8-Flash-Next-GSQ-RCO-Q2_0-00001-of-00002.gguf --ple-gguf Qwen3.8-Flash-Next-GSQ-RCO-Q2_0-00002-of-00002.gguf --expert-profile expert-profile.bin --expert-cache 64 --prefill auto --suffix-draft 0 --max-context 34816 --mmap-experts --prompt-cache-spread
```

```
strata --serve --pack packs/q2_0 --native Qwen3.8-Flash-Next-GSQ-RCO-Q2_0-00001-of-00002.gguf --ple-gguf Qwen3.8-Flash-Next-GSQ-RCO-Q2_0-00002-of-00002.gguf --expert-profile expert-profile.bin --expert-cache 64 --prefill auto --suffix-draft 0 --max-context 32768 --mmap-experts --prompt-cache-spread
```

Strata config: drafting `off`, backend metal.

## Ollama: Qwen3.8-Flash-Next Q2_0

Runs: `qwen-ollama-q2-speed` (ctx 34816)

```
OLLAMA_HOST=127.0.0.1:11500 OLLAMA_CONTEXT_LENGTH=<ctx> OLLAMA_KEEP_ALIVE=-1 OLLAMA_NUM_PARALLEL=1 OLLAMA_MAX_LOADED_MODELS=1 ollama serve
```

Ollama then started its own llama-server with:

```
llama-server --model <ollama blob>/model-00001-of-00002.gguf --port 56311 --host 127.0.0.1 --no-webui --offline -c 34816 -np 1 --log-verbosity 4 --no-log-prefix --no-log-timestamps --load-mode none --flash-attn auto -b 512 -ub 512 --context-shift --keep 4
```

## llama.cpp: perplexity and KL divergence (Inkling 2 Mini)

`ink-ppl-q8-base`:

```
llama-perplexity -m Inkling-2-Mini-UD-Q8_K_XL.gguf -f quality-set.txt -c 1024 --kl-divergence-base base-inkling.kld
```

`ink-ppl-iq3xxs`:

```
llama-perplexity -m Inkling-2-Mini-UD-IQ3_XXS.gguf -f quality-set.txt -c 1024 --kl-divergence-base base-inkling.kld --kl-divergence
```

## Not run

Ollama 0.40.16 could not load Inkling 2 Mini (unknown model architecture `inkling2_loop`). Qwen3.8-Flash-Next on mlx-lm and the Qwen Q8_0 reference do not fit in 64 GB.

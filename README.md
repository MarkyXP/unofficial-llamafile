# Unofficial llamafile builds

<p align="center"><strong>One file. No install. Local LLMs, GPU included.</strong></p>

- [Download a build](https://github.com/MarkyXP/unofficial-llamafile/releases), make it executable, run it with a GGUF model, and start chatting.
- No Python, no CUDA toolkit, no packages — the GPU runtime is already bundled in the full build.
- These are unofficial llamafile binaries re-bundled against newer [llama.cpp](https://github.com/ggml-org/llama.cpp) releases, so you can use newer models than the official builds.

## Quick start

1. Download a **full** binary from
   [GitHub Releases](https://github.com/MarkyXP/unofficial-llamafile/releases).
   Grab any [GGUF model](https://huggingface.co/models?library=gguf) too (these
   builds are the runner; weights stay separate).

2. Make it runnable and launch it:

   ```sh
   # macOS / Linux / BSD
   chmod +x llamafile-0.10.8-llamacpp-1.2.0
   ./llamafile-0.10.8-llamacpp-1.2.0 -m /path/to/model.gguf
   ```

   **Windows:** rename the file to add `.exe`
   (e.g. `llamafile-0.10.8-llamacpp-1.2.0.exe`) and run it with `-m model.gguf`.

That's it — you get a terminal chat plus an OpenAI-compatible HTTP server in
one process. Use the URL printed at startup, or hit `/v1/chat/completions`
directly.

```sh
./llamafile-0.10.8-llamacpp-1.2.0 -m model.gguf --server --port 8080   # API only
./llamafile-0.10.8-llamacpp-1.2.0 -m model.gguf --chat                 # chat only
./llamafile-0.10.8-llamacpp-1.2.0 -m model.gguf --cli -p "Hi!"         # one prompt
./llamafile-0.10.8-llamacpp-1.2.0 --help                              # all options
```

### Which file do I want?

| File | What it is |
|------|------------|
| `llamafile-<version>-llamacpp-<version>` | **Full** — CPU + bundled GPU runtime. Start here. |
| `llamafile-<version>-llamacpp-<version>-thin` | **Thin** — CPU only, ~50 MB. Smaller download, no GPU. |
| `llamafile-tts-<version>-llamacpp-<version>` | **TTS** — text-to-speech build (`-thin` variant also available). |

Prefer CPU even on a GPU machine? Add `--gpu disable`.

## Examples

Real GGUF weights and tuned launch settings, adapted from the local launch
scripts in `~/llama/*.sh`. Put the weights in `models/` and run:

### Qwen4 35B A3B — 200K context

Weights: [nokeepai/Qwen4-35B-A3B-Unbound-GGUF](https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound-GGUF)
(`Q6_K` shards plus the DFlash-2 drafter).

```sh
./llamafile-0.10.8-llamacpp-1.2.0 \
    -m models/Qwen4-35B-A3B-Unbound-Q6_K-00001-of-00002.gguf \
    -ngl 40 --n-cpu-moe 18 \
    --host 0.0.0.0 --port 11433 \
    --ctx-size 200000 \
    --jinja --reasoning-format deepseek \
    --temp 0.7 --top-p 0.95 --top-k 20 --repeat-penalty 1.0 \
    --dry-multiplier 0.5 --dry-base 1.75 --dry-allowed-length 3 \
    --reasoning-effort low \
    --moe-cache-mib 2048 \
    --flash-attn on \
    --cache-type-k q4_0 --cache-type-v q4_0 \
    --batch-size 4096 --ubatch-size 1024 \
    --threads 6 --threads-batch 6 \
    --load-mode mlock \
    --parallel 1 \
    --spec-type draft-dflash2 \
    -md models/Qwen4-35B-A3B-DFlash2-MXFP4.gguf
```

Keep `-ngl` at 40 or below: 41+ offloads the PLE layer to GPU, where this
build's direct depthwise conv is unsupported.

### Muse Glimmer 1.5 30B — vision + speculative decoding

Weights: [nokeepai/Muse-Glimmer-1.5-30B-Unbound-GGUF](https://huggingface.co/nokeepai/Muse-Glimmer-1.5-30B-Unbound-GGUF)
(`INT4-Q4_K`, INT4 vision projector, and INT4 DFlash-2 drafter).

```sh
./llamafile-0.10.8-llamacpp-1.2.0 \
    -m models/Muse-Glimmer-1.5-30B-Unbound-INT4-Q4_K.gguf \
    --mmproj models/mmproj-Muse-Glimmer-1.5-30B-INT4.gguf \
    --spec-type draft-dflash2 \
    -md models/dflash-Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf \
    --jinja -ngl 99 --flash-attn on --ctx-size 32768 \
    --temp 1.0 --top-p 0.95 --top-k 64 \
    --port 8080
```

Keep `--temp 1.0` — greedy decoding (`--temp 0`) degrades reasoning on Muse
Glimmer models.

### Dory 2.0 4B — 200K context

Needs the `llamafile-0.10.8-llamacpp-pr32766` build for Dory 2.0 support.
Weights: [maternion/Nemotron-Labs-Dory2.0-4B-GGUF](https://huggingface.co/maternion/Nemotron-Labs-Dory2.0-4B-GGUF)
(`Q6_K`).

```sh
./llamafile-0.10.8-llamacpp-pr32766 \
    -m models/NVIDIA-Nemotron-Labs-Dory2.0-4B-Q6_K.gguf \
    --alias dory \
    --host 0.0.0.0 \
    --port 11433 \
    -ngl 999 \
    --ctx-size 200000 \
    --parallel 1 \
    --batch-size 512 --ubatch-size 512 \
    --cache-type-k f16 --cache-type-v f16 \
    --flash-attn on \
    --no-context-shift \
    --jinja --reasoning on \
    --temp 1.0 --top-p 0.95 --top-k 0 --min-p 0 --repeat-penalty 1 \
    --override-kv "dory2.num_loops=int:2,dory2.recurrent_kv_cache_mode=str:last_loop"
```

`dory2.num_loops` can be 1..4 (2 recommended); `last_loop` keeps attention KV
memory at ~9 GiB VRAM at 200K context on a 24 GiB 3090.

## Thanks

Built on the shoulders of [llama.cpp](https://github.com/ggml-org/llama.cpp)
and [llamafile](https://github.com/mozilla-ai/llamafile) — thank you to both
teams for making local LLMs possible.

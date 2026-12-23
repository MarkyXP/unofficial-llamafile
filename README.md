# Unofficial llamafile builds

<p align="center"><strong>One file. No install. Local LLMs, GPU included.</strong></p>

[Download a build](https://github.com/MarkyXP/unofficial-llamafile/releases),
make it executable, point it at any GGUF model, and start chatting. No Python,
no CUDA toolkit, no packages — the GPU runtime is already bundled in the full
build. These are unofficial llamafile binaries re-bundled against newer
[llama.cpp](https://github.com/ggml-org/llama.cpp) releases, so you can use
newer models than the official builds.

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

### Verify your download

Each asset has a matching `.sha256` file in the same release. Put both files in
one directory and check:

```sh
sha256sum -c llamafile-0.10.8-llamacpp-1.2.0.sha256
```

## Thanks

Built on the shoulders of [llama.cpp](https://github.com/ggml-org/llama.cpp)
and [llamafile](https://github.com/mozilla-ai/llamafile) — thank you to both
teams for making local LLMs possible.

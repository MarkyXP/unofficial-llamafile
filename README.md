# Unofficial llamafile builds

Unofficial llamafile builds, re-bundled against specific llama.cpp releases.
They exist so embedding workloads can use newer llama.cpp versions than the
official builds; if they are useful to you, feel free to use them.

Binaries are published as [GitHub Releases](https://github.com/MarkyXP/unofficial-llamafile/releases),
one per llama.cpp version. Each binary has a matching `.sha256` file for
verification (`sha256sum -c <file>.sha256`).

## Naming convention

Release tags are `llamacpp-<version>`, where `<version>` is the llama.cpp
version **without** a leading `v`: upstream `v1.2.0` gives `llamacpp-1.2.0`,
while a build-number release keeps its prefix, e.g. `llamacpp-b12600`. The
release title is `llama.cpp <version>` and the body is
`llamafile <llamafile version> re-bundled against llama.cpp <version>`. The llamafile version comes from `llamafile/version.h` in the source tree (0.10.8 for v1.2.0).

Assets follow `llamafile-<llamafile version>-llamacpp-<version>` (full) and
`llamafile-<llamafile version>-llamacpp-<version>-thin` (CPU only), each with
a `.sha256` companion. TTS builds use
`llamafile-tts-<llamafile version>-llamacpp-<version>` and the matching
`-thin` name. The 0.10.7 names in the tables below are historical. The local runner copy uses the same name as the full asset, e.g. `llamafile-0.10.8-llamacpp-1.2.0`.

## Releases

### llama.cpp 0.9.0

| File | Notes |
|------|-------|
| [llamafile-0.10.7-llamacpp-0.9.0](https://github.com/MarkyXP/unofficial-llamafile/releases/download/llamacpp-0.9.0/llamafile-0.10.7-llamacpp-0.9.0) | Full (CPU + bundled CUDA DSO) |
| [llamafile-0.10.7-llamacpp-0.9.0-thin](https://github.com/MarkyXP/unofficial-llamafile/releases/download/llamacpp-0.9.0/llamafile-0.10.7-llamacpp-0.9.0-thin) | CPU only |

### llama.cpp 1.0.0

| File | Notes |
|------|-------|
| [llamafile-0.10.7-llamacpp-1.0.0](https://github.com/MarkyXP/unofficial-llamafile/releases/download/llamacpp-1.0.0/llamafile-0.10.7-llamacpp-1.0.0) | Full (CPU + bundled CUDA DSO, sm_75/80/86/89/90/120f) |
| [llamafile-0.10.7-llamacpp-1.0.0-thin](https://github.com/MarkyXP/unofficial-llamafile/releases/download/llamacpp-1.0.0/llamafile-0.10.7-llamacpp-1.0.0-thin) | CPU only |
| [llamafile-tts-0.10.7-llamacpp-1.0.0](https://github.com/MarkyXP/unofficial-llamafile/releases/download/llamacpp-1.0.0/llamafile-tts-0.10.7-llamacpp-1.0.0) | TTS (text-to-speech), CPU + bundled CUDA DSO |
| [llamafile-tts-0.10.7-llamacpp-1.0.0-thin](https://github.com/MarkyXP/unofficial-llamafile/releases/download/llamacpp-1.0.0/llamafile-tts-0.10.7-llamacpp-1.0.0-thin) | TTS (text-to-speech), CPU only |

### llama.cpp b12600

| File | Notes |
|------|-------|
| [llamafile-0.10.7-llamacpp-b12600](https://github.com/MarkyXP/unofficial-llamafile/releases/download/llamacpp-b12600/llamafile-0.10.7-llamacpp-b12600) | Full (CPU + bundled CUDA DSO), with legacy Inkling 2 loop support |
| [llamafile-0.10.7-llamacpp-b12600-thin](https://github.com/MarkyXP/unofficial-llamafile/releases/download/llamacpp-b12600/llamafile-0.10.7-llamacpp-b12600-thin) | CPU only |

### llama.cpp 1.2.0

| File | Notes |
|------|-------|
| `llamafile-0.10.8-llamacpp-1.2.0` | Full (CPU + bundled CUDA DSO) |
| `llamafile-0.10.8-llamacpp-1.2.0-thin` | CPU only |

### llama.cpp PR #32766 (Dory 2.0 support)

Built from [ggml-org/llama.cpp#32766](https://github.com/ggml-org/llama.cpp/pull/32766)
head `957aeb2` (draft; includes rectangular GDN support from #32765).

| File | Notes |
|------|-------|
| `llamafile-0.10.8-llamacpp-pr32766` | Full (CPU + bundled CUDA DSO), with Dory 2.0 support |
| `llamafile-0.10.8-llamacpp-pr32766-thin` | CPU only |

## How these are built

Builds come from `/home/mark/code/llamafile` on the matching llama.cpp branch.
The complete, copyable procedure is documented in that repo's `RELEASE.md`;
the short version is below.

1. **Patches.** On a clean submodule,
   `./llama.cpp.patches/apply-patches.sh --tolerant` applies the standard
   llamafile patches and leaves `*.rej` files where upstream drifted. Reconcile
   those by hand for each new llama.cpp version. For v1.2.0 that included
   source-list updates in `BUILD.mk` (renamed/new model files, `server-service.cpp`,
   wuffs), TinyBLAS guards in the CUDA sources, and a gcc-15 `--compiler-bindir`
   for nvcc. Do not rerun the script on an already-patched working tree.

2. **Thin binary.** Build with:

   ```sh
   cd /home/mark/code/llamafile
   make -j"$(nproc)" 'o//llamafile/llamafile'
   ```

   This produces `o/llamafile/llamafile`. Use the `o//` spelling; a single-`o/`
   target path is not a make rule and silently reports "up to date".

   After changing any header, force-rebuild the dependent objects first (see
   `RELEASE.md`). Otherwise the binary has an ABI mismatch and segfaults.

 3. **CUDA DSO.** A new llama.cpp version changes the GGML ABI, so rebuild the
    DSO; reusing an older one segfaults. CUDA 13.x rejects gcc 16, so give nvcc
    a gcc-15 bindir:

    ```sh
    mkdir -p /tmp/cuda-bindir /tmp/ggmllibs
    ln -sf /usr/bin/gcc-15 /tmp/cuda-bindir/gcc
    ln -sf /usr/bin/g++-15 /tmp/cuda-bindir/g++
    cd /home/mark/code/llamafile
    ./llamafile/cuda.sh --minimize-size -j"$(nproc)" \
        --compiler-bindir /tmp/cuda-bindir --output /tmp/ggmllibs/ggml-cuda.so
    ```

    The file must be named exactly `ggml-cuda.so` (the name `zipalign`
    records and the loader looks for). Only reuse an embedded DSO when the
    llama.cpp version is unchanged.

4. **Bundle.**

   ```sh
   cp o/llamafile/llamafile /tmp/llamafile-full
   ./o/third_party/zipalign/zipalign -j0 /tmp/llamafile-full /tmp/ggmllibs/ggml-cuda.so
   python3 -c "import zipfile; z=zipfile.ZipFile('/tmp/llamafile-full'); print(z.getinfo('ggml-cuda.so').file_size)"
   ```

 5. **Install and checksum.** Set `VERSION` to the normalized llama.cpp
    version from the naming section, derive the asset names, copy the full
    binary here as `llamafile-$LF_VERSION-llamacpp-$VERSION` and the thin one
    as `llamafile-$LF_VERSION-llamacpp-$VERSION-thin`, then regenerate the `.sha256`
    files with `sha256sum` and verify them. Also copy the full binary to
    `~/llama/llamafile/$FULL` for local runs:

    ```sh
    VERSION=1.2.0      # example; no leading v
    LF_VERSION=0.10.8  # from llamafile/version.h
    FULL="llamafile-${LF_VERSION}-llamacpp-${VERSION}"
    THIN="${FULL}-thin"
    cp /tmp/llamafile-full "$FULL"
    cp /home/mark/code/llamafile/o/llamafile/llamafile "$THIN"
    sha256sum "$FULL" > "$FULL.sha256"
    sha256sum "$THIN" > "$THIN.sha256"
    sha256sum -c "$FULL.sha256" "$THIN.sha256"
    cp /tmp/llamafile-full "/home/mark/llama/llamafile/${FULL}"
    ```

6. **Test.** Check `--version`, a tiny-model CLI run, then the target model on
   GPU. For the 200,192-token context on a 24 GiB RTX 3090, include
   `--ubatch-size 128`; the default 512 asks for a ~26.8 GiB compute buffer
   and fails. Use `--server` for headless tests (the combined TUI needs a
   TTY). A working server responds to `/v1/chat/completions` at about 35
   tokens/s.

7. **Publish.** Run `./publish.sh <version>` from this directory (e.g.
   `./publish.sh 1.2.0`; a leading `v` is stripped automatically). It pushes
   the docs and creates or updates the `llamacpp-<version>` release with the
   binaries and checksums derived from the naming convention. Running it with
   no argument republishes the existing 0.9.0, 1.0.0 and b12600 releases.

Binary assets are intentionally not tracked in git (see `.gitignore`); they are
release assets only.

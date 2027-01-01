# AGENTS.md

Maintainer notes for the unofficial llamafile builds. User-facing documentation
lives in `README.md`.

## Repo layout

- `README.md` is the docs-only content pushed to GitHub `main` by `publish.sh`.
- Binary assets (`llamafile-*`) and their `.sha256` companions are gitignored
  (see `.gitignore`); they are release assets only, built and staged in this
  directory for publishing.
- The complete, copyable build procedure lives in `/home/mark/code/llamafile/RELEASE.md`.

## Naming convention

Release tags are `llamacpp-<version>`, where `<version>` is the llama.cpp
version **without** a leading `v`: upstream `v1.2.0` gives `llamacpp-1.2.0`,
while a build-number release keeps its prefix, e.g. `llamacpp-b12600`. The
release title is `llama.cpp <version>` and the body is
`llamafile <llamafile version> re-bundled against llama.cpp <version>`. The
llamafile version comes from `llamafile/version.h` in the source tree (0.10.8
for v1.2.0).

Assets follow `llamafile-<llamafile version>-llamacpp-<version>` (full,
CPU + bundled CUDA DSO) and `llamafile-<llamafile version>-llamacpp-<version>-thin`
(CPU only), each with a `.sha256` companion. TTS builds use
`llamafile-tts-<llamafile version>-llamacpp-<version>` and the matching `-thin`
name. The 0.10.7 names in the release tables of `README.md` are historical.

Examples from already-published releases:
`llamacpp-0.9.0` → `llamafile-0.10.7-llamacpp-0.9.0`,
`llamacpp-1.0.0` → `llamafile-0.10.7-llamacpp-1.0.0` and
`llamafile-tts-0.10.7-llamacpp-1.0.0`,
`llamacpp-b12600` → `llamafile-0.10.7-llamacpp-b12600`.

## Checksums

Every release asset has a `.sha256` companion (`<hash>  <filename>`) uploaded
alongside the binary. Generate and check them here:

```sh
sha256sum "$FULL" > "$FULL.sha256"
sha256sum "$THIN" > "$THIN.sha256"
sha256sum "$TTS" > "$TTS.sha256"
sha256sum "$TTS_THIN" > "$TTS_THIN.sha256"
sha256sum -c "$FULL.sha256" "$THIN.sha256" "$TTS.sha256" "$TTS_THIN.sha256"
```

`sha256sum -c` expects the binary in the same directory as the `.sha256` file.
`README.md` documents the user-side verification command.

## Release-specific notes

Published releases and their direct asset URLs (`https://github.com/MarkyXP/unofficial-llamafile/releases/download/<tag>/<asset>`). GitHub sets `published_at` server-side and does not allow backdating it; for retroactively published builds, the original build timestamp is recorded in the release body and the annotated git tag is backdated with `GIT_COMMITTER_DATE`:

- **llamacpp-0.9.0** (0.10.7): `llamafile-0.10.7-llamacpp-0.9.0`,
  `llamafile-0.10.7-llamacpp-0.9.0-thin`, plus `.sha256` companions.
- **llamacpp-1.0.0** (0.10.7): `llamafile-0.10.7-llamacpp-1.0.0`,
  `llamafile-0.10.7-llamacpp-1.0.0-thin`,
  `llamafile-tts-0.10.7-llamacpp-1.0.0`,
  `llamafile-tts-0.10.7-llamacpp-1.0.0-thin`, plus `.sha256` companions.
  Full builds bundle CUDA for sm_75/80/86/89/90/120f.
- **llamacpp-b12600** (0.10.7): `llamafile-0.10.7-llamacpp-b12600`,
  `llamafile-0.10.7-llamacpp-b12600-thin`, plus `.sha256` companions;
  legacy Inkling 2 loop support. Staged locally; not published on GitHub.
- **llamacpp-1.1.1** (0.10.8): `llamafile-0.10.8-llamacpp-1.1.1`,
  `llamafile-0.10.8-llamacpp-1.1.1-thin`, plus `.sha256` companions.
  Built `2026-12-12 12:11:48 +1100` (`2026-12-12T01:11:48Z`); published
  retroactively with a backdated tag and the original build time recorded in
  the release notes. No TTS variant.
- **llamacpp-1.2.0** (0.10.8): `llamafile-0.10.8-llamacpp-1.2.0`,
  `llamafile-0.10.8-llamacpp-1.2.0-thin`, plus `.sha256` companions.
  Built `2026-12-17 23:05:32 +1100` (`2026-12-17T12:05:32Z`); published
  retroactively with a backdated tag and the original build time recorded in
  the release notes. No TTS variant.
- **llamacpp-1.3.0** (0.10.8, published): `llamafile-0.10.8-llamacpp-1.3.0`,
  `llamafile-0.10.8-llamacpp-1.3.0-thin`,
  `llamafile-tts-0.10.8-llamacpp-1.3.0`,
  `llamafile-tts-0.10.8-llamacpp-1.3.0-thin`, plus `.sha256` companions.
  Rebuilt `2027-01-01` to fix the default combined TUI chat staying silent:
  the combined-mode shutdown callback was registered on the server router path
  instead of the instance path, so the TUI thread waited forever. No Dory 2.0
  support; keep `llamacpp-pr32766` for Dory 2.0.
- **llamacpp-pr32766** (0.10.8, published): `llamafile-0.10.8-llamacpp-pr32766`,
  `llamafile-0.10.8-llamacpp-pr32766-thin`,
  `llamafile-tts-0.10.8-llamacpp-pr32766`,
  `llamafile-tts-0.10.8-llamacpp-pr32766-thin`, plus `.sha256` companions.
  Built from [ggml-org/llama.cpp#32766](https://github.com/ggml-org/llama.cpp/pull/32766)
  head `957aeb2` (draft; includes rectangular GDN support from #32765), with
  Dory 2.0 support.

Upstream references: [llama.cpp](https://github.com/ggml-org/llama.cpp),
[llamafile](https://github.com/mozilla-ai/llamafile),
[official llamafile docs](https://docs.mozilla.ai/llamafile).

## Building

Builds come from `/home/mark/code/llamafile` on the matching llama.cpp branch.
See that repo's `RELEASE.md` for full explanations; the short version is below.

1. **Patches.** On a clean submodule,
   `./llama.cpp.patches/apply-patches.sh --tolerant` applies the standard
   llamafile patches and leaves `*.rej` files where upstream drifted. Reconcile
   those by hand for each new llama.cpp version. For v1.2.0 that included
   source-list updates in `BUILD.mk` (renamed/new model files,
   `server-service.cpp`, wuffs), TinyBLAS guards in the CUDA sources, and a
   gcc-15 `--compiler-bindir` for nvcc. Do not rerun the script on an
   already-patched working tree.

2. **Thin binary.** Build with:

   ```sh
   cd /home/mark/code/llamafile
   make -j"$(nproc)" 'o//llamafile/llamafile'
   ```

   This produces `o/llamafile/llamafile`. Use the `o//` spelling; a single-`o/`
   target path is not a make rule and silently reports "up to date". After
   changing any header, force-rebuild the dependent objects first (see
   `RELEASE.md`); otherwise the binary has an ABI mismatch and segfaults.

   Also build the TTS variant (`llamafile-tts`), which wraps llama.cpp's
   `tools/tts/tts.cpp` with llamafile's GPU/sandbox infrastructure and is built
   for every release:

   ```sh
   make -j"$(nproc)" 'o//llamafile/llamafile-tts'
   ```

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

   The file must be named exactly `ggml-cuda.so` (the name `zipalign` records
   and the loader looks for). Only reuse an embedded DSO when the llama.cpp
   version is unchanged.

4. **Bundle.** Append the same CUDA DSO to both full binaries:

   ```sh
   cp o/llamafile/llamafile /tmp/llamafile-full
   cp o/llamafile/llamafile-tts /tmp/llamafile-tts-full
   ./o/third_party/zipalign/zipalign -j0 /tmp/llamafile-full /tmp/ggmllibs/ggml-cuda.so
   ./o/third_party/zipalign/zipalign -j0 /tmp/llamafile-tts-full /tmp/ggmllibs/ggml-cuda.so
   python3 -c "import zipfile; z=zipfile.ZipFile('/tmp/llamafile-full'); print(z.getinfo('ggml-cuda.so').file_size)"
   ```

5. **Install and checksum.** Set `VERSION` to the normalized llama.cpp version
   from the naming section, derive the asset names, copy both full binaries here
   as `$FULL` / `$TTS` and both thin ones as `$THIN` / `$TTS_THIN`, then generate
   and verify their `.sha256` files. Also copy the standard full binary to
   `~/llama/llamafile/$FULL` for local runs:

   ```sh
   VERSION=1.2.0      # example; no leading v
   LF_VERSION=0.10.8  # from llamafile/version.h
   FULL="llamafile-${LF_VERSION}-llamacpp-${VERSION}"
   THIN="${FULL}-thin"
   TTS="llamafile-tts-${LF_VERSION}-llamacpp-${VERSION}"
   TTS_THIN="${TTS}-thin"
   cp /tmp/llamafile-full "$FULL"
   cp /home/mark/code/llamafile/o/llamafile/llamafile "$THIN"
   cp /tmp/llamafile-tts-full "$TTS"
   cp /home/mark/code/llamafile/o/llamafile/llamafile-tts "$TTS_THIN"
   sha256sum "$FULL" > "$FULL.sha256"
   sha256sum "$THIN" > "$THIN.sha256"
   sha256sum "$TTS" > "$TTS.sha256"
   sha256sum "$TTS_THIN" > "$TTS_THIN.sha256"
   sha256sum -c "$FULL.sha256" "$THIN.sha256" "$TTS.sha256" "$TTS_THIN.sha256"
   cp /tmp/llamafile-full "/home/mark/llama/llamafile/${FULL}"
   ```

6. **Test.** Check `--version`, a tiny-model CLI run, then the target model on
   GPU. For the 200,192-token context on a 24 GiB RTX 3090, include
   `--ubatch-size 128`; the default 512 asks for a ~26.8 GiB compute buffer and
   fails. Use `--server` for headless tests (the combined TUI needs a TTY). A
   working server responds to `/v1/chat/completions` at about 35 tokens/s.

## Publishing

Run `./publish.sh <version>` from this directory (e.g. `./publish.sh 1.2.0`; a
leading `v` is stripped automatically). An optional second argument overrides
the release notes. It pushes `main` and creates or updates the
`llamacpp-<version>` release with the binaries and checksums derived from the
naming convention, including the TTS full/thin assets. Running it with no argument
republishes the existing 0.9.0, 1.0.0 and b12600 releases. A fine-grained PAT
scoped to this repo with Contents: Read and write and Releases: Read and write
is prompted for and should be revoked afterwards.

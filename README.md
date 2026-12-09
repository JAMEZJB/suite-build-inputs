# suite-build-inputs

Pinned third-party files that the JB Theatre Tools app builds download.

Each file here is an **unmodified copy** of an upstream release, kept so that a build does not stop working when the
upstream download goes away. Nothing in this repository is built or changed by us. The files are attached to the
Releases of this repository; each release has a folder here that says where its files came from, their SHA-256
checksums, and their licence.

## ffmpeg-9.1-macos

FFmpeg 9.1 and FFprobe 9.1 for macOS, static builds by Martin Riedl
([ffmpeg.martin-riedl.de](https://ffmpeg.martin-riedl.de)). Apple Silicon (arm64) and Intel (x64). They run on
macOS 12 and later and are signed by the builder (Developer ID Application: Martin Riedl).

| File in the release | Upstream file | SHA-256 |
| --- | --- | --- |
| `ffmpeg-9.1-macos-arm64.zip` | `https://ffmpeg.martin-riedl.de/download/macos/arm64/1795207104_9.1/ffmpeg.zip` | `1f66e9a690a7f1c9e60b012379f8869c11818d1797f45b21dbb2f2564ba61ae1` |
| `ffprobe-9.1-macos-arm64.zip` | `https://ffmpeg.martin-riedl.de/download/macos/arm64/1795207104_9.1/ffprobe.zip` | `6ef2df5f575042923a28537ab37adf936f28bf3e7b85de23a1447ed447ec1dbd` |
| `ffmpeg-9.1-macos-x64.zip` | `https://ffmpeg.martin-riedl.de/download/macos/amd64/1795212433_9.1/ffmpeg.zip` | `35b3d82cccc2c1d644d49d15f5e57eb913a08ef68f798042c90eecec62c51f1e` |
| `ffprobe-9.1-macos-x64.zip` | `https://ffmpeg.martin-riedl.de/download/macos/amd64/1795212433_9.1/ffprobe.zip` | `41ca7b7cba7992e33f1da3f1bf54db8ec103a4d387b1bfac3162062e8b1074ad` |

Only the file names differ from upstream; the bytes are the same, so the checksums above are also the ones the
upstream site publishes next to each file. They are repeated in
[`ffmpeg-9.1-macos/SHA256SUMS`](ffmpeg-9.1-macos/SHA256SUMS).

### Licence

These builds are configured with `--enable-gpl --enable-version3`, so they are licensed under the
**GNU General Public License, version 3 or later** ([`COPYING.GPLv3`](COPYING.GPLv3)). They include x264, x265,
libass and the other libraries listed, with their versions, in
[`ffmpeg-9.1-macos/versions-arm64.txt`](ffmpeg-9.1-macos/versions-arm64.txt) and
[`ffmpeg-9.1-macos/versions-x64.txt`](ffmpeg-9.1-macos/versions-x64.txt) (the upstream build's own `versions.txt`,
which also gives the full `configure` line). Each library keeps its own licence.

### Source code

- FFmpeg 9.1: <https://ffmpeg.org/releases/ffmpeg-9.1.tar.xz>
- The build script that downloads and builds FFmpeg and every bundled library, at the versions listed in the
  `versions-*.txt` files: <https://git.martin-riedl.de/ffmpeg/build-script>

If either link stops working, open an issue on this repository and the source will be provided.

### Checking a download

```bash
shasum -a 256 -c SHA256SUMS
```

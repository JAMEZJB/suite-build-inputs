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

## ffmpeg-9.1-windows

FFmpeg 9.1 for Windows, with `ffmpeg.exe` and `ffprobe.exe` in each zip. The x64 file is the "release essentials"
build by Gyan Doshi ([gyan.dev](https://www.gyan.dev/ffmpeg/builds/)); the arm64 file is a GPL build of the 9.1
release branch by BtbN ([FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds)).

| File in the release | Upstream file | SHA-256 |
| --- | --- | --- |
| `ffmpeg-9.1-windows-x64.zip` | `https://github.com/GyanD/codexffmpeg/releases/download/9.1/ffmpeg-9.1-essentials_build.zip` | `b9bbbb3acece000cbeec994f856649354e52c773807841e78908374b24d658fd` |
| `ffmpeg-9.1-windows-arm64.zip` | `https://github.com/BtbN/FFmpeg-Builds/releases/download/autobuild-2026-12-10-15-30/ffmpeg-n9.1-34-g0cad0744d7-winarm64-gpl-9.1.zip` | `ad7d65411293e03e4396d0fde51eb4f0d9b77d892bedb06a86c8a6d41a261e30` |

Only the file names differ from upstream; the bytes are the same. The checksums are the ones GitHub reports for the
upstream files, and the arm64 one is also in that upstream release's `checksums.sha256`. They are repeated in
[`ffmpeg-9.1-windows/SHA256SUMS`](ffmpeg-9.1-windows/SHA256SUMS).

### Licence

Both builds are configured with `--enable-gpl --enable-version3`, so they are licensed under the
**GNU General Public License, version 3 or later** ([`COPYING.GPLv3`](COPYING.GPLv3)); each zip carries the licence
text. They include x264, libass and other libraries, each under its own licence. The x64 zip's own `README.txt`
lists the bundled libraries and their versions.

### Source code

- x64: FFmpeg 9.1, the commit the build names in its `README.txt`:
  <https://github.com/FFmpeg/FFmpeg/commit/74e4393595cf2b5857f0da925c4e0dd74ea306e5>, also
  <https://ffmpeg.org/releases/ffmpeg-9.1.tar.xz>. The libraries and their versions are in that `README.txt`.
- arm64: FFmpeg on the `release/9.1` branch at
  <https://github.com/FFmpeg/FFmpeg/commit/0cad0744d7b8346c4100412f72cf338f814862d9>. The scripts that download and build FFmpeg and every bundled
  library are <https://github.com/BtbN/FFmpeg-Builds> at the tag `autobuild-2026-12-10-15-30`.

If a link stops working, open an issue on this repository and the source will be provided.


## libreoffice-26.8.3.1

LibreOffice 26.8.3.1 installers from The Document Foundation: the macOS disk images for Apple Silicon (aarch64) and
Intel (x86-64), and the Windows x64 installer. The app inside each macOS disk image is signed and notarised by its
maker (Developer ID Application: The Document Foundation, 7P5S3ZLCN7).

| File in the release | Upstream file | SHA-256 |
| --- | --- | --- |
| `LibreOffice_26.8.3.1_MacOS_aarch64.dmg` | `https://downloadarchive.documentfoundation.org/libreoffice/old/26.8.3.1/mac/aarch64/LibreOffice_26.8.3.1_MacOS_aarch64.dmg` (as first published, see below) | `de943203795e5057785f65515063e2db5eb60b0bb6d8e2534fec59e5cc5fb988` |
| `LibreOffice_26.8.3.1_MacOS_x86-64.dmg` | `https://downloadarchive.documentfoundation.org/libreoffice/old/26.8.3.1/mac/x86_64/LibreOffice_26.8.3.1_MacOS_x86-64.dmg` | `b9d0061af6f447c2aa3a866a11a77d66e56fe1b7cbd7020442ade7a92a3a6f6b` |
| `LibreOffice_26.8.3.1_Win_x86-64.msi` | `https://downloadarchive.documentfoundation.org/libreoffice/old/26.8.3.1/win/x86_64/LibreOffice_26.8.3.1_Win_x86-64.msi` | `0e6918c273eabbdbbd800ee0dacbbf130a14c13c2e4cec861b06dd59e015bf94` |

The file names and the bytes are the upstream ones. The checksums are repeated in
[`libreoffice-26.8.3.1/SHA256SUMS`](libreoffice-26.8.3.1/SHA256SUMS).

The Intel disk image and the Windows installer are the files the upstream archive serves, fetched on 21 December
2026; their checksums are the ones the archive publishes next to each file (`.sha256`).

The Apple Silicon disk image is the one the archive served when 26.8.3.1 was first published (signed on
10 November 2026). On 28 November 2026 the archive replaced both macOS disk images with re-signed ones, so the file it
serves today under the same name has a different checksum (`66524a2350123ab7dfd48c76be86f3e8e371fb2e2acb606cd0e734e9aa455454`).
The earlier file is kept here because our builds were pinned to it. That replacement is the reason these installers
are kept in this repository at all.

### Licence

LibreOffice is licensed under the **Mozilla Public License, version 2.0** (<https://www.mozilla.org/MPL/2.0/>), and
includes components under other open-source licences. Each installer carries the full licence texts, and they are
listed at <https://www.libreoffice.org/about-us/licenses/>.

### Source code

- LibreOffice 26.8.3.1: <https://downloadarchive.documentfoundation.org/libreoffice/old/26.8.3.1/src/>

If the link stops working, open an issue on this repository and the source will be provided.

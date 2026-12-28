# opus-tools Windows Builds

This repository builds statically linked Windows x64 executable packages from upstream
[xiph/opus-tools](https://github.com/xiph/opus-tools) and the latest stable
[xiph/opus](https://github.com/xiph/opus),
[xiph/libopusenc](https://github.com/xiph/libopusenc), and
[xiph/opusfile](https://github.com/xiph/opusfile) releases.

The workflow checks upstream daily and can also be run manually for a specific ref or `libopus` tag.
When the target GitHub release already exists, the scheduled job exits without rebuilding it.

## Output

Each GitHub release contains:

- `opusenc.exe` (statically linked, FLAC input enabled)
- `opusdec.exe` (statically linked)
- `opusinfo.exe` (statically linked)
- `COPYING.txt` (upstream BSD-3-Clause license)
- `BUILD_INFO.txt` with exact source commits, bundled library tags, and build settings

The packaged archive name is:

```text
opus-tools-<opus-tools-version>-libopus-<libopus-version>-x64.zip
```

## Manual Build

Open the `Build opus-tools Windows x64` workflow and run it with:

- `ref`: optional upstream `xiph/opus-tools` ref (empty uses `master`)
- `opus_tag`: optional upstream `xiph/opus` tag such as `v1.6.1` (empty uses latest stable tag)
- `force`: rebuild and replace release assets if the release already exists

## Upstream Licenses

This repository only contains build automation (MIT). Built `opus-tools` binaries are subject to
the upstream BSD-3-Clause license terms:

- https://github.com/xiph/opus-tools/blob/master/COPYING
- https://github.com/xiph/opus/blob/main/COPYING
- https://github.com/xiph/libopusenc/blob/main/COPYING
- https://github.com/xiph/opusfile/blob/main/COPYING

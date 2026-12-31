# FrameProxy v0.1.0

FrameProxy creates lightweight MOV editing proxies from explicitly selected local camera clips, verifies them, and writes a portable source/proxy manifest. No source is moved, deleted, renamed or rewritten. A proxy is **lossy** and is not an archival replacement for your camera original.

## Run

Requirements: Python 3.10+ and FFmpeg/FFprobe (with libx264 enabled) on PATH. No Python runtime dependencies, API keys, internet access, or accounts are required. Source package only; no installer or GUI.

From the extracted source folder:

```
python -m frameproxy --help
python -m frameproxy "Camera A.mov" "Camera B.mp4" --out "D:/Proxies"
```

The output directory must already exist. To install as a command:

```
python -m pip install .
frameproxy "Camera A.mov" --out "D:/Proxies"
```

Default proxy encoding: H.264 (libx264, CRF 24, yuv420p), maximum 1280×720 while retaining orientation and aspect ratio within 1% rounding tolerance, no upscaling. Original native frame rate is preserved, not forced to a delivery standard. Audio streams are individually mapped to signed 24-bit little-endian PCM at their original sample rates and channel counts. Example:

```
python -m frameproxy shot.mov --out proxies --width 960 --height 540 --manifest proxies/shot_manifest.csv
```

Files are named `SOURCE_STEM.proxy.mov`. The default manifest is `OUT/FrameProxy_manifest.json`; choose a new `.json` or `.csv` filename with `--manifest`. Paths are relative to the manifest's directory if on the same volume, absolute across volumes. The JSON report contains full per-stream QC details. CSV contains nested audio/color mapping where applicable, plus key checksums and timing.

Existing proxies or manifests, duplicate source selections, and colliding destination names are refused before work. Do not select inputs with the same basename in a batch; process them into separate output directories. The CLI can process valid clips in a batch even if another has a QC failure, and lists all outcomes in its manifest. Return 0 = all passed, 2 = one or more held, 1 = setup/report failure.

## What gets verified before a proxy appears

1. Explicit source identity and SHA-256 before processing.
2. FFprobe decoded presentation timestamps, frame count, original frame-rate cadence, final frame duration where observed, and container video duration when present.
3. Every original decoded audio stream: number of channels, layout when known, sample rate, total decoded samples per channel, continuous timestamps and start relative to video.
4. Canonical decoded interleaved PCM24 SHA-256 independently computed per source and proxy audio stream. This detects a different waveform or swapped mapping even with the same timing. Audio with precision above 24 bits is deliberately converted; this does not certify original encoded audio bitstream identity.
5. FFmpeg encodes in a temporary output-directory child folder, mapping streams explicitly and passing frame timestamps through.
6. Read back the actual encoded proxy with FFprobe/FFmpeg. Compare every frame presentation timestamp relative to video start (maximum one timestamp tick tolerance), native FPS and duration, every audio stream's sample rate/channel count/layout/sample count/PCM24 checksum, audio start relative to video and duration, embedded timecode and known color tags. Original and proxy absolute video-start PTS are reported separately; timeline origin may shift to zero.
7. Rehash source and hash the encoded proxy. If all checks pass, publish an atomic hardlink without replacing anything. If a check fails, the temporary proxy is removed and the manifest says HOLD without a proxy path.

Input timecode must be an unambiguous existing HH:MM:SS:FF or supported drop-frame HH:MM:SS;FF value. Conflicting/malformed timecodes are held, and absent timecode remains absent. Timecode is not invented from filename or wall clock. Explicit stream mapping is recorded, including actual language/title where available; arbitrary metadata is not copied, and omissions are recorded. The tool does not claim to preserve every camera/vendor metadata field, subtitles, alternate video, cover art, ancillary data or chapters.

## Limits to know

- **VFR/irregular cadence is refused** in v0.1.0 instead of quietly converting it. Cadence is verified against declared rational rates across all decoded frames within one source timestamp tick. Extremely short or very coarsely timestamped footage may be ambiguous. Interlaced, rotated, anamorphic/non-square-pixel and HDR/Dolby Vision footage are also refused.
- Exactly one playable video stream is required; every audio stream is mapped in order. Audio with gaps/overlaps beyond a timestamp-tick-plus-sample tolerance is refused. Additional non-timecode streams are explicitly omitted in the manifest.
- Filesystem must support same-volume atomic no-clobber hardlinks (e.g. NTFS/ext4); unsupported removable-drive/network filesystems are held rather than publishing a possibly partial proxy. Use a supported local destination.
- Known color tags must survive; unsupported color/timing metadata is held. Proxy uses lossy 8-bit picture even for higher-bit-depth SDR inputs. Chroma, picture fidelity, lens metadata and color appearance are not independently certified. Proxy size is not guaranteed smaller, especially when source compression is already strong or PCM audio dominates; the report includes actual byte sizes.
- FFmpeg/FFprobe read only supported local file demuxers, excluding playlists/remote URLs, and run with timeouts. Use current FFmpeg on trusted media. Full decoded timestamp inventories can require substantial memory and time for very long clips.
- No automatic relinking, clip edits, NLE timeline imports, or frame/audio drift correction. Review playback in the intended editing application before relying on the proxy.
- ProRes proxy encoding is intentionally excluded because the local test could not verify its color-range metadata consistently. Do not call this a ProRes proxy generator.

## Tests

```
python -m unittest discover -s tests -v
```

16 synthetic tests on Linux/FFmpeg 7.1.6/Python 3.12: actual camera-like H.264 clips at 23.976, 24, 25, 29.97 drop-frame and 60 FPS, nonzero embedded timecode, PCM/AAC input, different sample rates, multiple audio tracks with nonzero offset, silent clips, CSV and JSON manifests, batch processing, wrong-sound detection, mismatched frame count, VFR refusal, multi-video refusal, invalid media, collision/overwrite protections and atomic publication. Synthetic waveforms are mathematical test signals only. Source/archive extraction verification is included in the local release check. Windows/Linux CI is configured but not yet verified on hosted runners. No real camera project or NLE compatibility is claimed.

## License

No public reuse license is included with this release.

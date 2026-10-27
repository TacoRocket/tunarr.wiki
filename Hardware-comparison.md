## More from your hardware. Better Tunarr for everyone.

We spend our time making Tunarr do more with the hardware you already own, especially small, low-power PCs. We cut unnecessary video-processing work, make better use of built-in hardware, and put those improvements through everyday viewing.

Our goal is to get useful patches upstream so these improvements become part of Tunarr itself. This fork is where we develop, test, and use that work while helping it move upstream.

## What that work has delivered

Our hardware options delivered **61.1% more video processed per second** with five HDR streams and **73.1% less CPU work** in a separate three-stream playback test. The same Intel PC kept up with five simultaneous HDR streams where stock Tunarr fell behind.

These options are worth considering if HDR video conversion is stretching your Intel TV server. There is a picture tradeoff: the optional HDR conversion looked darker in our reference scene. The same options reduced maximum SDR throughput, so leave them off if that tradeoff does not suit your viewing. The default fork performed close to stock.

Measured October 27, 2026, on an **Intel Core i3-1220P**. Stock Tunarr 2026.10.4 versus the public `2026.10.4-fork.1` container. The [upstream documentation](https://tunarr.com/) covers general Tunarr usage; this page explains the fork's optional hardware changes.

## Throughput: how much video can it process?

Five simultaneous copies of the same clip, allowed to run as fast as possible. Results average two runs with the route order reversed.

| Workload | Stock | Fork defaults | Fork hardware options | Options versus stock |
| --- | ---: | ---: | ---: | ---: |
| HDR10 to SDR, speed per stream | 0.653× | 0.656× | 1.052× | **61.1% faster** |
| HDR10 to SDR, total frames/sec | 78.34 | 78.67 | 126.22 | |
| SDR, speed per stream | 2.096× | 2.030× | 1.754× | **16.3% slower** |
| SDR, total frames/sec | 314.07 | 304.13 | 262.84 | |

**1× means keeping up with playback.** Stock fell behind with five copies of this HDR excerpt; the optional path kept up, with about 5% margin. That is a result for this clip, not a five-channel guarantee. Speed measures video processed per second, not bytes transferred.

## How hard does the PC work during playback?

We also limited three HDR streams to normal playback speed so both versions could deliver the same service. Each processed 45 seconds of video, with 1,080 frames per stream.

| Measurement | Stock | Fork hardware options |
| --- | ---: | ---: |
| Playback speed per stream | 1.003× | 1.011× |
| Accumulated FFmpeg CPU time | 104.60 seconds | **28.11 seconds** |
| General render engine busy | 89.58% | **2.45%** |
| Video engine busy | 50.47% | 52.61% |
| VideoEnhance engine busy | 0.10% | 48.69% |

**73.1% less CPU time** means less accumulated CPU work across the three FFmpeg processes. CPU seconds can exceed elapsed time because multiple cores work simultaneously; this is not a whole-machine CPU utilization percentage.

General render activity fell by 87.13 percentage points while VideoEnhance took on more work. That leaves the general render engine less occupied for other tasks, though we did not measure a second workload using that capacity or wall-outlet power. This was one short sample per route, stock first.

For five SDR streams at normal playback speed, general render activity also fell, from 38.10% to 1.69%, and both routes kept up. CPU time rose from 20.74 to 26.90 seconds. For SDR, these options offer a render-offload tradeoff rather than an across-the-board efficiency win.

## Options and picture tradeoff

All routes used VAAPI hardware decoding and H.264 encoding. The optional route additionally enabled:

- Low-power encoding (`vaapiLowPower`) in the transcode profile.
- Driver-default scaling: `TUNARR_VAAPI_DEFAULT_SCALING=1`.
- Fixed-Hable VAAPI HDR conversion: `TUNARR_VAAPI_HABLE_LUT=1`.

See the [container setup and hardware limits](https://github.com/TacoRocket/tunarr/blob/main/docs/fork-container.md) before enabling them.

The fixed-Hable HDR curve does not adapt to scenes like the OpenCL control and looked darker in our reference scene. This is **not an identical-picture speedup**. Leave the HDR option unset to retain OpenCL. All six short validation outputs decoded cleanly; the default fork's decoded 48-frame samples matched stock byte for byte. The optional outputs differed.

<details>
<summary>Test setup and exact container identities</summary>

- HDR input: *I Am Groot* S01E01, 3840×2160 HDR10 at 24 fps. SDR input: *The Eric Andre Show* S02E09, 1440×1080 anamorphic at 29.97 fps. Excerpts began at 60 seconds; media stayed on the same read-only NAS.
- Output: 1920×1080 H.264, 8 Mbps with a 16 Mbps buffer; AAC stereo at 192 kbps. Native audio, GOP and HLS settings were preserved. Each maximum-rate run processed 720 frames per stream.
- Commands came from the two packaged applications using isolated configuration copies. Replays changed pacing, excerpt/frame limits and output locations. They included decode, filters, audio, encode and HLS muxing, but not HTTP delivery or player decoding.
- GPU activity is the mean of the middle 60% of each run from `intel_gpu_top`. CPU time is FFmpeg's accumulated user plus system time. Maximum throughput uses the slowest worker's FFmpeg elapsed time. Other media tests were excluded; unrelated background services remained running.
- Twenty-five valid runs are retained, including the repeated throughput runs and supplemental playback-rate checks. One interrupted run was excluded. Short tests establish neither long-term playback reliability nor results on other hardware.

This compares **whole packages**: stock uses FFmpeg 7.1.1 / Intel iHD 25.4.6; the fork uses FFmpeg 8.1.2 / Intel iHD 26.1.5. The gains cannot be attributed to one patch. No CRT shader or local compatibility wrapper was active, so these numbers do not measure direct-NV12 shader improvements.

Stock:

```text
ghcr.io/chrisbenincasa/tunarr@sha256:6a23935eae275a771f81494e16b591a716baa3bda320c7e7ddbea363cf4900a4
```

Fork:

```text
ghcr.io/tacorocket/tunarr@sha256:6b9fbe9e16230a4eb207e7dcdd646ae24418a2b9b745cec24005dff3fcd0574b
```

The [release notes](https://github.com/TacoRocket/tunarr/blob/main/docs/fork-container.md#source-and-maintenance) identify the source revisions and build recipe. Raw evidence and installation configuration remain private.

</details>

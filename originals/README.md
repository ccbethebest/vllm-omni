# Original MiniMax-H3 outputs from the historical Case 03 run

These files come from the patched 9330f20d run described in the [benchmark report](../README.md). Every link preserves the generated video and audio streams. Equal hashes across repetitions and arms share one file.

| Case | Baseline | A and B |
|---|---|---|
| 01 Iced coffee | [Original MP4](01-baseline.mp4) | [Original MP4](01-A-B.mp4) |
| 02 Surf bay | [Original MP4](02-baseline.mp4) | [Original MP4](02-A-B.mp4) |
| 03 Flower shop and dog | [Original MP4](03-baseline.mp4) | [Original MP4](03-A-B.mp4) |
| 04 Cats in a reading nook | [Original MP4](04-baseline.mp4) | [Original MP4](04-A-B.mp4) |
| 05 Lakeside camp | [Original MP4](05-baseline.mp4) | [Original MP4](05-A-B.mp4) |

[Output mapping and stream timing](media.csv) covers all 45 timed requests. FFmpeg decoded each distinct MP4 without errors. Audio and video stream start and end timestamps agree within one video frame. This check measures stream timing only.

[Stage timings in seconds](stages.csv) use rank 0 pipeline timers and the server MP4 encoding timer. The forward total includes prompt encoding, media encoding, DiT and decode. The two residual columns report time unassigned within and outside forward. Overlapping work limits causal interpretation.

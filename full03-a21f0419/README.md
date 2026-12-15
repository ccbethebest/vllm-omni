# MiniMax-H3 Ref2VA · 03 full test on [a21f0419](https://github.com/ccbethebest/vllm-omni-SR/commit/a21f04194f86014418dd2ac4a81fd1cb30b74f39)

## Five cases on a21f0419 · four NPUs per request

The four complete configurations below used the same submitted code. Each case had eight HD image references, the same prompt and seed in every arm, 8 denoising steps with the step-600 LoRA fused, MXFP8 transformer weights, 0.8 video block sparsity and RF-v3 Eagle mixed-precision attention. No separate cache patch was applied.

**Overlap and reordering together vs A** changed mean E2E / DiT by **-1.14% / -1.31%**. B had lower E2E in 5/5 cases and lower DiT in 5/5. A, O and B produced identical MP4 bytes for all 15 matched requests. Peak allocated memory changed by +3.96 GiB per device from A to B.

Each latency is the equal-weight mean of five case medians in seconds. Each case median uses three timed requests. Memory is the highest per-rank peak in GiB across timed requests.

| Arm | Image sparsity | Ref KV | Overlap | Reorder | E2E / DiT (s) | Allocated / reserved (GiB) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Base | Dense | Off | Off | Off | 106.792 / 91.466 | 66.50 / 69.92 |
| A | 0.9 | Resident | Off | Off | 100.484 / 85.301 | 69.69 / 76.34 |
| O | 0.9 | Resident | On | Off | 98.628 / 83.408 | 73.56 / 82.78 |
| B | 0.9 | Resident | On | On | 99.335 / 84.183 | 73.65 / 82.49 |

### Latency by case

E2E / DiT in seconds. Negative changes mean lower latency.

| Case | Base | A | O | B | B vs A |
| --- | ---: | ---: | ---: | ---: | ---: |
| 01 Iced coffee | 93.630 / 79.767 | 88.091 / 74.486 | 86.613 / 73.025 | 86.911 / 73.366 | -1.34% / -1.50% |
| 02 Surf bay | 91.991 / 78.049 | 86.446 / 72.730 | 85.417 / 71.777 | 85.766 / 72.159 | -0.79% / -0.79% |
| 03 Flower shop and dog | 121.330 / 104.605 | 115.735 / 99.127 | 114.520 / 97.819 | 114.934 / 98.344 | -0.69% / -0.79% |
| 04 Cats in a reading nook | 106.281 / 91.050 | 99.516 / 84.406 | 96.803 / 81.592 | 97.844 / 82.704 | -1.68% / -2.02% |
| 05 Lakeside camp | 120.727 / 103.859 | 112.631 / 95.755 | 109.787 / 92.828 | 111.222 / 94.340 | -1.25% / -1.48% |
| **Mean** | 106.792 / 91.466 | 100.484 / 85.301 | 98.628 / 83.408 | 99.335 / 84.183 | -1.14% / -1.31% |

| Change | E2E / DiT change | E2E / DiT difference (s) | Peak allocated change (GiB) |
| --- | ---: | ---: | ---: |
| A vs Base · Image sparsity and KV | -5.91% / -6.74% | -6.308 / -6.165 | +3.19 |
| O vs A · Overlap alone | -1.85% / -2.22% | -1.856 / -1.892 | +3.87 |
| B vs O · Add reordering | +0.72% / +0.93% | +0.707 / +0.774 | +0.09 |
| B vs A · Overlap and reordering | -1.14% / -1.31% | -1.148 / -1.118 | +3.96 |
| B vs Base · All features | -6.98% / -7.96% | -7.456 / -7.283 | +7.15 |

DiT represents 84.9% of A's E2E latency using the ratio of the two means. O isolates overlap and B vs O isolates reordering when overlap is already enabled. B had lower E2E than O in 0/5 cases and lower DiT in 0/5. These are fixed-order comparisons with three samples per cell. They cannot identify exposed collective time or establish statistical significance.

### VBench and output checks

The six VBench dimensions below are separate scores. Higher dynamic degree means more clips classified as dynamic. A higher value alone does not establish better overall quality.

| Dimension | Base | A | O | B | B − Base |
| --- | ---: | ---: | ---: | ---: | ---: |
| Subject consistency | 0.71258 | 0.70254 | 0.70254 | 0.70254 | -0.01004 |
| Background consistency | 0.85113 | 0.85796 | 0.85796 | 0.85796 | +0.00683 |
| Motion smoothness | 0.98397 | 0.98308 | 0.98308 | 0.98308 | -0.00089 |
| Dynamic degree | 1.00000 | 1.00000 | 1.00000 | 1.00000 | +0.00000 |
| Imaging quality | 0.67594 | 0.68244 | 0.68244 | 0.68244 | +0.00650 |
| Aesthetic quality | 0.61311 | 0.63228 | 0.63228 | 0.63228 | +0.01916 |

Adding image sparsity and the cache together changed the generated files in all five cases. Subject consistency and motion smoothness decreased slightly, background consistency, imaging quality and aesthetic quality increased, and dynamic degree stayed constant. Only A/O/B are byte-identical within each case. The benchmark does not establish quality equivalence to Base. All 12 distinct originals passed full video and audio decoding. The start and end timestamps differed by less than one video frame. This checks stream timing, not semantic synchronization.

| Case | Size | Frames at 24 fps | Duration (s) | Original MP4 with audio | Comparison |
| --- | ---: | ---: | ---: | ---: | ---: |
| 01 Iced coffee | 1344 × 768 | 192 | 8 | [Base](../originals/01-baseline.mp4) · [A / O / B](../originals/01-A-B.mp4) | [Base / A / B](../comparisons/01_8s_iced_coffee.mp4) |
| 02 Surf bay | 1344 × 768 | 192 | 8 | [Base](../originals/02-baseline.mp4) · [A / O / B](../originals/02-A-B.mp4) | [Base / A / B](../comparisons/02_8s_surf_bay.mp4) |
| 03 Flower shop and dog | 768 × 1344 | 243 | 10.125 | [Base](../originals/03-baseline.mp4) · [A / O / B](../originals/03-A-B.mp4) | [Base / A / B](../comparisons/03_10s_flower_shop_dog.mp4) |
| 04 Cats in a reading nook | 768 × 1344 | 243 | 10.125 | [Base](../originals/04-baseline.mp4) · [A / O / B](../originals/04-A-B.mp4) | [Base / A / B](../comparisons/04_10s_cats_reading_nook.mp4) |
| 05 Lakeside camp | 1344 × 768 | 294 | 12.25 | [Base](../originals/05-baseline.mp4) · [A / O / B](../originals/05-A-B.mp4) | [Base / A / B](../comparisons/05_12s_lake_camp.mp4) |

The original files are deduplicated by SHA-256. All 45 timed Base/A/B files also matched the earlier comparison sources, so the existing side-by-side videos apply to these three arms. The montages use Base audio. The original links preserve each arm's audio.

[All 75 output records](./outputs.csv) · [Decoded stream hashes](./decoded-streams.csv) · [66 request timings plus 9 warm-ups](./stages.csv) · [Case statistics](./case-stats.csv) · [Deltas](./comparisons.csv) · [VBench scores](./vbench.csv) · [All 396 score mappings](./vbench-mapping.csv)

<details>
<summary>Per-case VBench scores, latency spread and allocator peaks</summary>

| Case / arm | Subject | Background | Motion | Dynamic | Imaging | Aesthetic |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 01 / Base | 0.70410 | 0.86936 | 0.98343 | 1.00000 | 0.65679 | 0.65157 |
| 01 / A | 0.68219 | 0.85579 | 0.98278 | 1.00000 | 0.67155 | 0.64861 |
| 01 / O | 0.68219 | 0.85579 | 0.98278 | 1.00000 | 0.67155 | 0.64861 |
| 01 / B | 0.68219 | 0.85579 | 0.98278 | 1.00000 | 0.67155 | 0.64861 |
| 02 / Base | 0.81027 | 0.87486 | 0.97573 | 1.00000 | 0.75365 | 0.69587 |
| 02 / A | 0.80097 | 0.87732 | 0.98046 | 1.00000 | 0.75530 | 0.70230 |
| 02 / O | 0.80097 | 0.87732 | 0.98046 | 1.00000 | 0.75530 | 0.70230 |
| 02 / B | 0.80097 | 0.87732 | 0.98046 | 1.00000 | 0.75530 | 0.70230 |
| 03 / Base | 0.60321 | 0.77796 | 0.98121 | 1.00000 | 0.69498 | 0.56974 |
| 03 / A | 0.61129 | 0.81109 | 0.97708 | 1.00000 | 0.71282 | 0.62240 |
| 03 / O | 0.61129 | 0.81109 | 0.97708 | 1.00000 | 0.71282 | 0.62240 |
| 03 / B | 0.61129 | 0.81109 | 0.97708 | 1.00000 | 0.71282 | 0.62240 |
| 04 / Base | 0.68539 | 0.85359 | 0.98888 | 1.00000 | 0.67143 | 0.50668 |
| 04 / A | 0.65821 | 0.86011 | 0.98511 | 1.00000 | 0.65963 | 0.53020 |
| 04 / O | 0.65821 | 0.86011 | 0.98511 | 1.00000 | 0.65963 | 0.53020 |
| 04 / B | 0.65821 | 0.86011 | 0.98511 | 1.00000 | 0.65963 | 0.53020 |
| 05 / Base | 0.76721 | 0.88219 | 0.99061 | 1.00000 | 0.60284 | 0.64171 |
| 05 / A | 0.76364 | 0.88369 | 0.98995 | 1.00000 | 0.61287 | 0.65785 |
| 05 / O | 0.76364 | 0.88369 | 0.98995 | 1.00000 | 0.61287 | 0.65785 |
| 05 / B | 0.76364 | 0.88369 | 0.98995 | 1.00000 | 0.61287 | 0.65785 |

| Case / arm | E2E median / min / max (s) | DiT median / min / max (s) | Allocated / reserved (GiB) |
| --- | ---: | ---: | ---: |
| 01 / Base | 93.630 / 93.479 / 94.545 | 79.767 / 79.767 / 80.517 | 64.10 / 65.91 |
| 01 / A | 88.091 / 87.568 / 88.774 | 74.486 / 74.127 / 75.127 | 67.89 / 72.62 |
| 01 / O | 86.613 / 85.985 / 86.777 | 73.025 / 72.393 / 73.042 | 71.94 / 78.70 |
| 01 / B | 86.911 / 86.759 / 87.208 | 73.366 / 72.916 / 73.623 | 72.01 / 78.70 |
| 02 / Base | 91.991 / 91.798 / 92.113 | 78.049 / 77.998 / 78.306 | 64.05 / 65.85 |
| 02 / A | 86.446 / 86.117 / 86.531 | 72.730 / 72.569 / 72.970 | 67.75 / 72.41 |
| 02 / O | 85.417 / 85.133 / 85.577 | 71.777 / 71.386 / 71.841 | 71.59 / 77.81 |
| 02 / B | 85.766 / 85.570 / 85.776 | 72.159 / 71.991 / 72.162 | 71.66 / 77.93 |
| 03 / Base | 121.330 / 121.319 / 121.349 | 104.605 / 104.523 / 104.609 | 65.80 / 69.11 |
| 03 / A | 115.735 / 115.636 / 115.972 | 99.127 / 99.029 / 99.259 | 69.69 / 76.34 |
| 03 / O | 114.520 / 114.462 / 114.873 | 97.819 / 97.461 / 98.094 | 73.55 / 82.78 |
| 03 / B | 114.934 / 114.769 / 114.987 | 98.344 / 98.097 / 98.368 | 73.63 / 82.49 |
| 04 / Base | 106.281 / 106.198 / 106.979 | 91.050 / 90.950 / 91.737 | 65.36 / 69.39 |
| 04 / A | 99.516 / 98.912 / 99.940 | 84.406 / 83.781 / 84.801 | 68.59 / 73.44 |
| 04 / O | 96.803 / 96.301 / 96.909 | 81.592 / 80.957 / 81.662 | 73.17 / 79.33 |
| 04 / B | 97.844 / 97.651 / 98.033 | 82.704 / 82.518 / 82.901 | 73.25 / 78.95 |
| 05 / Base | 120.727 / 120.725 / 120.850 | 103.859 / 103.835 / 103.960 | 66.50 / 69.92 |
| 05 / A | 112.631 / 112.631 / 112.661 | 95.755 / 95.712 / 95.806 | 68.99 / 73.31 |
| 05 / O | 109.787 / 109.653 / 109.862 | 92.828 / 92.753 / 92.858 | 73.56 / 79.39 |
| 05 / B | 111.222 / 110.945 / 111.255 | 94.340 / 94.060 / 94.412 | 73.65 / 79.46 |

</details>

<details>
<summary>Stage attribution, residency and reproduction</summary>

P50 / maximum (seconds), pooled across the 15 timed requests per arm. These statistics differ from the equal-weight means above. Forward includes both encoders, DiT and decode. Residuals are calculated before aggregation. Stage medians do not add up to E2E.

| Stage | Base | A | O | B |
| --- | ---: | ---: | ---: | ---: |
| Prompt encoding | 4.099 / 4.858 | 4.078 / 4.822 | 4.083 / 4.823 | 4.096 / 4.834 |
| Media encoding | 2.055 / 2.355 | 2.050 / 2.418 | 2.061 / 2.429 | 2.058 / 2.423 |
| DiT | 91.050 / 104.609 | 84.406 / 99.259 | 81.592 / 98.094 | 82.704 / 98.368 |
| Decode | 6.853 / 8.363 | 6.812 / 8.352 | 6.823 / 8.370 | 6.822 / 8.352 |
| Other forward | 0.437 / 0.449 | 0.418 / 0.424 | 0.428 / 0.440 | 0.419 / 0.425 |
| Forward total | 104.435 / 119.357 | 97.710 / 113.955 | 94.907 / 112.856 | 96.009 / 113.043 |
| MP4 encoding | 0.832 / 0.986 | 0.767 / 0.958 | 0.785 / 1.090 | 0.771 / 0.998 |
| Other outside forward | 1.109 / 1.341 | 1.058 / 1.286 | 1.121 / 1.339 | 1.059 / 1.271 |
| E2E | 106.281 / 121.349 | 99.516 / 115.972 | 96.803 / 114.873 | 97.844 / 114.987 |

- Two services ran concurrently on disjoint sets of four Ascend 950DT NPUs. Cases 01–03 stayed on X and 04–05 stayed on Y. Each service used one synchronous request at a time, Ulysses 4, ring 1, text TP 4, tiled VAE 4, BF16 communication and `HCCL_ALGO=allgather:mesh`. Both sets ran Base, A, O, B in that order, followed by the separate I experiment below. Each fresh service warmed up once on its first case, then ran its assigned cases three times in order. The two services finished at different times. Shared host load and hardware differences across cases can affect cross-case timing.
- E2E covers the local HTTP POST through receipt of the entire MP4, including upload of the eight reference images on each request. DiT is the synchronized rank 0 `MiniMaxH3Pipeline.diffuse` timer. All 300 [rank observations](./residency.csv) found registered parameters and DiT text and image conditioning tensors on the executing NPU. A, O and B used per-request KV with one refresh, 50 captures, 350 substitutions and zero host KV bytes or H2D reloads in all 204 [cache records](./cache.csv). No claim is made that raw JPEGs persist on the device between requests.
- [Allocator peaks](./memory.csv) were read at pipeline completion and reset after each request. The observer recorded tensor device metadata at the end of DiT. No model files were changed. All 2,717 mounted Python files in each service matched the commit.
- [VBench fd18b3d0](https://github.com/Vchitect/VBench/commit/fd18b3d055cb0fc6f066ca90fe2c3c8cbb698490) ran on CPU after generation in custom_input mode. All 12 unique files were scored afresh in six dimensions. Each arm had three identical repeats per case. Subject and background consistency weight frame transitions. Other scores average clips, with imaging quality divided by 100. Identical videos share their measured scores.
- [MindIE-SD #1087](https://gitcode.com/Ascend/MindIE-SD/pull/1087/discuss) at `403f36352aafd620e039133194535a99e733e5f0`, vLLM `0.35.0+empty`, PyTorch `2.13.0+cpu`, torch-npu `2.13.0.post1`. Image ID `sha256:a069e907ebcd4d4c54cc0b40f06451c1f20693e3c7072d3e0c70f74e33a1da78`. Seeds 2026121501–2026121505. [Request metadata and input hashes](./input-hashes.json). The private prompts, images and model weights limit external reproduction.

</details>

<details>
<summary>Supplementary image-sparsity-only test · cases 04 and 05</summary>

I enables 0.9 image sparsity on Base with no KV cache, overlap or reordering. These two cases are excluded from the four-arm means above. Group X ran out of memory during I warm-up while another workload occupied its devices. No timed sample from that attempt was used. The output, memory and score mappings above include these six extra timed requests and one successful warm-up on group Y. No result is imputed for 01–03.

| Case | E2E / DiT (s) | Peak GiB | Subject | Background | Motion | Dynamic | Imaging | Aesthetic | Video |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 04 Cats in a reading nook | 103.928/88.734 | 60.99 | 0.67687 | 0.86105 | 0.98578 | 1.00000 | 0.63280 | 0.54373 | [I](../full03-a21f0419/videos/04-I-cdf97670de.mp4) |
| 05 Lakeside camp | 117.852/101.059 | 61.62 | 0.76783 | 0.88796 | 0.99166 | 1.00000 | 0.59891 | 0.65481 | [I](../full03-a21f0419/videos/05-I-188abe6e76.mp4) |

</details>

## Running the five configurations

Set MODEL to the fused MiniMax-H3 model directory. Set arm to baseline, image, A, overlap or B. Use the matching attention JSON from this directory. Select the same four devices for a given case in every arm. Run the second service on a different port. For each request, POST the fields from input-hashes.json plus the matching prompt and eight input_references JPEG files in manifest order to /v1/videos/sync. The exact source inputs and fusion weights are private. The LoRA SHA-256 is `5f3a626cd72c93a8b9318d6760c510bc5092d2ab13aaba1f932c5bab07a416d3`.

```bash
export HCCL_ALGO=allgather:mesh HCCL_OP_EXPANSION_MODE=CCU_SCHED
export H3_EAGLE_QKV_FUSION=1 PYTORCH_NPU_ALLOC_CONF=expandable_segments:False
arm=A
cache=()
if [[ "$arm" != baseline && "$arm" != image ]]; then
    cache=(--kv-offload-config '{"mode":"on","kv_refresh_interval":8,"kv_host_quantization":"none","kv_packet_io":true,"kv_packet_resident":true}')
fi
vllm serve "$MODEL" --omni --host 127.0.0.1 --port 19574 --trust-remote-code \
  --task-type ref2va --num-gpus 4 --usp 4 --ring 1 --text-encoder-tp-size 4 \
  --vae-parallel-mode tile --vae-use-tiling --vae-patch-parallel-size 4 \
  --diffusion-quantization-config '{"transformer":{"method":"mxfp8"}}' \
  --diffusion-attention-config "$(cat "attention-$arm.json")" "${cache[@]}" \
  --enable-diffusion-pipeline-profiler
```

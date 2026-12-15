[Five cases on a21f0419, four complete configurations and an image-only subset](full03-a21f0419/README.md) with fresh VBench, allocator peaks and original output files.

[Five-arm test on a21f0419](head-a21f0419/README.md) includes stage timings, allocator peaks and original videos. The five-scene report below describes the earlier patched build.

# MiniMax-H3 Ref2VA · PR [#11945](https://github.com/vllm-project/vllm-omni/pull/11945) · Case 03

**With Ref sparsity and caching already enabled, turning on Ulysses overlap and token reordering together reduced mean E2E latency by 3.56% and DiT time by 3.96%.** B was faster than A on all five cases. All 15 paired A/B MP4s were byte-identical. The larger reductions of 8.45% E2E and 9.60% DiT versus baseline include the effects of Ref sparsity and caching.

> **Revision tested on 2026-12-15.** The four-NPU run used [vLLM-Omni 9330f20d](https://github.com/vllm-project/vllm-omni/commit/9330f20d828e5306d8ec42519bf0354dc74819d2) with two benchmark changes in all three arms. The first accepted and forwarded `image_sparsity`. The second allocated the packet Ref KV pool on NPU and skipped host reloads. [d652ac1c](https://github.com/vllm-project/vllm-omni/commit/d652ac1cb92232d2ba3c6885cd0c4040e26c4f04) subsequently added the configuration fix, preserving the default kwargs when sparsity is zero. That historical run used a separate residency patch. The new test uses the explicit packet residency option in the submitted code.

### What changed between arms

| Arm | Ref image block sparsity | Ref KV cache | Overlap | Reorder |
| --- | --- | --- | --- | --- |
| [Baseline](attention-baseline.json) | Off | Off | Off | Off |
| [A](attention-A.json) | 0.9 | NPU resident | Off | Off |
| [B](attention-B.json) | 0.9 | NPU resident | On | On |

All arms used the same model with fused step-600 LoRA, 8 denoising steps, MXFP8 transformer weights, 0.8 video block sparsity and RainFusion RF-v3 `mix` attention quantization with Eagle. The baseline used the same code with the features disabled. Only `overlap_comm` and `rainfusion_reorder_hoist` changed between A and B.

### Latency

Times are in seconds. Lower is better. Each case shows the median of three timed requests. The overall value gives each case equal weight. Changes use unrounded times.

| Case | E2E base | E2E A | E2E B | DiT base | DiT A | DiT B | B vs A E2E | B vs A DiT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 01 Iced coffee | 96.65 | 90.85 | 87.10 | 82.70 | 77.00 | 73.41 | -4.13% | -4.67% |
| 02 Surf bay | 94.55 | 88.62 | 86.49 | 80.67 | 74.73 | 72.70 | -2.40% | -2.73% |
| 03 Flower shop and dog | 125.63 | 118.47 | 114.88 | 108.67 | 101.56 | 98.17 | -3.03% | -3.34% |
| 04 Cats in a reading nook | 114.76 | 110.95 | 107.01 | 98.87 | 94.99 | 91.33 | -3.55% | -3.86% |
| 05 Lakeside camp | 130.85 | 125.07 | 119.45 | 113.31 | 107.49 | 102.13 | -4.49% | -4.99% |
| **Mean of medians** | 112.49 | 106.79 | 102.98 | 96.84 | 91.16 | 87.55 | -3.56% | -3.96% |

| Comparison | E2E saved (s) | E2E change | DiT saved (s) | DiT change |
| --- | ---: | ---: | ---: | ---: |
| A vs baseline | 5.699 | -5.07% | 5.685 | -5.87% |
| B vs A | 3.805 | -3.56% | 3.611 | -3.96% |
| B vs baseline | 9.504 | -8.45% | 9.297 | -9.60% |

B saved 3.805 s E2E versus A, including 3.611 s in DiT. This comparison measures the two switches together. The experiment cannot isolate overlap from reordering, or Ref sparsity from caching. These timings alone do not measure how much communication was hidden.

### Comparison videos

Left to right, the panels show **baseline, A, B**. Each uses the first timed output with the baseline audio. Labels show median latency across the three runs. The comparison videos were scaled and re-encoded for viewing. Hashes and VBench scores use the original MP4s.

| Case | Source resolution | Frames at 24 fps | Duration (s) | Side-by-side MP4 |
| --- | ---: | ---: | ---: | ---: |
| 01 Iced coffee | 1344 × 768 | 192 | 8 | [Open MP4](comparisons/01_8s_iced_coffee.mp4) |
| 02 Surf bay | 1344 × 768 | 192 | 8 | [Open MP4](comparisons/02_8s_surf_bay.mp4) |
| 03 Flower shop and dog | 768 × 1344 | 243 | 10.125 | [Open MP4](comparisons/03_10s_flower_shop_dog.mp4) |
| 04 Cats in a reading nook | 768 × 1344 | 243 | 10.125 | [Open MP4](comparisons/04_10s_cats_reading_nook.mp4) |
| 05 Lakeside camp | 1344 × 768 | 294 | 12.25 | [Open MP4](comparisons/05_12s_lake_camp.mp4) |

### VBench and output identity

| VBench dimension | Baseline | A | B | B minus baseline | B minus A |
| --- | ---: | ---: | ---: | ---: | ---: |
| Subject consistency | 0.7126 | 0.7025 | 0.7025 | -0.0100 | +0.0000 |
| Background consistency | 0.8511 | 0.8580 | 0.8580 | +0.0068 | +0.0000 |
| Motion smoothness | 0.9840 | 0.9831 | 0.9831 | -0.0009 | +0.0000 |
| Dynamic degree | 1.0000 | 1.0000 | 1.0000 | +0.0000 | +0.0000 |
| Imaging quality | 0.6759 | 0.6824 | 0.6824 | +0.0065 | +0.0000 |
| Aesthetic quality | 0.6131 | 0.6323 | 0.6323 | +0.0192 | +0.0000 |

The A/B scores matched on all six dimensions. Relative to baseline, A and B improved aesthetic quality, background consistency and imaging quality, while subject consistency and motion smoothness declined. All five cases were classified as dynamic. These observations cover five distinct inputs, with no claim of general quality equivalence.

<details>
<summary>All 45 timed requests and per-case VBench scores</summary>

| Case / arm | E2E runs 1 / 2 / 3 (s) | DiT runs 1 / 2 / 3 (s) |
| --- | ---: | ---: |
| 01 / baseline | 93.874 / 96.716 / 96.654 | 80.289 / 82.776 / 82.700 |
| 01 / A | 89.395 / 91.299 / 90.848 | 75.669 / 77.143 / 77.003 |
| 01 / B | 88.200 / 87.097 / 86.903 | 74.522 / 73.411 / 73.301 |
| 02 / baseline | 93.266 / 94.547 / 94.726 | 79.554 / 80.666 / 80.742 |
| 02 / A | 87.548 / 89.244 / 88.621 | 73.761 / 74.906 / 74.734 |
| 02 / B | 87.124 / 86.490 / 85.696 | 73.295 / 72.695 / 72.046 |
| 03 / baseline | 124.850 / 125.664 / 125.626 | 107.981 / 108.727 / 108.674 |
| 03 / A | 118.439 / 118.465 / 119.041 | 101.444 / 101.565 / 101.932 |
| 03 / B | 115.511 / 114.751 / 114.875 | 98.707 / 97.926 / 98.170 |
| 04 / baseline | 114.162 / 114.765 / 114.801 | 98.262 / 98.893 / 98.866 |
| 04 / A | 110.730 / 110.947 / 111.193 | 94.786 / 94.996 / 94.992 |
| 04 / B | 107.010 / 107.102 / 105.970 | 91.340 / 91.329 / 90.302 |
| 05 / baseline | 130.440 / 130.884 / 130.851 | 112.994 / 113.324 / 113.308 |
| 05 / A | 124.697 / 125.066 / 125.149 | 107.044 / 107.493 / 107.524 |
| 05 / B | 119.430 / 119.836 / 119.450 | 102.126 / 102.521 / 102.086 |

| Case / arm | Subject | Background | Motion | Dynamic | Imaging | Aesthetic |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 01 / baseline | 0.7041 | 0.8694 | 0.9834 | 1.0000 | 0.6568 | 0.6516 |
| 01 / A | 0.6822 | 0.8558 | 0.9828 | 1.0000 | 0.6715 | 0.6486 |
| 01 / B | 0.6822 | 0.8558 | 0.9828 | 1.0000 | 0.6715 | 0.6486 |
| 02 / baseline | 0.8103 | 0.8749 | 0.9757 | 1.0000 | 0.7536 | 0.6959 |
| 02 / A | 0.8010 | 0.8773 | 0.9805 | 1.0000 | 0.7553 | 0.7023 |
| 02 / B | 0.8010 | 0.8773 | 0.9805 | 1.0000 | 0.7553 | 0.7023 |
| 03 / baseline | 0.6032 | 0.7780 | 0.9812 | 1.0000 | 0.6950 | 0.5697 |
| 03 / A | 0.6113 | 0.8111 | 0.9771 | 1.0000 | 0.7128 | 0.6224 |
| 03 / B | 0.6113 | 0.8111 | 0.9771 | 1.0000 | 0.7128 | 0.6224 |
| 04 / baseline | 0.6854 | 0.8536 | 0.9889 | 1.0000 | 0.6714 | 0.5067 |
| 04 / A | 0.6582 | 0.8601 | 0.9851 | 1.0000 | 0.6596 | 0.5302 |
| 04 / B | 0.6582 | 0.8601 | 0.9851 | 1.0000 | 0.6596 | 0.5302 |
| 05 / baseline | 0.7672 | 0.8822 | 0.9906 | 1.0000 | 0.6028 | 0.6417 |
| 05 / A | 0.7636 | 0.8837 | 0.9900 | 1.0000 | 0.6129 | 0.6579 |
| 05 / B | 0.7636 | 0.8837 | 0.9900 | 1.0000 | 0.6129 | 0.6579 |

Imaging quality in this table is the raw per-video score divided by 100. Dynamic degree is the fraction classified as dynamic. Group scores above use the VBench aggregation for each dimension.

</details>

<details>
<summary>Hardware, software, measurement protocol and residency checks</summary>

- Four Ascend 950DT NPUs, Ulysses degree 4, ring degree 1, text encoder TP 4, tiled VAE parallelism 4, BF16 communication. `HCCL_ALGO=allgather:mesh`, `HCCL_OP_EXPANSION_MODE=CCU_SCHED`.
- [MindIE-SD PR #1087](https://gitcode.com/Ascend/MindIE-SD/pull/1087/discuss) at `403f36352aafd620e039133194535a99e733e5f0`. The benchmark image reported vLLM `0.35.0+empty`, PyTorch `2.13.0+cpu` and torch-npu `2.13.0.post1`. Image ID `sha256:a069e907ebcd4d4c54cc0b40f06451c1f20693e3c7072d3e0c70f74e33a1da78`.
- Five requests with eight HD JPEG references each. For each case the prompt, image order, seed and target shape stayed fixed across arms. Seeds 2026121501–2026121505, flow shift 12, audio flow shift 3. Requested durations were 8, 8, 10, 10 and 12 s. The video table gives the actual encoded durations.
- Weights stayed on the NPUs. Every HTTP request supplied its references anew. A and B used `kv_refresh_interval=8`, `kv_host_quantization=none` and `kv_packet_io=true`. All 128 rank summaries across 32 A/B requests, including warm-ups, recorded 50 captured layers, 350 substitutions and zero Ref KV host bytes, H2D steps and H2D bytes.
- The complete run executed baseline, A and B sequentially on the same four cards. Each arm ran one warm-up on case 01, then three rounds of cases 01–05. All 48 requests returned HTTP 200. Three earlier interrupted attempts were excluded entirely. Other cards on the host had concurrent workloads. The sample is small and arm order was fixed.
- E2E measures the same-host synchronous HTTP request through receipt of the complete MP4. DiT measures rank 0 `MiniMaxH3Pipeline.diffuse`. Startup, warm-ups and scoring are excluded.
- [VBench fd18b3d0](https://github.com/Vchitect/VBench/commit/fd18b3d055cb0fc6f066ca90fe2c3c8cbb698490) ran on CPU in `custom_input` mode after generation. Each arm produced identical bytes across all three runs of each case. The 45 timed results contained 10 unique MP4s. Equal-multiplicity duplicates were scored using representatives, with 270 video-to-dimension mappings preserved. Baseline differed from A and B in all 15 matched pairs.

</details>

### Result files

- [Per-request timings, sizes and SHA-256 hashes](timings-raw.csv) · [Case medians](timings-summary.csv) · [Exact deltas](timings-comparison.json)
- [VBench summary](vbench-summary.csv) · [Per-case scores](vbench-per-case.csv) · [All 270 score mappings](vbench-per-video.csv)
- [Ref KV checks by rank](ref-kv-checks.csv) · [Source MP4 metadata](video-validation.csv) · [Comparison video checksums and seeds](comparisons.csv)

The result files identify original outputs by filename and hash. The published media are the five synchronized comparison videos.

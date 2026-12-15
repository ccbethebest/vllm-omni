# MiniMax-H3 Ref2VA · candidate a21f0419

This directory contains the five-arm Case 03 / 01 measurements from commit [a21f0419](https://github.com/ccbethebest/vllm-omni-SR/commit/a21f04194f86014418dd2ac4a81fd1cb30b74f39). All arms used four Ascend 950DT devices and the same code. All used the same eight images, prompt, seed, step-600 fused LoRA, 8 steps and 24 fps. The original outputs preserve video and audio. Byte-identical files share links with the historical collection.

- [Request stages in seconds](stages.csv) and [unrounded summary](summary.csv). The main statistics exclude warm-ups. Maxima are the largest of three timed samples. Forward includes prompt/media encoding, DiT and decode. Other forward time and other outside-forward time are residuals.
- [Per-rank allocator peaks in bytes](memory.csv). Summary memory columns are GiB, maximum across ranks and timed samples. A logging filter reads torch.npu.max_memory_allocated and max_memory_reserved at the pipeline forward completion marker, then resets the high-water counters. These are allocator statistics, not board-wide usage.
- [Output files, stream checks and hashes](outputs.csv) and [input identities](input-hashes.json). The request hash manifest omits input contents. Matched stream start and end times check timestamp alignment only.
- [Ref KV rank summaries](cache.csv). All three cache arms used mode on, refresh interval 8, host quantization none, kv_packet_io true and kv_packet_resident true. Baseline and I omitted KV caching. Each attention JSON is the input to --diffusion-attention-config.

## Run order

1. Baseline with video sparsity 0.8 and no reference sparsity or cache.
2. A with image sparsity 0.9 and resident reference cache.
3. O as A with overlap_comm enabled.
4. B as O with rainfusion_reorder_hoist enabled.
5. I (image) as baseline with only image sparsity 0.9. The tables use feature order, so I appears ahead of A.

Start a fresh service per arm. Use one warm-up and three timed requests on the same four NPUs. Keep the serving setup identical and select the corresponding attention JSON. Set MODEL to the local fused MiniMax-H3 model directory. Use POST /v1/videos/sync with the form fields from input-hashes.json plus the matching prompt and eight input_references JPEG files in manifest order. The original input contents are private.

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

## Output comparison

[Paired checks](alignment.csv) use the first timed output of each arm. All three repeats within each arm have the same file hash. FFmpeg measured SSIM (All) and PSNR (average, dB) across all 192 aligned frames without resizing. Stream matches compare SHA-256 on FFmpeg raw video or PCM audio using the hash muxer. These metrics describe output drift and do not rank perceptual quality.

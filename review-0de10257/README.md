# A5 Ref2VA cache reuse on [0de10257](https://github.com/vllm-project/vllm-omni/commit/0de102576912c0cc40094c2b7e6c93e79f3f670b)

[Original MP4 including audio](ref2va.mp4) · [Rank counters](kv.csv) · [Worker log excerpts](cache.log) · [Runtime reuse markers](reuse.log) · [Output and stream hashes](result.json)

On 2026-12-17, one synchronous request on 8 Ascend 950DT devices returned HTTP 200. It used two reference JPEGs, eight denoising steps, an interval of 8, video block sparsity 0.8, reference-image block sparsity 0.9, and Ulysses overlap with reordering. The MiniMax-H3 Ref2VA model used the same offline step-600 fused LoRA as the older benchmark. This shorter request checks function only. It is excluded from timing and VBench summaries.

## What demonstrates the hit

All 8 workers reported one refresh, 50 layer captures and 350 layer substitutions. The latter equals seven reuse steps times 50 layers. Each worker recorded zero host cache bytes, H2D steps and H2D bytes. These counters measure reference KV activity within one request. Input files still travel over HTTP. The [device sample](devices.json) records registered parameter counts and text and visual tensor locations at DiT completion. [Allocator peaks](memory.csv) were sampled at pipeline completion. A logging filter captured that metadata without changing model code.

The request asked for 4 seconds. The encoded video lasts 4.458333 seconds and its audio lasts 4.450000 seconds. The original file has 107 h264 frames at 1344 × 768, 24/1 fps, with a 32000 Hz aac audio track. Both streams were decoded end-to-end, with decoded SHA-256 hashes recorded. The audio peak was -9.7 dBFS. The absolute start and end timestamp differences were 0.000000 s and 0.008333 s. This checks track presence and timing only.

Original MP4 SHA-256 is `adc44cda45e245c74f3d079b92854190df59e35f8041e00d12a99cbaf3d95804`.

## Environment and reproduction

- [vLLM-Omni head](https://github.com/vllm-project/vllm-omni/commit/0de102576912c0cc40094c2b7e6c93e79f3f670b) with MindIE-SD [#1087](https://gitcode.com/Ascend/MindIE-SD/pull/1087/discuss) at `403f36352aafd620e039133194535a99e733e5f0`. The server imported the candidate package from the mounted checkout. All 2,730 Python files under vllm_omni matched the local Git export. The SHA-256 of the sorted path and Git blob ID manifest is `9f7f2b0d2304ed694f360323e32b3df1146700c6cf83e0ee155fdc1f3a0c59bd`.
- vLLM 0.35.0+empty, PyTorch 2.13.0+cpu, torch-npu 2.13.0.post1. Image `quay.io/ascend/vllm-omni:nightly-20261214-e4e622c-a5`, image ID `sha256:a069e907ebcd4d4c54cc0b40f06451c1f20693e3c7072d3e0c70f74e33a1da78`.
- The earlier four-card attempt failed in prompt encoding with an out-of-memory error on a shared host. An initial eight-card launch used a mismatched VAE group and stopped during initialization. Neither produced a valid video. This run used matching parallel degrees. The machine is shared, so the result makes no latency claim.
- [Targeted pytest output](pytest-summary.txt) covers four standalone modules under pytest 8.4.2 and pytest-mock 3.17.0. The PR lists the paths, CI jobs and remaining validation limits.

Use a sourced Ascend environment with the pinned packages on the import path. Set MODEL to the fused checkpoint. Supply the two JPEGs in [request manifest](request.json) order and use the [test prompt](prompt.txt). Private weights and references limit exact reproduction. The seed is 2026121501. The following command uses [the attention file](attention.json).

```bash
export HCCL_ALGO=allgather:mesh HCCL_OP_EXPANSION_MODE=CCU_SCHED
export HF_HUB_OFFLINE=1 TRANSFORMERS_OFFLINE=1 VLLM_WORKER_MULTIPROC_METHOD=spawn VLLM_OMNI_VIDEO_SYNC_TIMEOUT=4000
export PYTORCH_NPU_ALLOC_CONF=expandable_segments:False H3_EAGLE_QKV_FUSION=1
vllm serve "$MODEL" --omni --host 127.0.0.1 --port 19683 --trust-remote-code \
  --task-type ref2va --num-gpus 8 --usp 8 --ring 1 --text-encoder-tp-size 8 \
  --vae-parallel-mode tile --vae-use-tiling --vae-patch-parallel-size 8 \
  --diffusion-quantization-config '{"transformer":{"method":"mxfp8"}}' \
  --diffusion-attention-config "$(cat attention.json)" \
  --kv-offload-config '{"mode":"on","kv_refresh_interval":8,"kv_host_quantization":"none","kv_packet_io":true,"kv_packet_resident":true}' \
  --enable-diffusion-pipeline-profiler
```

```python
import json
from pathlib import Path

import requests

form = json.loads(Path("request.json").read_text())
form.pop("reference_sha256")
form.pop("prompt_sha256")
form["prompt"] = Path("prompt.txt").read_text().strip()
form["extra_params"] = json.dumps(form["extra_params"])
with open("01.jpg", "rb") as first, open("02.jpg", "rb") as second:
    refs = [("input_references", (f.name, f, "image/jpeg")) for f in (first, second)]
    response = requests.post("http://127.0.0.1:19683/v1/videos/sync", data=form, files=refs, timeout=4000)
    response.raise_for_status()
    assert response.content[4:8] == b"ftyp"
    Path("output.mp4").write_bytes(response.content)
```

To reproduce the stream check, run `ffmpeg -xerror -i ref2va.mp4 -map 0:v:0 -map 0:a:0 -f streamhash -hash sha256 -`.

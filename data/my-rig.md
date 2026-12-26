# club-3090 rig report

Generated: 2026-12-26 18:13:59 UTC

_Redacted output (paths, host, user, tokens). Re-run with `--no-redact` for full data._

> ⚠️ **Incomplete — running without root.** These fields were skipped:
> - DIMM count / size / configured memory speed
> - PCIe ACS capability state (LnkSta is still accurate)
>
> For a complete report re-run with sudo:
>
> ```bash
> sudo bash scripts/report.sh --container flashnext-dflash --bench
> ```
>
> Worth doing before filing a CPU-offload issue: memory channels and speed are the
> variables that set throughput on those configs, and they cannot be read without root.

> ⚠️ **GPU power cap active — the throughput numbers in this report are NOT at stock power.**
> - GPU 0 capped to 220 W of 250 W default (88%)
> - GPU 1 capped to 220 W of 250 W default (88%)
>
> Treat every benchmark below as power-limited: it is not comparable to a baseline
> taken at stock power, and a deep cap can look like an engine or speculative-decoding
> regression rather than a power one. Caps commonly survive reboots (a systemd unit or
> startup script running `nvidia-smi -pl`), so a rig can boot capped without anyone
> choosing it for this run. Check and clear before comparing against any baseline:
>
> ```bash
> nvidia-smi --query-gpu=index,power.limit,power.default_limit,enforced.power.limit --format=csv
> ```

## System

- **OS:** Ubuntu 24.04.4 LTS
- **Kernel:** 6.8.0-137-generic
- **Motherboard:** C612
- **BIOS:** 5.11 (08/17/2026)
- **Environment:** bare metal
- **Locale:** en_US.UTF-8
- **Timezone:** CST
- **Uptime:** up 12 hours, 34 minutes

## CPU + RAM

- **CPU:** Intel(R) Xeon(R) CPU E5-2660 v4@ 2.00GHz
- **CPU topology:** 1 socket(s) × 14 core(s) = 14 physical, 2 thread(s)/core → 28 logical
- **NUMA nodes:** 1
- **nproc:** 28
- **RAM:** 125Gi total, 64Gi available
- **Swap:** 8.0Gi
- **Memory config:** not collected (needs root) — run `sudo dmidecode -t memory` for DIMM count / size / configured speed
- **Memory bandwidth (measured):** 55.6 GB/s STREAM Triad · 58.1 GB/s read (best with 14 thread(s) on 14 physical core(s); 3 × 256 MiB arrays) — *this*, not the rated MT/s above, is what sets CPU-offload decode throughput
  - ⚠️ The host was busy while measuring (load average 3.50): other work competes for memory bandwidth, so this can read low. Rerun when idle.
- **THP policy:** enabled=madvise · shmem_enabled=never · defrag=madvise
- **THP coverage (Shmem):** n/a — no large Shmem allocation resident (load a model to measure)
- **THP detail:** ShmemPmdMapped 0 kB · AnonHugePages 61440 kB
  - _AnonHugePages is the process heap, NOT the experts — it climbs even when the model stays on 4 KiB pages._

## Disk

- **/var/lib/docker:** 301G available, ext4 filesystem

## GPU hardware

- **GPU 0:** NVIDIA Graphics Device | 81920 MiB | driver 615.71.09 | VBIOS 92.00.67.00.01 | persistence=Enabled
  - **Power:** limit=220.00 W (88% of 250.00 W default, max=250.00 W) | current_draw=47.90 W ⚠ **CAPPED BELOW DEFAULT** — throughput on this card is power-limited, not comparable to a stock-power baseline
  - **PCIe:** x16 lanes negotiated (GPU max x16, Gen up to 2) | bus 00000000:03:00.0
- **GPU 1:** NVIDIA Graphics Device | 81920 MiB | driver 615.71.09 | VBIOS 92.00.67.00.01 | persistence=Enabled
  - **Power:** limit=220.00 W (88% of 250.00 W default, max=250.00 W) | current_draw=49.92 W ⚠ **CAPPED BELOW DEFAULT** — throughput on this card is power-limited, not comparable to a stock-power baseline
  - **PCIe:** x16 lanes negotiated (GPU max x16, Gen up to 2) | bus 00000000:04:00.0
- **ECC mode:** [N/A] (3090s don't have ECC; expect N/A)

### NVLink

<details><summary>NVLink link status</summary>

```
GPU 0: NVIDIA Graphics Device (UUID: GPU-d1b49f8d-9f98-8c55-c8db-c460d665cac5)
	 Link 0: <inactive>
	 Link 1: <inactive>
	 Link 2: <inactive>
	 Link 3: <inactive>
	 Link 4: <inactive>
	 Link 5: <inactive>
	 Link 6: <inactive>
	 Link 7: <inactive>
	 Link 8: 25 GB/s
	 Link 9: 25 GB/s
	 Link 10: 25 GB/s
	 Link 11: 25 GB/s
GPU 1: NVIDIA Graphics Device (UUID: GPU-f7e92123-f9b9-1d7d-39ca-ddb4c129a33a)
	 Link 0: <inactive>
	 Link 1: <inactive>
	 Link 2: <inactive>
	 Link 3: <inactive>
	 Link 4: <inactive>
	 Link 5: <inactive>
	 Link 6: <inactive>
	 Link 7: <inactive>
	 Link 8: 25 GB/s
	 Link 9: 25 GB/s
	 Link 10: 25 GB/s
	 Link 11: 25 GB/s
```

</details>

### Topology

<details><summary>PCIe / GPU topology matrix</summary>

```
	GPU0	GPU1	CPU Affinity	NUMA Affinity	GPU NUMA ID
GPU0	 X 	NV4	0-27	0		N/A
GPU1	NV4	 X 	0-27	0		N/A

Legend:

  X    = Self
  SYS  = Connection traversing PCIe as well as the SMP interconnect between NUMA nodes (e.g., QPI/UPI)
  NODE = Connection traversing PCIe as well as the interconnect between PCIe Host Bridges within a NUMA node
  PHB  = Connection traversing PCIe as well as a PCIe Host Bridge (typically the CPU)
  PXB  = Connection traversing multiple PCIe bridges (without traversing the PCIe Host Bridge)
  PIX  = Connection traversing at most a single PCIe bridge
  NV#  = Connection traversing a bonded set of # NVLinks
```

</details>
<details><summary>GPU peer-access matrix (topo -p2p rw)</summary>

```
 	GPU0	GPU1	
 GPU0	X	OK	
 GPU1	OK	X	

Legend:

  X    = Self
  OK   = Status Ok
  CNS  = Chipset not supported
  GNS  = GPU not supported
  TNS  = Topology not supported
  NS   = Not supported
  DR   = Disabled by regkey
  U    = Unknown
```

</details>

### PCIe / P2P detail (lspci)

<details><summary>lspci PCIe/P2P detail (LnkSta / ACS / topology)</summary>

```
_Note: sudo unavailable/non-interactive — running lspci without root; ACS capability lines may be incomplete (LnkSta still accurate)._

# lspci -t  (PCIe topology tree)
-+-[0000:00]-+-00.0
 |           +-01.0-[01]----00.0
 |           +-01.1-[02]--
 |           +-02.0-[03]----00.0
 |           +-03.0-[04]----00.0
 |           +-05.0
 |           +-05.1
 |           +-05.2
 |           +-05.4
 |           +-11.0
 |           +-14.0
 |           +-1a.0
 |           +-1b.0
 |           +-1c.0-[05]--
 |           +-1c.2-[06]----00.0
 |           +-1c.3-[07]----00.0
 |           +-1c.4-[08]----00.0
 |           +-1c.6-[09-0a]----00.0-[0a]----00.0
 |           +-1d.0
 |           +-1f.0
 |           \-1f.3
 \-[0000:ff]-+-0b.0
             +-0b.1
             +-0b.2
             +-0b.3
             +-0c.0
             +-0c.1
             +-0c.2
             +-0c.3
             +-0c.4
             +-0c.5
             +-0c.6
             +-0c.7
             +-0d.0
             +-0d.1
             +-0d.2
             +-0d.3
             +-0d.4
             +-0d.5
             +-0f.0
             +-0f.1
             +-0f.2
             +-0f.3
             +-0f.4
             +-0f.5
             +-0f.6
             +-10.0
             +-10.1
             +-10.5
             +-10.6
             +-10.7
             +-12.0
             +-12.1
             +-12.4
             +-12.5
             +-13.0
             +-13.1
             +-13.2
             +-13.3
             +-13.6
             +-13.7
             +-14.0
             +-14.1
             +-14.2
             +-14.3
             +-14.4
             +-14.5
             +-14.6
             +-14.7
             +-16.0
             +-16.1
             +-16.2
             +-16.3
             +-16.6
             +-16.7
             +-17.0
             +-17.1
             +-17.2
             +-17.3
             +-17.4
             +-17.5
             +-17.6
             +-17.7
             +-1e.0
             +-1e.1
             +-1e.2
             +-1e.3
             +-1e.4
             +-1f.0
             \-1f.2

# lspci -vvv -s 0000:03:00.0  (GPU function: LnkCap/LnkSta/ACSCap/ACSCtl)
  (no matching LnkCap/LnkSta/ACSCap/ACSCtl lines)

# lspci -vvv -s 0000:00:02.0  (upstream bridge of 0000:03:00.0: LnkCap/LnkSta/ACSCap/ACSCtl)
  (no matching LnkCap/LnkSta/ACSCap/ACSCtl lines)

# lspci -vvv -s 0000:04:00.0  (GPU function: LnkCap/LnkSta/ACSCap/ACSCtl)
  (no matching LnkCap/LnkSta/ACSCap/ACSCtl lines)

# lspci -vvv -s 0000:00:03.0  (upstream bridge of 0000:04:00.0: LnkCap/LnkSta/ACSCap/ACSCtl)
  (no matching LnkCap/LnkSta/ACSCap/ACSCtl lines)

# lspci -nnk | grep -A3 -i nvidia  (driver binding + device IDs)
03:00.0 3D controller [0302]: NVIDIA Corporation GA100 [CMP 170HX] [10de:20c2] (rev a1)
	Subsystem: NVIDIA Corporation GA100 [CMP 170HX] [10de:1585]
	Kernel driver in use: nvidia
	Kernel modules: nvidiafb, nouveau, nvidia_drm, nvidia
04:00.0 3D controller [0302]: NVIDIA Corporation GA100 [CMP 170HX] [10de:20c2] (rev a1)
	Subsystem: NVIDIA Corporation GA100 [CMP 170HX] [10de:1585]
	Kernel driver in use: nvidia
	Kernel modules: nvidiafb, nouveau, nvidia_drm, nvidia
06:00.0 Ethernet controller [0200]: Intel Corporation Ethernet Controller I226-V [8086:125c] (rev 04)
	Subsystem: Intel Corporation Ethernet Controller I226-V [8086:0000]
	Kernel driver in use: igc
```

</details>

### Full nvidia-smi

<details><summary>Full nvidia-smi output</summary>

```
Sun Dec 27 02:14:01 2026       
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 615.71.09              KMD Version: 615.71.09     CUDA UMD Version: 13.4     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA Graphics Device         On  |   00000000:03:00.0 Off |                  N/A |
| N/A   35C    P0             47W /  220W |   71557MiB /  81920MiB |      0%      Default |
|                                         |                        |             Disabled |
+-----------------------------------------+------------------------+----------------------+
|   1  NVIDIA Graphics Device         On  |   00000000:04:00.0 Off |                  N/A |
| N/A   40C    P0             49W /  220W |   71557MiB /  81920MiB |      0%      Default |
|                                         |                        |             Disabled |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0   N/A  N/A           66363      C   VLLM::Worker_TP0_EP0                  71500MiB |
|    1   N/A  N/A           66364      C   VLLM::Worker_TP1_EP1                  71500MiB |
+-----------------------------------------------------------------------------------------+
```

</details>

## Display / desktop state

- **$DISPLAY:** unset (headless)
- **Display processes running:** none detected
- **GPU 0 idle VRAM:** 71557 MiB (held by running `flashnext-dflash`)
- **GPU 1 idle VRAM:** 71557 MiB (held by running `flashnext-dflash`)

## Container runtime

- **Docker:** 29.1.3
- **NVIDIA Container Toolkit:** 1.20.0

## Stack version

- **club-3090:** not a git repo
- **Cached vLLM images:**
  - tag `nightly-22b45754ab824e0c46dd482731087a3fb8adef4f` digest `sha256:fe864df2ede66f8e2e750754a997e610721c567ca73dfc682524ee0fc660eca9` (36 hours ago)
  - tag `v0.36.0` digest `sha256:690e6f539ad5745f0637f6eb0aff180733778e80c3a15fbed66952b131456aa2` (43 hours ago)

## Settings

_Every configured setting, its effective value and where it comes from: the shell wins, then `club3090.env`, `secrets.env`, and the repo `.env` last. Secret values are always hidden, with or without `--no-redact`. The same view: `bash scripts/settings.sh show`._

- **Config dir:** `~/.config/club-3090` (not created yet)
- _No settings configured._
## Profile state

- **Profile schema version:** 1
- **Profile counts:** 12 hardware, 34 models, 5 workloads, 27 engines, 30 drafters
- **Compose registry:** 284 entries
- **Canonical scenarios:** 12
- **Calibration:**
  - gemma-4-12b: 1 rows
  - gemma-4-26b-a4b: 0 rows
  - gemma-4-31b: 3 rows
  - qwen-agentworld-35b-a3b: 1 rows
  - qwen3.6-27b: 2 rows
  - qwen3.6-35b-a3b: 1 rows
- **Active estate:** none (`~/.club3090/estate.yml` not found)

## KV math calibration

- Overall: 8/8 (100%)
- No FAIL rows. kv-calc projections should agree with measured VRAM within the ±1.5 GB error band.
<details><summary>Full kv-calc --calibration output</summary>

```
========================================================================================
Calibration — predicted per-card VRAM vs measured BENCHMARKS rows
========================================================================================

  Predicted = weights + activation + overhead + drafter + (KV capped at available).
  Budget = mem_util × VRAM. Measured = nvidia-smi peak during bench (target ≈ budget).
  Verdict ✓ iff PASS/TIGHT and measured < VRAM (boot OK).

== qwen3.6-27b ==
  compose                     predicted    budget   measured  verdict
  ─────────────────────────   ─────────  ────────  ─────────  ───────
  dual                          20.45 GB   22.80 GB    23.60 GB    PASS ✓
  minimal@64K                   21.60 GB   21.60 GB    22.40 GB   TIGHT ✓

  Verdict accuracy: 2/2 (100%)

== qwen3.6-35b-a3b ==
  compose                     predicted    budget   measured  verdict
  ─────────────────────────   ─────────  ────────  ─────────  ───────
  qwen-35b-a3b-dual             13.68 GB   22.08 GB    22.10 GB    PASS ✓

  Verdict accuracy: 1/1 (100%)

== qwen-agentworld-35b-a3b ==
  compose                     predicted    budget   measured  verdict
  ─────────────────────────   ─────────  ────────  ─────────  ───────
  dual                          19.47 GB   22.08 GB    22.87 GB    PASS ✓

  Verdict accuracy: 1/1 (100%)

== gemma-4-31b ==
  compose                     predicted    budget   measured  verdict
  ─────────────────────────   ─────────  ────────  ─────────  ───────
  gemma-dual-int8               22.80 GB   22.80 GB    22.20 GB   TIGHT ✓
  gemma-dual                    22.80 GB   22.80 GB    22.50 GB   TIGHT ✓
  gemma-dual-int8@256K          22.80 GB   22.80 GB    22.50 GB   TIGHT ✓

  Verdict accuracy: 3/3 (100%)

== gemma-4-12b ==
  compose                     predicted    budget   measured  verdict
  ─────────────────────────   ─────────  ────────  ─────────  ───────
  gemma-dual                    21.60 GB   21.60 GB    21.60 GB   TIGHT ✓

  Verdict accuracy: 1/1 (100%)

Overall: 8/8 (100%)

Notes:
  - This is a directional estimator (±1.5 GB error band on the breakdown).
  - vLLM's `gpu_worker.py` boot log is the authoritative source.
  - If predicted PASS but measured > budget, file an issue with `scripts/report.sh --bench`.
```

</details>

## Quality tooling (benchlocal-cli + sandboxes)

- **benchlocal-cli:** not installed (quality-test.sh needs it — `pip install git+https://github.com/noonghunna/benchlocal-cli.git`, Python 3.11+)
- **Latest quality result:** none found under results/quality/

## Active container

- **Name:** `flashnext-dflash`
- **Engine:** `vllm`
- **Status:** Up 12 hours
- **Ports:** 0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp
- **Image:** `vllm/vllm-openai:v0.36.0`
- **Image digest:** `sha256:690e6f539ad5745f0637f6eb0aff180733778e80c3a15fbed66952b131456aa2`
- **Build tag (OCI version):** `vllm/vllm-openai:v770a0d5eab903ce8c34f7fd24334cb190dabae94`
- **Upstream commit (OCI revision):** `770a0d5eab903ce8c34f7fd24334cb190dabae94`
- **Upstream source:** https://github.com/vllm-project/vllm

### Container Python / CUDA versions

- **PyTorch:** `torch=2.14.0+cu132 torch_cuda_build=13.2 cudnn=92400`
- **vLLM:** `0.36.0`
- **nvidia-smi inside container:**
  ```
  0, NVIDIA Graphics Device, 615.71.09
  1, NVIDIA Graphics Device, 615.71.09
  ```

### Boot log highlights

**Interconnect / P2P engagement:**
```
# engine runtime:
[vllm] AR group=tp:0 backends=CUSTOM,PYNCCL
[vllm] AR group=ep:0 backends=PYNCCL
```

**Interconnect verdict:** ✓ interconnect: NVLink engaged (custom all-reduce ON)

**NVIDIA kernel module:** open (`Dual MIT/GPL`) — P2P-capable on GeForce; whether it's granted is the `topo -p2p rw` result above (`OK` = engaged, `CNS` = board/layout still refusing). Metadata can't tell stock `nvidia-open` from a patched fork — the topo result is the proof.

**KV / state pool sizing (and EFFECTIVE limits):**
```
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:59 [gpu_worker.py:905] Available KV cache memory: 31.4 GiB
(EngineCore pid=109) INFO 12-26 06:28:28 [kv_cache_utils.py:1200] GPU KV cache size: 827,463 tokens, Maximum concurrency for 262,144 tokens per request: 3.16x
```

**Engine config (CLI flags + engine init):**
```
(APIServer pid=1) INFO 12-26 06:21:46 [startup.py:96] non-default args: {'model_tag': '/model', 'enable_auto_tool_choice': True, 'tool_call_parser': 'qwen3_coder', 'host': '0.0.0.0', 'model': '/model', 'trust_remote_code': True, 'max_model_len': 262144, 'served_model_name': ['Qwen-Flash'], 'hf_overrides': {'aux_hidden_state': 'hc_mean'}, 'reasoning_parser': 'qwen3', 'tensor_parallel_size': 2, 'enable_expert_parallel': True, 'block_size': 1680, 'gpu_memory_utilization': 0.88, 'enable_prefix_caching': True, 'mamba_ssm_cache_dtype': 'bfloat16', 'max_num_batched_tokens': 8192, 'max_num_seqs': 8, 'speculative_config': {'method': 'dflash', 'model': '/drafter', 'num_speculative_tokens': 7}}
(EngineCore pid=109) INFO 12-26 06:22:09 [core.py:162] Initializing a V1 LLM engine (v0.36.0) with config: model='/model', speculative_config=SpeculativeConfig(method='dflash', model='/drafter', num_spec_tokens=7), tokenizer='/model', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=True, dtype=torch.bfloat16, max_seq_len=262144, download_dir=None, load_format=auto, tensor_parallel_size=2, pipeline_parallel_size=1, data_parallel_size=1, decode_context_parallel_size=1, dcp_comm_backend=ag_rs, disable_custom_all_reduce=False, quantization=inc, quantization_config=None, enforce_eager=False, aux_output_config=AuxOutputConfig(enable_return_routed_experts=False, compact_layers=False, max_bytes=None, object_key_prefix=None, object_store='mooncake', object_store_extra_config={}), kv_cache_dtype=auto, device_config=cuda, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser='qwen3', reasoning_parser_plugin='', enable_in_reasoning=False), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None, per_request_spec_decode_metrics='none', kv_cache_metrics=False, kv_cache_metrics_sample=0.01, custom_histogram_buckets=None, cudagraph_metrics=False, enable_layerwise_nvtx_tracing=False, enable_mfu_metrics=False, enable_mm_processor_stats=False, enable_logging_iteration_details=False, jit_monitor_mode='warn', jit_monitor_verbose=False), seed=0, served_model_name=Qwen-Flash, enable_prefix_caching=True, enable_chunked_prefill=True, pooler_config=None, compilation_config={'mode': <CompilationMode.VLLM_COMPILE: 3>, 'debug_dump_path': None, 'cache_dir': '', 'compile_cache_save_format': 'binary', 'backend': 'inductor', 'custom_ops': ['none'], 'ir_enable_torch_wrap': True, 'splitting_ops': ['vllm::unified_attention_with_output', 'vllm::unified_mla_attention_with_output', 'vllm::mamba_mixer2', 'vllm::short_conv', 'vllm::zaya_cca', 'vllm::zaya_single_forward_attention', 'vllm::zaya_single_forward_attend', 'vllm::zaya_ar_decode_attention', 'vllm::linear_attention', 'vllm::qwen_gdn_attention_core', 'vllm::qwen_gdn_attention_core_fused_norm_packed', 'vllm::qwen_gdn_attention_core_fused_norm_rocm', 'vllm::gdn_attention_core_xpu', 'vllm::olmo_hybrid_gdn_full_forward', 'vllm::nemotron_shortcut_gdp', 'vllm::nemotron_shortcut_sdsa_indexer', 'vllm::sparse_attn_indexer', 'vllm::rocm_aiter_sparse_attn_indexer', 'vllm::deepseek_v4_attention', 'vllm::hpc_rope_norm_forward', 'vllm::step5_csa_attention', 'vllm::unified_kv_cache_update', 'vllm::unified_mla_kv_cache_update'], 'compile_mm_encoder': False, 'cudagraph_mm_encoder': False, 'encoder_cudagraph_token_budgets': [], 'encoder_cudagraph_max_token_budget': 5120, 'encoder_cudagraph_max_vision_items_per_batch': 0, 'encoder_cudagraph_max_frames_per_batch': None, 'cudagraph_decoder_replay': True, 'decoder_replay_cudagraph_capture_sizes': [], 'decoder_replay_trim_threshold': 768, 'compile_sizes': [], 'compile_ranges_endpoints': [8192], 'inductor_compile_config': {'enable_auto_functionalized_v2': False, 'combo_kernels': True, 'benchmark_combo_kernel': True}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.FULL_AND_PIECEWISE: (2, 1)>, 'use_breakable_cudagraph': False, 'cudagraph_num_of_warmups': 1, 'cudagraph_capture_sizes': [1, 2, 4, 8, 16, 24, 32, 40, 48, 56, 64, 72, 80, 88, 96, 104, 112, 120, 128], 'prefill_cudagraph_capture_token_sizes': [1, 2, 4, 8, 16, 24, 32, 40, 48, 56, 64, 72, 80, 88, 96, 104, 112, 120, 128], 'max_prefill_cudagraph_capture_tokens': 128, 'decode_cudagraph_capture_request_sizes': [1, 2, 3, 4, 5, 6, 7, 8], 'max_decode_cudagraph_capture_requests': 8, 'max_decode_cudagraph_capture_tokens': None, 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': False, 'pass_config': {'fuse_norm_quant': False, 'fuse_act_quant': False, 'fuse_attn_quant': False, 'fuse_allreduce_rms': False, 'enable_qk_norm_rope_fusion': False, 'fuse_rope_kvcache_cat_mla': False, 'fuse_act_padding': False, 'fuse_mla_dual_rms_norm': None, 'fuse_rope_kvcache': None, 'fuse_qk_norm_rope_kvcache': False}, 'max_cudagraph_capture_size': 128, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False, 'assume_32_bit_indexing': False}, 'local_cache_dir': None, 'fast_moe_cold_start': False, 'static_all_moe_layers': []}, kernel_config=KernelConfig(ir_op_priority=IrOpPriorityConfig(rms_norm=['native'], fused_add_rms_norm=['native'], gelu_and_mul_sparse=['triton', 'native'], rotary_embedding=['native'], rotary_embedding_query_only=['native']), enable_flashinfer_autotune=True, enable_flashinfer_mm_encoder_autotune=False, enable_rocm_segmented_attn_autotune=False, enable_rocm_aiter_gemm_warmup=False, enable_cutedsl_warmup=True, enable_jit_warmup=True, deepep_v2_do_expand=False, deepep_v2_do_cpu_sync=False, monokernel=False, amd_kernels=AmdKernelsConfig(enabled=True, serving_transient_gib=None, disabled_routes=[], indexer_max_ctx=0, prefill_warmup=True), moe_backend='auto', step5_attention_backend='native', sparse_indexer_topk_backend='auto', flashinfer_sparse_mla_kernel='auto', linear_backend='auto', linear_backend_per_quant=None, rdna_hybrid_w4a16_prefill_dequant='disable', b12x_moe_uncompressed_scales=False)
```


### Full boot log (first 200 lines)

<details><summary>First 200 lines of docker logs</summary>

```
(MainProcess pid=1) INFO 12-26 06:21:46 [frontend_selection.py:266] Frontend selection: frontend=python mode=forced
(APIServer pid=1) INFO 12-26 06:21:46 [startup.py:38] 
(APIServer pid=1) INFO 12-26 06:21:46 [startup.py:38]        █     █     █▄   ▄█
(APIServer pid=1) INFO 12-26 06:21:46 [startup.py:38]  ▄▄ ▄█ █     █     █ ▀▄▀ █  version 0.36.0
(APIServer pid=1) INFO 12-26 06:21:46 [startup.py:38]   █▄█▀ █     █     █     █  model   /model
(APIServer pid=1) INFO 12-26 06:21:46 [startup.py:38]    ▀▀  ▀▀▀▀▀ ▀▀▀▀▀ ▀     ▀
(APIServer pid=1) INFO 12-26 06:21:46 [startup.py:38] 
(APIServer pid=1) INFO 12-26 06:21:46 [startup.py:96] non-default args: {'model_tag': '/model', 'enable_auto_tool_choice': True, 'tool_call_parser': 'qwen3_coder', 'host': '0.0.0.0', 'model': '/model', 'trust_remote_code': True, 'max_model_len': 262144, 'served_model_name': ['Qwen-Flash'], 'hf_overrides': {'aux_hidden_state': 'hc_mean'}, 'reasoning_parser': 'qwen3', 'tensor_parallel_size': 2, 'enable_expert_parallel': True, 'block_size': 1680, 'gpu_memory_utilization': 0.88, 'enable_prefix_caching': True, 'mamba_ssm_cache_dtype': 'bfloat16', 'max_num_batched_tokens': 8192, 'max_num_seqs': 8, 'speculative_config': {'method': 'dflash', 'model': '/drafter', 'num_speculative_tokens': 7}}
(APIServer pid=1) WARNING 12-26 06:21:46 [interface.py:1740] Unknown vLLM environment variable detected: VLLM_USE_V1
(APIServer pid=1) INFO 12-26 06:21:46 [model.py:800] Resolved architecture: Qwen4ExpForConditionalGeneration
(APIServer pid=1) INFO 12-26 06:21:46 [model.py:2479] Using max model len 262144
(APIServer pid=1) INFO 12-26 06:21:49 [model.py:800] Resolved architecture: DFlash2DraftModel
(APIServer pid=1) INFO 12-26 06:21:49 [model.py:2479] Using max model len 262144
(APIServer pid=1) INFO 12-26 06:21:49 [scheduler.py:422] Chunked prefill is enabled with max_num_batched_tokens=8192.
(APIServer pid=1) WARNING 12-26 06:21:49 [config.py:1700] Qwen3.5 model specifies mamba_ssm_dtype='float32' in its config, but --mamba-ssm-cache-dtype='bfloat16' was passed. Using the user-specified value.
(APIServer pid=1) INFO 12-26 06:21:49 [vllm.py:1762] Resolved Engram configuration: EngramConfig(cpu_offload=True, disk_offload=False, embedding_across_dp=False, dp_shared_memory=False, use_thp=False, peer_group_size=0, peer_group_transport='nvlink', peer_group_fetch='sync', peer_group_rdma_inflight=8, peer_group_thp_dir=None, peer_group_store=None)
(APIServer pid=1) INFO 12-26 06:21:50 [kernel.py:707] Final IR op priority after setting platform defaults: IrOpPriorityConfig(rms_norm=['native'], fused_add_rms_norm=['native'], gelu_and_mul_sparse=['triton', 'native'], rotary_embedding=['native'], rotary_embedding_query_only=['native'])
(APIServer pid=1) WARNING 12-26 06:22:00 [encoder_cache_manager.py:534] Raising encoder_cache_size from 8192 to 16384 tokens so one image item fits.
(APIServer pid=1) INFO 12-26 06:22:00 [numa_utils.py:576] Automatic NUMA binding unavailable on this host; starting unbound. Enable debug logging for the skip reason.
(EngineCore pid=109) INFO 12-26 06:22:09 [core.py:162] Initializing a V1 LLM engine (v0.36.0) with config: model='/model', speculative_config=SpeculativeConfig(method='dflash', model='/drafter', num_spec_tokens=7), tokenizer='/model', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=True, dtype=torch.bfloat16, max_seq_len=262144, download_dir=None, load_format=auto, tensor_parallel_size=2, pipeline_parallel_size=1, data_parallel_size=1, decode_context_parallel_size=1, dcp_comm_backend=ag_rs, disable_custom_all_reduce=False, quantization=inc, quantization_config=None, enforce_eager=False, aux_output_config=AuxOutputConfig(enable_return_routed_experts=False, compact_layers=False, max_bytes=None, object_key_prefix=None, object_store='mooncake', object_store_extra_config={}), kv_cache_dtype=auto, device_config=cuda, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser='qwen3', reasoning_parser_plugin='', enable_in_reasoning=False), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None, per_request_spec_decode_metrics='none', kv_cache_metrics=False, kv_cache_metrics_sample=0.01, custom_histogram_buckets=None, cudagraph_metrics=False, enable_layerwise_nvtx_tracing=False, enable_mfu_metrics=False, enable_mm_processor_stats=False, enable_logging_iteration_details=False, jit_monitor_mode='warn', jit_monitor_verbose=False), seed=0, served_model_name=Qwen-Flash, enable_prefix_caching=True, enable_chunked_prefill=True, pooler_config=None, compilation_config={'mode': <CompilationMode.VLLM_COMPILE: 3>, 'debug_dump_path': None, 'cache_dir': '', 'compile_cache_save_format': 'binary', 'backend': 'inductor', 'custom_ops': ['none'], 'ir_enable_torch_wrap': True, 'splitting_ops': ['vllm::unified_attention_with_output', 'vllm::unified_mla_attention_with_output', 'vllm::mamba_mixer2', 'vllm::short_conv', 'vllm::zaya_cca', 'vllm::zaya_single_forward_attention', 'vllm::zaya_single_forward_attend', 'vllm::zaya_ar_decode_attention', 'vllm::linear_attention', 'vllm::qwen_gdn_attention_core', 'vllm::qwen_gdn_attention_core_fused_norm_packed', 'vllm::qwen_gdn_attention_core_fused_norm_rocm', 'vllm::gdn_attention_core_xpu', 'vllm::olmo_hybrid_gdn_full_forward', 'vllm::nemotron_shortcut_gdp', 'vllm::nemotron_shortcut_sdsa_indexer', 'vllm::sparse_attn_indexer', 'vllm::rocm_aiter_sparse_attn_indexer', 'vllm::deepseek_v4_attention', 'vllm::hpc_rope_norm_forward', 'vllm::step5_csa_attention', 'vllm::unified_kv_cache_update', 'vllm::unified_mla_kv_cache_update'], 'compile_mm_encoder': False, 'cudagraph_mm_encoder': False, 'encoder_cudagraph_token_budgets': [], 'encoder_cudagraph_max_token_budget': 5120, 'encoder_cudagraph_max_vision_items_per_batch': 0, 'encoder_cudagraph_max_frames_per_batch': None, 'cudagraph_decoder_replay': True, 'decoder_replay_cudagraph_capture_sizes': [], 'decoder_replay_trim_threshold': 768, 'compile_sizes': [], 'compile_ranges_endpoints': [8192], 'inductor_compile_config': {'enable_auto_functionalized_v2': False, 'combo_kernels': True, 'benchmark_combo_kernel': True}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.FULL_AND_PIECEWISE: (2, 1)>, 'use_breakable_cudagraph': False, 'cudagraph_num_of_warmups': 1, 'cudagraph_capture_sizes': [1, 2, 4, 8, 16, 24, 32, 40, 48, 56, 64, 72, 80, 88, 96, 104, 112, 120, 128], 'prefill_cudagraph_capture_token_sizes': [1, 2, 4, 8, 16, 24, 32, 40, 48, 56, 64, 72, 80, 88, 96, 104, 112, 120, 128], 'max_prefill_cudagraph_capture_tokens': 128, 'decode_cudagraph_capture_request_sizes': [1, 2, 3, 4, 5, 6, 7, 8], 'max_decode_cudagraph_capture_requests': 8, 'max_decode_cudagraph_capture_tokens': None, 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': False, 'pass_config': {'fuse_norm_quant': False, 'fuse_act_quant': False, 'fuse_attn_quant': False, 'fuse_allreduce_rms': False, 'enable_qk_norm_rope_fusion': False, 'fuse_rope_kvcache_cat_mla': False, 'fuse_act_padding': False, 'fuse_mla_dual_rms_norm': None, 'fuse_rope_kvcache': None, 'fuse_qk_norm_rope_kvcache': False}, 'max_cudagraph_capture_size': 128, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False, 'assume_32_bit_indexing': False}, 'local_cache_dir': None, 'fast_moe_cold_start': False, 'static_all_moe_layers': []}, kernel_config=KernelConfig(ir_op_priority=IrOpPriorityConfig(rms_norm=['native'], fused_add_rms_norm=['native'], gelu_and_mul_sparse=['triton', 'native'], rotary_embedding=['native'], rotary_embedding_query_only=['native']), enable_flashinfer_autotune=True, enable_flashinfer_mm_encoder_autotune=False, enable_rocm_segmented_attn_autotune=False, enable_rocm_aiter_gemm_warmup=False, enable_cutedsl_warmup=True, enable_jit_warmup=True, deepep_v2_do_expand=False, deepep_v2_do_cpu_sync=False, monokernel=False, amd_kernels=AmdKernelsConfig(enabled=True, serving_transient_gib=None, disabled_routes=[], indexer_max_ctx=0, prefill_warmup=True), moe_backend='auto', step5_attention_backend='native', sparse_indexer_topk_backend='auto', flashinfer_sparse_mla_kernel='auto', linear_backend='auto', linear_backend_per_quant=None, rdna_hybrid_w4a16_prefill_dequant='disable', b12x_moe_uncompressed_scales=False)
(EngineCore pid=109) INFO 12-26 06:22:09 [multiproc_executor.py:184] DP group leader: node_rank=0, node_rank_within_dp=0, master_addr=127.0.0.1, mq_connect_ip=<LAN_IP> (local), world_size=2, local_world_size=2
[transformers] Qwen3VL video processing does not apply the per-frame pixel cap the reference implementation (qwen-vl-utils) applies, so some videos cost far more tokens than they would there. In v5.22 the capped behavior will become the default and `cap_pixels_per_frame` will be removed. Pass `cap_pixels_per_frame=True` to adopt the reference behavior now, or `False` to keep the current behavior and silence this warning.
(APIServer pid=1) INFO 12-26 06:22:10 [base.py:351] Multi-modal warmup completed in 0.977s
(Worker pid=195) INFO 12-26 06:22:20 [parallel_state.py:2022] world_size=2 rank=0 local_rank=0 distributed_init_method=file:///tmp/vllm_dist_4547418cfed144809da0c1fe15d8160e backend=nccl
(Worker pid=196) INFO 12-26 06:22:20 [parallel_state.py:2022] world_size=2 rank=1 local_rank=1 distributed_init_method=file:///tmp/vllm_dist_4547418cfed144809da0c1fe15d8160e backend=nccl
(Worker pid=195) INFO 12-26 06:22:21 [pynccl.py:148] vLLM is using nccl==2.32.3
(Worker pid=195) WARNING 12-26 06:22:22 [symm_mem.py:71] SymmMemCommunicator: Device capability 8.0 not supported, communicator is not available.
(Worker pid=196) WARNING 12-26 06:22:22 [symm_mem.py:71] SymmMemCommunicator: Device capability 8.0 not supported, communicator is not available.
(Worker pid=195) WARNING 12-26 06:22:22 [flashinfer_all_reduce.py:467] FlashInfer All Reduce is disabled because it is not supported for world_size=2.
(Worker pid=196) WARNING 12-26 06:22:22 [flashinfer_all_reduce.py:467] FlashInfer All Reduce is disabled because it is not supported for world_size=2.
(Worker pid=195) INFO 12-26 06:22:22 [cuda_communicator.py:385] Using ['CUSTOM', 'PYNCCL'] all-reduce backends (in dispatch order) for group 'tp:0' out of potential backends: ['FLASHINFER_PCIE_IPC', 'FLASHINFER', 'NCCL_SYMM_MEM', 'QUICK_REDUCE', 'AITER_CUSTOM', 'CUSTOM', 'SYMM_MEM', 'PYNCCL'].
(Worker pid=195) INFO 12-26 06:22:22 [cuda_communicator.py:385] Using ['PYNCCL'] all-reduce backends (in dispatch order) for group 'ep:0' out of potential backends: ['FLASHINFER_PCIE_IPC', 'FLASHINFER', 'NCCL_SYMM_MEM', 'QUICK_REDUCE', 'AITER_CUSTOM', 'CUSTOM', 'SYMM_MEM', 'PYNCCL'].
(Worker pid=195) INFO 12-26 06:22:22 [parallel_state.py:2510] rank 0 in world size 2 is assigned as DP rank 0, PP rank 0, PCP rank 0, TP rank 0, ETP rank 0, EP rank 0, EPLB rank N/A
(Worker pid=195) INFO 12-26 06:22:23 [cuda.py:240] NVIDIA Confidential Computing not detected via NVML
(Worker pid=196) INFO 12-26 06:22:23 [cuda.py:240] NVIDIA Confidential Computing not detected via NVML
(Worker_TP0_EP0 pid=195) INFO 12-26 06:22:23 [model_runner.py:432] Loading model from scratch...
(Worker_TP0_EP0 pid=195) INFO 12-26 06:22:25 [qwen_gdn_linear_attn.py:550] Using Triton/FLA GDN prefill kernel (requested=auto, head_k_dim=128).
(Worker_TP0_EP0 pid=195) INFO 12-26 06:22:25 [qwen_gdn_linear_attn.py:1137] GDN spec decode kernel: cuda
(Worker_TP0_EP0 pid=195) INFO 12-26 06:22:25 [expert_map_manager.py:250] [EP Rank 0/2] Expert parallelism is enabled. Expert placement strategy: linear. Local/global number of experts: 256/512. Experts local to global index map: 0->0, 1->1, 2->2, 3->3, 4->4, 5->5, 6->6, 7->7, 8->8, 9->9, 10->10, 11->11, 12->12, 13->13, 14->14, 15->15, 16->16, 17->17, 18->18, 19->19, 20->20, 21->21, 22->22, 23->23, 24->24, 25->25, 26->26, 27->27, 28->28, 29->29, 30->30, 31->31, 32->32, 33->33, 34->34, 35->35, 36->36, 37->37, 38->38, 39->39, 40->40, 41->41, 42->42, 43->43, 44->44, 45->45, 46->46, 47->47, 48->48, 49->49, 50->50, 51->51, 52->52, 53->53, 54->54, 55->55, 56->56, 57->57, 58->58, 59->59, 60->60, 61->61, 62->62, 63->63, 64->64, 65->65, 66->66, 67->67, 68->68, 69->69, 70->70, 71->71, 72->72, 73->73, 74->74, 75->75, 76->76, 77->77, 78->78, 79->79, 80->80, 81->81, 82->82, 83->83, 84->84, 85->85, 86->86, 87->87, 88->88, 89->89, 90->90, 91->91, 92->92, 93->93, 94->94, 95->95, 96->96, 97->97, 98->98, 99->99, 100->100, 101->101, 102->102, 103->103, 104->104, 105->105, 106->106, 107->107, 108->108, 109->109, 110->110, 111->111, 112->112, 113->113, 114->114, 115->115, 116->116, 117->117, 118->118, 119->119, 120->120, 121->121, 122->122, 123->123, 124->124, 125->125, 126->126, 127->127, 128->128, 129->129, 130->130, 131->131, 132->132, 133->133, 134->134, 135->135, 136->136, 137->137, 138->138, 139->139, 140->140, 141->141, 142->142, 143->143, 144->144, 145->145, 146->146, 147->147, 148->148, 149->149, 150->150, 151->151, 152->152, 153->153, 154->154, 155->155, 156->156, 157->157, 158->158, 159->159, 160->160, 161->161, 162->162, 163->163, 164->164, 165->165, 166->166, 167->167, 168->168, 169->169, 170->170, 171->171, 172->172, 173->173, 174->174, 175->175, 176->176, 177->177, 178->178, 179->179, 180->180, 181->181, 182->182, 183->183, 184->184, 185->185, 186->186, 187->187, 188->188, 189->189, 190->190, 191->191, 192->192, 193->193, 194->194, 195->195, 196->196, 197->197, 198->198, 199->199, 200->200, 201->201, 202->202, 203->203, 204->204, 205->205, 206->206, 207->207, 208->208, 209->209, 210->210, 211->211, 212->212, 213->213, 214->214, 215->215, 216->216, 217->217, 218->218, 219->219, 220->220, 221->221, 222->222, 223->223, 224->224, 225->225, 226->226, 227->227, 228->228, 229->229, 230->230, 231->231, 232->232, 233->233, 234->234, 235->235, 236->236, 237->237, 238->238, 239->239, 240->240, 241->241, 242->242, 243->243, 244->244, 245->245, 246->246, 247->247, 248->248, 249->249, 250->250, 251->251, 252->252, 253->253, 254->254, 255->255.
(Worker_TP1_EP1 pid=196) INFO 12-26 06:22:33 [ngram_embedding.py:491] Initialized PLE embedding language_model.model.layers.1.ple.ple_embedding.ngram_embedding: quantization_config=INCConfig, quantization_method=Qwen4ExpPLEFp8EmbeddingMethod, weight_dtype=torch.float8_e4m3fn, weight_device=cpu, pinned=True
(Worker_TP0_EP0 pid=195) INFO 12-26 06:22:33 [ngram_embedding.py:491] Initialized PLE embedding language_model.model.layers.1.ple.ple_embedding.ngram_embedding: quantization_config=INCConfig, quantization_method=Qwen4ExpPLEFp8EmbeddingMethod, weight_dtype=torch.float8_e4m3fn, weight_device=cpu, pinned=True
(Worker_TP0_EP0 pid=195) WARNING 12-26 06:22:36 [low_latency_gemm.py:1287] sm80 GEMV enabled: {(8192, 2560): 36, (2560, 3072): 48, (512, 2560): 48, (640, 2560): 48, (2560, 320): 48, (336, 10240): 96, (10240, 320): 97, (320, 10240): 1}
(Worker_TP1_EP1 pid=196) WARNING 12-26 06:22:36 [low_latency_gemm.py:1287] sm80 GEMV enabled: {(8192, 2560): 36, (2560, 3072): 48, (512, 2560): 48, (640, 2560): 48, (2560, 320): 48, (336, 10240): 96, (10240, 320): 97, (320, 10240): 1}
(Worker_TP0_EP0 pid=195) WARNING 12-26 06:22:36 [vllm.py:4297] `torch.compile` is turned on, but the model /model does not support it. Please open an issue on GitHub if you want it to be supported.
(Worker_TP1_EP1 pid=196) WARNING 12-26 06:22:36 [vllm.py:4297] `torch.compile` is turned on, but the model /model does not support it. Please open an issue on GitHub if you want it to be supported.
(Worker_TP0_EP0 pid=195) INFO 12-26 06:22:36 [base_loader.py:150] Initializing model took 13.378070 seconds
(Worker_TP0_EP0 pid=195) INFO 12-26 06:22:37 [weight_utils.py:1136] Filesystem type for checkpoints: EXT4. Checkpoint size: 116.21 GiB. Available RAM: 66.24 GiB.
(Worker_TP0_EP0 pid=195) INFO 12-26 06:22:37 [weight_utils.py:1166] Auto-prefetch is disabled because the filesystem (EXT4) is not a recognized network FS (NFS/Lustre) and the checkpoint size (116.21 GiB) exceeds 90% of available RAM (66.24 GiB).
Loading safetensors checkpoint shards:   0% Completed | 0/25 [00:00<?, ?it/s]
Loading safetensors checkpoint shards:   4% Completed | 1/25 [00:06<02:33,  6.41s/it]
Loading safetensors checkpoint shards:   8% Completed | 2/25 [00:18<03:41,  9.63s/it]
Loading safetensors checkpoint shards:  12% Completed | 3/25 [00:29<03:52, 10.56s/it]
Loading safetensors checkpoint shards:  16% Completed | 4/25 [00:41<03:48, 10.87s/it]
Loading safetensors checkpoint shards:  20% Completed | 5/25 [00:52<03:43, 11.15s/it]
Loading safetensors checkpoint shards:  24% Completed | 6/25 [01:04<03:34, 11.27s/it]
Loading safetensors checkpoint shards:  28% Completed | 7/25 [01:15<03:22, 11.24s/it]
Loading safetensors checkpoint shards:  32% Completed | 8/25 [01:27<03:12, 11.31s/it]
Loading safetensors checkpoint shards:  36% Completed | 9/25 [01:38<03:02, 11.41s/it]
Loading safetensors checkpoint shards:  40% Completed | 10/25 [01:49<02:50, 11.35s/it]
Loading safetensors checkpoint shards:  44% Completed | 11/25 [02:01<02:38, 11.33s/it]
Loading safetensors checkpoint shards:  48% Completed | 12/25 [02:13<02:29, 11.53s/it]
Loading safetensors checkpoint shards:  52% Completed | 13/25 [02:24<02:17, 11.42s/it]
Loading safetensors checkpoint shards:  56% Completed | 14/25 [02:33<01:56, 10.62s/it]
Loading safetensors checkpoint shards:  60% Completed | 15/25 [02:34<01:19,  7.95s/it]
Loading safetensors checkpoint shards:  64% Completed | 16/25 [02:48<01:26,  9.56s/it]
Loading safetensors checkpoint shards:  68% Completed | 17/25 [02:50<00:58,  7.31s/it]
Loading safetensors checkpoint shards:  72% Completed | 18/25 [02:55<00:46,  6.68s/it]
Loading safetensors checkpoint shards:  76% Completed | 19/25 [03:06<00:48,  8.11s/it]
Loading safetensors checkpoint shards:  80% Completed | 20/25 [03:17<00:44,  8.85s/it]
Loading safetensors checkpoint shards:  84% Completed | 21/25 [03:28<00:38,  9.54s/it]
Loading safetensors checkpoint shards:  88% Completed | 22/25 [03:37<00:28,  9.47s/it]
Loading safetensors checkpoint shards:  92% Completed | 23/25 [03:38<00:13,  6.93s/it]
Loading safetensors checkpoint shards:  96% Completed | 24/25 [03:39<00:05,  5.11s/it]
Loading safetensors checkpoint shards: 100% Completed | 25/25 [03:40<00:00,  3.84s/it]
Loading safetensors checkpoint shards: 100% Completed | 25/25 [03:40<00:00,  8.83s/it]

(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:18 [default_loader.py:581] Loading weights took 220.76 seconds
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:19 [base.py:396] Using MoEPrepareAndFinalizeNoDPEPModular
(Worker_TP1_EP1 pid=196) INFO 12-26 06:26:40 [eagle3_utils.py:29] Using Eagle3 auxiliary layers from config: (6, 16, 26, 36, 46)
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:40 [utils.py:486] Backends selected for Qwen4ExpForConditionalGeneration (/model):
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:40 [utils.py:486]   layer     | count | backend                        | modules
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:40 [utils.py:486]   attention |    27 | FLASH_ATTN                     | visual.blocks.[0-26].attn.attn
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:40 [utils.py:486]   attention |    36 | GDN_ATTN                       | language_model.model.layers.[0-46 (36)].linear_attn
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:40 [utils.py:486]   attention |     1 | PLE_SHORT_CONV_ATTN            | language_model.model.layers.[1].ple
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:40 [utils.py:486]   attention |    12 | QWEN4_EXP_QSA_TRITON           | language_model.model.layers.[3-47 (12)].self_attn
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:40 [utils.py:486]   attention |    24 | QWEN4_EXP_QSA_INDEXER          | language_model.model.layers.[3-47 (12)].self_attn.indexer.{raw_key_cache,compressed_key_cache}
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:40 [utils.py:486]   linear    |   245 | unquantized [w=bfloat16]       | visual.merger.{linear_fc1,linear_fc2}, visual.blocks.[0-26].attn.{qkv,proj}, visual.blocks.[0-26].mlp.{linear_fc1,linear_fc2}, language_model.model.embed_tokens, language_model.model.layers.[0-46 (36)].linear_attn.{conv1d,in_proj_ba}, language_model.model.layers.[0-47].mlp.shared_expert_gate, language_model.model.layers.[1].ple.kv_proj, language_model.model.layers.[3-47 (12)].self_attn.qkv_proj, language_model.lm_head
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:40 [utils.py:486]   linear    |   422 | Qwen4ExpLowLatencyLinearMethod | language_model.model.layers.[0-46 (36)].linear_attn.{in_proj_qkvz,out_proj}, language_model.model.layers.[0-47].mlp.gate, language_model.model.layers.[0-47].mlp.shared_expert.{gate_up_proj,down_proj}, language_model.model.layers.[0-47].attn_hyper_connection.{input_mix_weight_down_block_inject,input_mix_weight_up}, language_model.model.layers.[0-47].mlp_hyper_connection.{input_mix_weight_down_block_inject,input_mix_weight_up}, language_model.model.layers.[3-47 (12)].self_attn.o_proj, language_model.model.hyper_connection_mixer.{input_mix_weight_down,input_mix_weight_up}
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:40 [utils.py:486]   linear    |     1 | Qwen4ExpPLEFp8EmbeddingMethod  | language_model.model.layers.[1].ple.ple_embedding.ngram_embedding
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:40 [utils.py:486]   moe       |    48 | MarlinExperts [w=int4, a=none] | language_model.model.layers.[0-47].mlp.experts.routed_experts
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:40 [eagle3_utils.py:29] Using Eagle3 auxiliary layers from config: (6, 16, 26, 36, 46)
(Worker_TP1_EP1 pid=196) INFO 12-26 06:26:41 [kernel.py:707] Final IR op priority after setting platform defaults: IrOpPriorityConfig(rms_norm=['native'], fused_add_rms_norm=['native'], gelu_and_mul_sparse=['triton', 'native'], rotary_embedding=['native'], rotary_embedding_query_only=['native'])
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:41 [vllm.py:1762] Resolved Engram configuration: EngramConfig(cpu_offload=True, disk_offload=False, embedding_across_dp=False, dp_shared_memory=False, use_thp=False, peer_group_size=0, peer_group_transport='nvlink', peer_group_fetch='sync', peer_group_rdma_inflight=8, peer_group_thp_dir=None, peer_group_store=None)
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:41 [kernel.py:707] Final IR op priority after setting platform defaults: IrOpPriorityConfig(rms_norm=['native'], fused_add_rms_norm=['native'], gelu_and_mul_sparse=['triton', 'native'], rotary_embedding=['native'], rotary_embedding_query_only=['native'])
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:41 [flash_attn.py:1292] Using FlashAttention version 2
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:41 [base_loader.py:150] Initializing model took 0.290458 seconds
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:41 [weight_utils.py:1136] Filesystem type for checkpoints: EXT4. Checkpoint size: 1.12 GiB. Available RAM: 70.01 GiB.
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:41 [weight_utils.py:1159] Auto-prefetch is disabled because the filesystem (EXT4) is not a recognized network FS (NFS/Lustre). If you want to force prefetching, start vLLM with --safetensors-load-strategy=prefetch.
Loading safetensors checkpoint shards:   0% Completed | 0/1 [00:00<?, ?it/s]
Loading safetensors checkpoint shards: 100% Completed | 1/1 [00:00<00:00, 24.23it/s]

(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:43 [default_loader.py:581] Loading weights took 2.05 seconds
(Worker_TP0_EP0 pid=195) WARNING 12-26 06:26:43 [speculator.py:325] Draft model DFlash2Qwen3ForCausalLM does not support external multimodal embeddings. Embeddings from the target model will not be passed to the drafter; using text-only draft inputs instead.
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:43 [utils.py:486] Backends selected for DFlash2Qwen3ForCausalLM (/drafter):
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:43 [utils.py:486]   layer     | count | backend                  | modules
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:43 [utils.py:486]   attention |     5 | FLASH_ATTN               | model.layers.[0-4].self_attn.attn
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:43 [utils.py:486]   linear    |    34 | unquantized [w=bfloat16] | model.layers.[0-4].self_attn.{qkv_proj,o_proj}, model.layers.[0-4].mlp.{gate_up_proj,down_proj}, model.layers.[0-4].attention_conv.kernel_projection, model.layers.[0-4].mlp_conv.kernel_projection, model.{fc,embed_tokens}, model.candidate_selector.hidden_projection, lm_head
(Worker_TP1_EP1 pid=196) INFO 12-26 06:26:43 [model_runner.py:472] Model loading took 35.99 GiB memory and 260.157961 seconds
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:43 [model_runner.py:472] Model loading took 35.99 GiB memory and 260.163099 seconds
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:43 [topk_topp_sampler.py:132] Using FlashInfer for top-p & top-k sampling.
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:43 [torch_utils.py:302] Reducing Torch threads from 14 to 1 for serving. Set OMP_NUM_THREADS in the external environment to override.
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:43 [interface.py:1231] Setting attention block size to 6720 tokens to ensure that attention page size is >= mamba page size.
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:43 [interface.py:1258] Padding mamba page size by 1448.39% to ensure that mamba page size and attention page size are exactly equal.
(Worker_TP1_EP1 pid=196) INFO 12-26 06:26:43 [interface.py:1231] Setting attention block size to 6720 tokens to ensure that attention page size is >= mamba page size.
(Worker_TP1_EP1 pid=196) INFO 12-26 06:26:43 [interface.py:1258] Padding mamba page size by 1448.39% to ensure that mamba page size and attention page size are exactly equal.
(EngineCore pid=109) INFO 12-26 06:26:44 [torch_utils.py:302] Reducing Torch threads from 14 to 1 for serving. Set OMP_NUM_THREADS in the external environment to override.
(EngineCore pid=109) INFO 12-26 06:26:44 [utils.py:496] Using BLNHC KV cache layout.
(Worker_TP1_EP1 pid=196) WARNING 12-26 06:26:46 [encoder_cache_manager.py:534] Raising encoder_cache_size from 8192 to 16384 tokens so one image item fits.
(Worker_TP0_EP0 pid=195) WARNING 12-26 06:26:46 [encoder_cache_manager.py:534] Raising encoder_cache_size from 8192 to 16384 tokens so one image item fits.
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:47 [encoder_runner.py:133] Encoder cache will be initialized with a budget of 16384 tokens, and profiled with 1 image items.
(Worker_TP0_EP0 pid=195) INFO 12-26 06:26:47 [encoder_runner.py:176] Encoder cache can hold 16384 tokens of image embeddings across requests (0.08 GiB, taken from the KV cache).
[rank1]:W1226 06:26:55.703000 196 torch/_inductor/triton_bundler.py:426] Directory /tmp/torchinductor_root/triton/1/tmp.f956d50f-24da-4970-880f-d78f7e0ac4ad is not empty - skipping!
[rank0]:W1226 06:26:55.703000 195 torch/_inductor/triton_bundler.py:426] Directory /tmp/torchinductor_root/triton/0/tmp.708b8a96-e142-4e4f-8625-b097b14d45ac is not empty - skipping!
[rank1]:W1226 06:26:55.706000 196 torch/_inductor/triton_bundler.py:426] Directory /tmp/torchinductor_root/triton/1/tmp.5fc00329-1e5b-404d-9d59-0f3063974409 is not empty - skipping!
[rank0]:W1226 06:26:55.707000 195 torch/_inductor/triton_bundler.py:426] Directory /tmp/torchinductor_root/triton/0/tmp.1b1a15bf-4a9e-4236-b8d7-defdffed0d60 is not empty - skipping!
[rank1]:W1226 06:26:55.710000 196 torch/_inductor/triton_bundler.py:247] Failed to reload cubin file statically launchable autotuner triton_red_fused_fused_add_rms_norm_2
[rank1]:W1226 06:26:55.710000 196 torch/_inductor/triton_bundler.py:247] Traceback (most recent call last):
[rank1]:W1226 06:26:55.710000 196 torch/_inductor/triton_bundler.py:247]   File "/usr/local/lib/python3.14/dist-packages/torch/_inductor/triton_bundler.py", line 245, in load_autotuners
[rank1]:W1226 06:26:55.710000 196 torch/_inductor/triton_bundler.py:247]     compile_result.reload_cubin_path()
[rank1]:W1226 06:26:55.710000 196 torch/_inductor/triton_bundler.py:247]     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^
[rank1]:W1226 06:26:55.710000 196 torch/_inductor/triton_bundler.py:247]   File "/usr/local/lib/python3.14/dist-packages/torch/_inductor/runtime/triton_heuristics.py", line 3037, in reload_cubin_path
[rank1]:W1226 06:26:55.710000 196 torch/_inductor/triton_bundler.py:247]     raise RuntimeError(
[rank1]:W1226 06:26:55.710000 196 torch/_inductor/triton_bundler.py:247]         "Cubin file saved by TritonBundler not found at %s", cubin_location
[rank1]:W1226 06:26:55.710000 196 torch/_inductor/triton_bundler.py:247]     )
[rank1]:W1226 06:26:55.710000 196 torch/_inductor/triton_bundler.py:247] RuntimeError: ('Cubin file saved by TritonBundler not found at %s', '/tmp/torchinductor_root/triton/1/BQYUCDDHEAZVHY66FFOU27O2N5EOTDUGNBA4P46ZAHGACKYPLCDQ/triton_red_fused_fused_add_rms_norm_2.cubin')
[rank0]:W1226 06:26:55.709000 195 torch/_inductor/triton_bundler.py:247] Failed to reload cubin file statically launchable autotuner triton_red_fused_rms_norm_0
[rank0]:W1226 06:26:55.709000 195 torch/_inductor/triton_bundler.py:247] Traceback (most recent call last):
[rank0]:W1226 06:26:55.709000 195 torch/_inductor/triton_bundler.py:247]   File "/usr/local/lib/python3.14/dist-packages/torch/_inductor/triton_bundler.py", line 245, in load_autotuners
[rank0]:W1226 06:26:55.709000 195 torch/_inductor/triton_bundler.py:247]     compile_result.reload_cubin_path()
[rank0]:W1226 06:26:55.709000 195 torch/_inductor/triton_bundler.py:247]     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^
[rank0]:W1226 06:26:55.709000 195 torch/_inductor/triton_bundler.py:247]   File "/usr/local/lib/python3.14/dist-packages/torch/_inductor/runtime/triton_heuristics.py", line 3037, in reload_cubin_path
[rank0]:W1226 06:26:55.709000 195 torch/_inductor/triton_bundler.py:247]     raise RuntimeError(
[rank0]:W1226 06:26:55.709000 195 torch/_inductor/triton_bundler.py:247]         "Cubin file saved by TritonBundler not found at %s", cubin_location
[rank0]:W1226 06:26:55.709000 195 torch/_inductor/triton_bundler.py:247]     )
[rank0]:W1226 06:26:55.709000 195 torch/_inductor/triton_bundler.py:247] RuntimeError: ('Cubin file saved by TritonBundler not found at %s', '/tmp/torchinductor_root/triton/0/AISXYAMWWQYHDH3E5PSBAX345ZW3HUFTSDJY7JBD4QYVAFR37SJA/triton_red_fused_rms_norm_0.cubin')
[rank0]:W1226 06:26:55.713000 195 torch/_inductor/triton_bundler.py:247] Failed to reload cubin file statically launchable autotuner triton_per_fused_rms_norm_rotary_embedding_split_with_sizes_view_1
[rank0]:W1226 06:26:55.713000 195 torch/_inductor/triton_bundler.py:247] Traceback (most recent call last):
[rank0]:W1226 06:26:55.713000 195 torch/_inductor/triton_bundler.py:247]   File "/usr/local/lib/python3.14/dist-packages/torch/_inductor/triton_bundler.py", line 245, in load_autotuners
[rank0]:W1226 06:26:55.713000 195 torch/_inductor/triton_bundler.py:247]     compile_result.reload_cubin_path()
[rank0]:W1226 06:26:55.713000 195 torch/_inductor/triton_bundler.py:247]     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^
[rank0]:W1226 06:26:55.713000 195 torch/_inductor/triton_bundler.py:247]   File "/usr/local/lib/python3.14/dist-packages/torch/_inductor/runtime/triton_heuristics.py", line 3037, in reload_cubin_path
[rank0]:W1226 06:26:55.713000 195 torch/_inductor/triton_bundler.py:247]     raise RuntimeError(
[rank0]:W1226 06:26:55.713000 195 torch/_inductor/triton_bundler.py:247]         "Cubin file saved by TritonBundler not found at %s", cubin_location
[rank0]:W1226 06:26:55.713000 195 torch/_inductor/triton_bundler.py:247]     )
[rank0]:W1226 06:26:55.713000 195 torch/_inductor/triton_bundler.py:247] RuntimeError: ('Cubin file saved by TritonBundler not found at %s', '/tmp/torchinductor_root/triton/0/RKE3UAEJKEFCR2FOMXAFFFK37K4SF6E5WOVPNFIDCC42HVLVLCMQ/triton_per_fused_rms_norm_rotary_embedding_split_with_sizes_view_1.cubin')
[rank0]:W1226 06:26:55.714000 195 torch/_inductor/triton_bundler.py:247] Failed to reload cubin file statically launchable autotuner triton_per_fused_rms_norm_rotary_embedding_split_with_sizes_view_2
[rank0]:W1226 06:26:55.714000 195 torch/_inductor/triton_bundler.py:247] Traceback (most recent call last):
[rank0]:W1226 06:26:55.714000 195 torch/_inductor/triton_bundler.py:247]   File "/usr/local/lib/python3.14/dist-packages/torch/_inductor/triton_bundler.py", line 245, in load_autotuners
[rank0]:W1226 06:26:55.714000 195 torch/_inductor/triton_bundler.py:247]     compile_result.reload_cubin_path()
[rank0]:W1226 06:26:55.714000 195 torch/_inductor/triton_bundler.py:247]     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^
[rank0]:W1226 06:26:55.714000 195 torch/_inductor/triton_bundler.py:247]   File "/usr/local/lib/python3.14/dist-packages/torch/_inductor/runtime/triton_heuristics.py", line 3037, in reload_cubin_path
[rank0]:W1226 06:26:55.714000 195 torch/_inductor/triton_bundler.py:247]     raise RuntimeError(
[rank0]:W1226 06:26:55.714000 195 torch/_inductor/triton_bundler.py:247]         "Cubin file saved by TritonBundler not found at %s", cubin_location
[rank0]:W1226 06:26:55.714000 195 torch/_inductor/triton_bundler.py:247]     )
[rank0]:W1226 06:26:55.714000 195 torch/_inductor/triton_bundler.py:247] RuntimeError: ('Cubin file saved by TritonBundler not found at %s', '/tmp/torchinductor_root/triton/0/AT5NSS5S2SZTZBT36TZJZJ64CJA4IRYES4UEXDI2SRQYHZ7D32BA/triton_per_fused_rms_norm_rotary_embedding_split_with_sizes_view_2.cubin')
[rank0]:W1226 06:26:55.716000 195 torch/_inductor/triton_bundler.py:247] Failed to reload cubin file statically launchable autotuner triton_red_fused_fused_add_rms_norm_2
[rank0]:W1226 06:26:55.716000 195 torch/_inductor/triton_bundler.py:247] Traceback (most recent call last):
[rank0]:W1226 06:26:55.716000 195 torch/_inductor/triton_bundler.py:247]   File "/usr/local/lib/python3.14/dist-packages/torch/_inductor/triton_bundler.py", line 245, in load_autotuners
[rank0]:W1226 06:26:55.716000 195 torch/_inductor/triton_bundler.py:247]     compile_result.reload_cubin_path()
[rank0]:W1226 06:26:55.716000 195 torch/_inductor/triton_bundler.py:247]     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^
[rank0]:W1226 06:26:55.716000 195 torch/_inductor/triton_bundler.py:247]   File "/usr/local/lib/python3.14/dist-packages/torch/_inductor/runtime/triton_heuristics.py", line 3037, in reload_cubin_path
[rank0]:W1226 06:26:55.716000 195 torch/_inductor/triton_bundler.py:247]     raise RuntimeError(
[rank0]:W1226 06:26:55.716000 195 torch/_inductor/triton_bundler.py:247]         "Cubin file saved by TritonBundler not found at %s", cubin_location
[rank0]:W1226 06:26:55.716000 195 torch/_inductor/triton_bundler.py:247]     )
[rank0]:W1226 06:26:55.716000 195 torch/_inductor/triton_bundler.py:247] RuntimeError: ('Cubin file saved by TritonBundler not found at %s', '/tmp/torchinductor_root/triton/0/BQYUCDDHEAZVHY66FFOU27O2N5EOTDUGNBA4P46ZAHGACKYPLCDQ/triton_red_fused_fused_add_rms_norm_2.cubin')
[rank1]:W1226 06:26:55.715000 196 torch/_inductor/triton_bundler.py:247] Failed to reload cubin file statically launchable autotuner triton_red_fused_rms_norm_0
[rank1]:W1226 06:26:55.715000 196 torch/_inductor/triton_bundler.py:247] Traceback (most recent call last):
[rank1]:W1226 06:26:55.715000 196 torch/_inductor/triton_bundler.py:247]   File "/usr/local/lib/python3.14/dist-packages/torch/_inductor/triton_bundler.py", line 245, in load_autotuners
[rank1]:W1226 06:26:55.715000 196 torch/_inductor/triton_bundler.py:247]     compile_result.reload_cubin_path()
[rank1]:W1226 06:26:55.715000 196 torch/_inductor/triton_bundler.py:247]     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^
[rank1]:W1226 06:26:55.715000 196 torch/_inductor/triton_bundler.py:247]   File "/usr/local/lib/python3.14/dist-packages/torch/_inductor/runtime/triton_heuristics.py", line 3037, in reload_cubin_path
[rank1]:W1226 06:26:55.715000 196 torch/_inductor/triton_bundler.py:247]     raise RuntimeError(
[rank1]:W1226 06:26:55.715000 196 torch/_inductor/triton_bundler.py:247]         "Cubin file saved by TritonBundler not found at %s", cubin_location
[rank1]:W1226 06:26:55.715000 196 torch/_inductor/triton_bundler.py:247]     )
[rank1]:W1226 06:26:55.715000 196 torch/_inductor/triton_bundler.py:247] RuntimeError: ('Cubin file saved by TritonBundler not found at %s', '/tmp/torchinductor_root/triton/1/AISXYAMWWQYHDH3E5PSBAX345ZW3HUFTSDJY7JBD4QYVAFR37SJA/triton_red_fused_rms_norm_0.cubin')
[rank1]:W1226 06:26:55.722000 196 torch/_inductor/triton_bundler.py:247] Failed to reload cubin file statically launchable autotuner triton_per_fused_rms_norm_rotary_embedding_split_with_sizes_view_1
[rank1]:W1226 06:26:55.722000 196 torch/_inductor/triton_bundler.py:247] Traceback (most recent call last):
[rank1]:W1226 06:26:55.722000 196 torch/_inductor/triton_bundler.py:247]   File "/usr/local/lib/python3.14/dist-packages/torch/_inductor/triton_bundler.py", line 245, in load_autotuners
[rank1]:W1226 06:26:55.722000 196 torch/_inductor/triton_bundler.py:247]     compile_result.reload_cubin_path()
[rank1]:W1226 06:26:55.722000 196 torch/_inductor/triton_bundler.py:247]     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^
[rank1]:W1226 06:26:55.722000 196 torch/_inductor/triton_bundler.py:247]   File "/usr/local/lib/python3.14/dist-packages/torch/_inductor/runtime/triton_heuristics.py", line 3037, in reload_cubin_path
[rank1]:W1226 06:26:55.722000 196 torch/_inductor/triton_bundler.py:247]     raise RuntimeError(
[rank1]:W1226 06:26:55.722000 196 torch/_inductor/triton_bundler.py:247]         "Cubin file saved by TritonBundler not found at %s", cubin_location
[rank1]:W1226 06:26:55.722000 196 torch/_inductor/triton_bundler.py:247]     )
[rank1]:W1226 06:26:55.722000 196 torch/_inductor/triton_bundler.py:247] RuntimeError: ('Cubin file saved by TritonBundler not found at %s', '/tmp/torchinductor_root/triton/1/RKE3UAEJKEFCR2FOMXAFFFK37K4SF6E5WOVPNFIDCC42HVLVLCMQ/triton_per_fused_rms_norm_rotary_embedding_split_with_sizes_view_1.cubin')
[rank1]:W1226 06:26:55.723000 196 torch/_inductor/triton_bundler.py:247] Failed to reload cubin file statically launchable autotuner triton_per_fused_rms_norm_rotary_embedding_split_with_sizes_view_2
[rank1]:W1226 06:26:55.723000 196 torch/_inductor/triton_bundler.py:247] Traceback (most recent call last):
[rank1]:W1226 06:26:55.723000 196 torch/_inductor/triton_bundler.py:247]   File "/usr/local/lib/python3.14/dist-packages/torch/_inductor/triton_bundler.py", line 245, in load_autotuners
[rank1]:W1226 06:26:55.723000 196 torch/_inductor/triton_bundler.py:247]     compile_result.reload_cubin_path()
[rank1]:W1226 06:26:55.723000 196 torch/_inductor/triton_bundler.py:247]     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^
```

</details>

## Engine configuration (resolved)

### Shipped-recipe comparison

- ⚠️ **Unrecognised — not a shipped recipe.** container carries no docker-compose project labels (started by `docker run`, or by hand)
- There is nothing to diff against, so the flags are reported raw. Every value here is the reporter's own configuration, not a club-3090 default.
- **Launch flags extracted from `.Config.Cmd`** (19):

```
--<positional> /model
--block-size 1680
--enable-auto-tool-choice
--enable-expert-parallel
--enable-prefix-caching
--gpu-memory-utilization 0.88
--hf-overrides {"aux_hidden_state": "hc_mean"}
--host 0.0.0.0
--mamba-ssm-cache-dtype bfloat16
--max-model-len 262144
--max-num-batched-tokens 8192
--max-num-seqs 8
--port 8000
--reasoning-parser qwen3
--served-model-name Qwen-Flash
--speculative-config {"method":"dflash","model":"/drafter","num_speculative_tokens":7}
--tensor-parallel-size 2
--tool-call-parser qwen3_coder
--trust-remote-code
```

### Container config (`docker inspect`)

- **Container:** `flashnext-dflash` (state: running, engine kind: `vllm`)
- **Image:** `vllm/vllm-openai:v0.36.0`
- **Entrypoint:** `vllm serve`
- **Cmd:**

```
/model
--served-model-name Qwen-Flash
--host 0.0.0.0
--port 8000
--tensor-parallel-size 2
--enable-expert-parallel
--max-model-len 262144
--max-num-seqs 8
--max-num-batched-tokens 8192
--gpu-memory-utilization 0.88
--enable-prefix-caching
--mamba-ssm-cache-dtype bfloat16
--hf-overrides {"aux_hidden_state": "hc_mean"}
--trust-remote-code
--reasoning-parser qwen3
--enable-auto-tool-choice
--tool-call-parser qwen3_coder
--block-size 1680
--speculative-config {"method":"dflash","model":"/drafter","num_speculative_tokens":7}
```
- **Env (allowlist — 15 shown, 0 set-but-empty, 21 withheld):** an env var must MATCH the allowlist to print; this holds under `--no-redact` too.

```
CUDA_DEVICE_ORDER=PCI_BUS_ID
CUDA_VISIBLE_DEVICES=0,1
NCCL_IB_DISABLE=1
NVIDIA_VISIBLE_DEVICES=all
TORCH_CUDA_ARCH_LIST=7.5 8.0 8.6 8.9 9.0 10.0 12.0
VLLM_BUILD_COMMIT=770a0d5eab903ce8c34f7fd24334cb190dabae94
VLLM_BUILD_PIPELINE=019d130e-464e-4ff7-b84b-492992c0c06b
VLLM_BUILD_URL=https://buildkite.com/vllm/release-v2/builds/13912
VLLM_CUDA_COMPATIBILITY_PATH=/usr/local/cuda/compat
VLLM_ENABLE_CUDA_COMPATIBILITY=0
VLLM_EXECUTE_MODEL_TIMEOUT_SECONDS=3600
VLLM_IMAGE_TAG=vllm/vllm-openai:v770a0d5eab903ce8c34f7fd24334cb190dabae94
VLLM_USAGE_SOURCE=production-docker-image
VLLM_USE_BREAKABLE_CUDAGRAPH=0
VLLM_USE_V1=1
```

### Engine-resolved values (engine's own startup dump)

```
(APIServer pid=1) INFO 12-26 06:21:46 [startup.py:96] non-default args: {'model_tag': '/model', 'enable_auto_tool_choice': True, 'tool_call_parser': 'qwen3_coder', 'host': '0.0.0.0', 'model': '/model', 'trust_remote_code': True, 'max_model_len': 262144, 'served_model_name': ['Qwen-Flash'], 'hf_overr…
(EngineCore pid=109) INFO 12-26 06:22:09 [core.py:162] Initializing a V1 LLM engine (v0.36.0) with config: model='/model', speculative_config=SpeculativeConfig(method='dflash', model='/drafter', num_spec_tokens=7), tokenizer='/model', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, to…
(EngineCore pid=109) INFO 12-26 06:26:44 [utils.py:496] Using BLNHC KV cache layout.
(EngineCore pid=109) INFO 12-26 06:28:28 [kv_cache_utils.py:1200] GPU KV cache size: 827,463 tokens, Maximum concurrency for 262,144 tokens per request: 3.16x
```

_Elided. Re-run with `--engine-args` for the engine's full startup dump._

## Recent failed boot attempts

_No recently-exited vLLM or llama.cpp containers found._

## bench.sh output

<details><summary>bench output (3 warmups + 5 measured per prompt)</summary>

```
[autodetect] using running container=flashnext-dflash url=http://localhost:8000  (override with CONTAINER=/URL=, or PREFLIGHT_NO_AUTODETECT=1 to disable)
[autodetect] served model='Qwen-Flash' (from http://localhost:8000/v1/model[s]; set MODEL= to override)

========== CONFIG FINGERPRINT ==========
  endpoint       : http://localhost:8000  (mode=chat)
  model          : Qwen-Flash
  serving pid    : 66363 (largest process in container flashnext-dflash)
  log source     : docker
  GPUs measured  : all (2 card(s); the serving process uses every card)
  served ctx     : 262144
  served ctx src : models
capture: KV cache type unavailable (not in argv, /props or the boot log)
  moe-cache cfg  : moe_cache_cap=<unset> RESERVE_MB=<unset> ADMIT_AFTER=<unset> THROTTLE=<unset> MAX_BATCH=<unset> STATS=<unset>
  CPU offload    : not detected (moe-cache captures skipped)

========== SYSTEM RAM ==========
  mem_total_gib=125.7 mem_available_gib=64.1 server_rss_gib=26.7 swap_total_gib=8.0 swap_used_gib=3.8 server_swap_mib=993
  swap check     : 1017324 kB of the SERVING PROCESS is in swap; the end of the run judges it by what is swapped back in
[bench] sampler: temperature=0.6  top_p=0.95  top_k=20  min_p=0.0
[bench] narrative run 1/5: 971 tok in 5.2s (198.86 decode TPS, ttft 303ms)
[bench] narrative run 2/5: 1000 tok in 5.3s (197.28 decode TPS, ttft 247ms)
[bench] narrative run 3/5: 1000 tok in 5.3s (196.79 decode TPS, ttft 249ms)
[bench] narrative run 4/5: 933 tok in 4.8s (203.44 decode TPS, ttft 258ms)
[bench] narrative run 5/5: 1000 tok in 5.2s (200.78 decode TPS, ttft 241ms)
[bench] code run 1/5: 674 tok in 2.0s (385.83 decode TPS, ttft 264ms)
[bench] code run 2/5: 800 tok in 2.3s (396.10 decode TPS, ttft 239ms)
[bench] code run 3/5: 800 tok in 2.4s (375.03 decode TPS, ttft 237ms)
[bench] code run 4/5: 606 tok in 1.8s (387.64 decode TPS, ttft 238ms)
[bench] code run 5/5: 800 tok in 2.2s (407.97 decode TPS, ttft 242ms)
[bench] capture: tokenizer ratio 1.35 tok/word (haystacks sized by measured tokens, not words)
[bench] prefill-10k run 1/3: 9997 prompt tok, 11008.8 prefill tok/s, ttft 908ms
[bench] prefill-10k run 2/3: 9997 prompt tok, 10905.7 prefill tok/s, ttft 917ms
[bench] prefill-10k run 3/3: 9997 prompt tok, 11012.6 prefill tok/s, ttft 908ms
[bench] prefill-90k run 1/1: 89998 prompt tok, 11171.3 prefill tok/s, ttft 8056ms

========== NARRATIVE (prompt=65 chars, max_tokens=1000) ==========
=== warmups (3) ===
  warm-1     wall=  5.31s  ttft=   308ms  toks=1000  wall_TPS=188.19  decode_TPS=199.77
  warm-2     wall=  5.20s  ttft=   257ms  toks=1000  wall_TPS=192.41  decode_TPS=202.42
  warm-3     wall=  5.26s  ttft=   253ms  toks=1000  wall_TPS=190.18  decode_TPS=199.77

=== measured (5) ===
  run-1      wall=  5.19s  ttft=   303ms  toks= 971  wall_TPS=187.24  decode_TPS=198.86
  run-2      wall=  5.32s  ttft=   247ms  toks=1000  wall_TPS=188.12  decode_TPS=197.28
  run-3      wall=  5.33s  ttft=   249ms  toks=1000  wall_TPS=187.60  decode_TPS=196.79
  run-4      wall=  4.84s  ttft=   258ms  toks= 933  wall_TPS=192.60  decode_TPS=203.44
  run-5      wall=  5.22s  ttft=   241ms  toks=1000  wall_TPS=191.53  decode_TPS=200.78

=== summary [narrative] (n=5) ===
  wall_TPS       mean= 189.42   std=  2.47   CV= 1.3%   min=187.24   max=192.60
  decode_TPS     mean= 199.43   std=  2.73   CV= 1.4%   min=196.79   max=203.44
  TTFT          mean=   259ms  std=   25ms  min=241ms  max=303ms
  n-usable      5/5  (runs with >= 250 tokens, 25% of max_tokens=1000)
  PP tok/s       n/a (engine-log scrape suppressed: prompt is 25 tok (< 1000) - the engine averages prompt throughput over a ~10 s window, and a prompt this short cannot fill one)
                 the trustworthy prefill number is the client-side `prefill tok/s` summary (prompt_tokens/TTFT, cache-busted)

========== CODE (prompt=78 chars, max_tokens=800) ==========
=== warmups (3) ===
  warm-1     wall=  1.98s  ttft=   255ms  toks= 624  wall_TPS=314.84  decode_TPS=361.38
  warm-2     wall=  0.98s  ttft=   252ms  toks= 271  wall_TPS=277.05  decode_TPS=373.44
  warm-3     wall=  2.21s  ttft=   247ms  toks= 800  wall_TPS=362.14  decode_TPS=407.81

=== measured (5) ===
  run-1      wall=  2.01s  ttft=   264ms  toks= 674  wall_TPS=335.14  decode_TPS=385.83
  run-2      wall=  2.26s  ttft=   239ms  toks= 800  wall_TPS=354.22  decode_TPS=396.10
  run-3      wall=  2.37s  ttft=   237ms  toks= 800  wall_TPS=337.52  decode_TPS=375.03
  run-4      wall=  1.80s  ttft=   238ms  toks= 606  wall_TPS=336.48  decode_TPS=387.64
  run-5      wall=  2.20s  ttft=   242ms  toks= 800  wall_TPS=363.08  decode_TPS=407.97

=== summary [code] (n=5) ===
  wall_TPS       mean= 345.29   std= 12.62   CV= 3.7%   min=335.14   max=363.08
  decode_TPS     mean= 390.51   std= 12.31   CV= 3.2%   min=375.03   max=407.97
  TTFT          mean=   244ms  std=   11ms  min=237ms  max=264ms
  n-usable      5/5  (runs with >= 200 tokens, 25% of max_tokens=800)
  PP tok/s       n/a (engine-log scrape suppressed: prompt is 25 tok (< 1000) - the engine averages prompt throughput over a ~10 s window, and a prompt this short cannot fill one)
                 the trustworthy prefill number is the client-side `prefill tok/s` summary (prompt_tokens/TTFT, cache-busted)

========== PREFILL-10K (target=10000 prompt tokens, max_tokens=16 warm-up / 128 measured, cache-busted: fresh haystack per run) ==========
=== warmups (1) ===
  warm-1     wall=  0.92s  ttft=   901ms  prompt_toks=  9565  PP_tok/s=10617.90
  [calibrated: 9565 tok at request=10000 → measured runs request 10454]

=== measured (3) ===
  run-1      wall=  1.23s  ttft=   908ms  prompt_toks=  9997  PP_tok/s=11008.76
  run-2      wall=  1.73s  ttft=   917ms  prompt_toks=  9997  PP_tok/s=10905.69
  run-3      wall=  1.18s  ttft=   908ms  prompt_toks=  9997  PP_tok/s=11012.63

=== summary [prefill-10k] (n=3) ===
  prefill tok/s  mean=10975.69   std= 60.65   CV= 0.6%   min=10905.69   max=11012.63
  decode tok/s @ 10k depth mean= 341.56   std=165.08   CV=48.3%   min=157.15   max=475.56
  TTFT          mean=   911ms  std=    5ms  min=908ms  max=917ms
  PP tok/s (engine log, windowed) n/a (suppressed: scraped mean 25.40 tok/s (< 50) - window dilution, not prefill compute)
                 the `prefill tok/s` line above is the client-side measurement for this depth

========== PREFILL-90K (target=90000 prompt tokens, max_tokens=16 warm-up / 128 measured, cache-busted: fresh haystack per run) ==========
=== warmups (1) ===
  warm-1     wall=  7.79s  ttft=  7766ms  prompt_toks= 85894  PP_tok/s=11060.88
  [calibrated: 85894 tok at request=90000 → measured runs request 94302]

=== measured (1) ===
  run-1      wall=  8.92s  ttft=  8056ms  prompt_toks= 89998  PP_tok/s=11171.29

=== summary [prefill-90k] (n=1) ===
  prefill tok/s  mean=11171.29   std=  0.00   CV= 0.0%   min=11171.29   max=11171.29
  decode tok/s @ 90k depth mean= 147.60   std=  0.00   CV= 0.0%   min=147.60   max=147.60
  TTFT          mean=  8056ms  std=    0ms  min=8056ms  max=8056ms
  PP tok/s (engine log, windowed — indicative only) mean=8588.50   std=  0.00   CV= 0.0%   min=8588.50   max=8588.50

========== CAPTURE: PCIe ==========
  decode all rx_mean=1673 rx_peak=2105 tx_mean=221 tx_peak=305 sm_mean=93.5 memctl_mean=42.7 samples=72
  decode GPU0 rx_mean=1786 rx_peak=2105 tx_mean=233 tx_peak=305 sm_mean=92.0 memctl_mean=42.6 samples=36
  decode GPU1 rx_mean=1559 rx_peak=1870 tx_mean=209 tx_peak=256 sm_mean=94.9 memctl_mean=42.8 samples=36
  prefill all rx_mean=450 rx_peak=2543 tx_mean=68 tx_peak=313 sm_mean=92.7 memctl_mean=30.8 samples=28
  prefill GPU0 rx_mean=489 rx_peak=2543 tx_mean=56 tx_peak=302 sm_mean=92.9 memctl_mean=30.9 samples=14
  prefill GPU1 rx_mean=411 rx_peak=2009 tx_mean=80 tx_peak=313 sm_mean=92.6 memctl_mean=30.6 samples=14
  note: decode and prefill PCIe traffic differ by ~100x on an offloaded MoE —
        a whole-run mean describes neither. 1 Hz under-reads bursts, so the
        PEAK is reported next to the mean, not instead of it.
  link (sampled under load, best observed):
    GPU0 gen=2/2 width=16/16
    GPU1 gen=2/2 width=16/16
    denominator: ~6800 MB/s practical for a negotiated gen2 x16 link
                 (per-lane raw x width x 0.85; NOT a theoretical peak)
    decode rx peak = 2105 MB/s = 31.0% of that denominator

========== CAPTURE: VRAM ==========
  idle=143114 MiB  peak=143114 MiB  post=143114 MiB
  leak delta (post - idle) = 0 MiB
  GPU0 71557 MiB (post-run)
  GPU1 71557 MiB (post-run)
  component split (MiB):
  CUDA0: total=71557/81920MiB(87%)
  CUDA1: total=71557/81920MiB(87%)
  host CPU busy across the run: 15.9%

========== CAPTURE: DRAFT ACCEPTANCE ==========
  fired=12 last=0.143 mean=0.334 min=0.143 max=0.655 accepted=15274 drafted=44982 accept_len_mean=3.338 accept_len_last=2.000 accept_len_min=2.000 accept_len_max=5.580

========== CAPTURE: ENGINE-SIDE TIMINGS ==========
  no print_timing lines in the log (engine may not emit them at this verbosity)

========== CAPTURE: EXPERT CACHE (moe-cache) ==========
  skipped: no CPU offload detected — nothing for an expert cache to cache.

========== CAPTURE: INTEGRITY ==========
  status: OK
  (no capture-level defect detected — this is NOT a statement about the numbers'
   quality, only that the measurement machinery did its job)
  swap check   : WARN — 1017324 kB of the SERVING PROCESS sits in swap, but the host swapped in only 0 MB during the run (limit 64 MB, SWAP_IN_FAIL_MB): cold pages, not paging

=== GPU state ===
0, 0 %, 71557 MiB, 81920 MiB, 60.75 W, 37
1, 0 %, 71557 MiB, 81920 MiB, 64.78 W, 43

=== Interconnect (three layers) ===
  layer 1  driver P2P grant : NVLink bridge present (topo -m reports NV#); kernel module: open
  layer 2  NCCL use         : no NCCL_P2P*/NVLINK_MODE in the serving environment (engine default)
  layer 3  engine custom-AR : ENGAGED — engine initialized its custom all-reduce kernel
  verdict  : ✓ interconnect: NVLink engaged (custom all-reduce ON)

=== Last 3 SpecDecoding metrics ===
(APIServer pid=1) INFO 12-26 18:15:29 [metrics.py:136] SpecDecoding metrics: Mean acceptance length: 5.58, Accepted throughput: 249.68 tokens/s, Drafted throughput: 381.47 tokens/s, Accepted: 2497 tokens, Drafted: 3815 tokens, Verified: 3815 tokens, Per-position acceptance rate: 0.925, 0.822, 0.732, 0.628, 0.565, 0.494, 0.417, Avg Draft acceptance rate: 65.5%
(APIServer pid=1) INFO 12-26 18:15:39 [metrics.py:136] SpecDecoding metrics: Mean acceptance length: 3.88, Accepted throughput: 28.50 tokens/s, Drafted throughput: 69.30 tokens/s, Accepted: 285 tokens, Drafted: 693 tokens, Verified: 693 tokens, Per-position acceptance rate: 0.697, 0.545, 0.384, 0.343, 0.323, 0.293, 0.293, Avg Draft acceptance rate: 41.1%
(APIServer pid=1) INFO 12-26 18:15:49 [metrics.py:136] SpecDecoding metrics: Mean acceptance length: 2.00, Accepted throughput: 0.10 tokens/s, Drafted throughput: 0.70 tokens/s, Accepted: 1 tokens, Drafted: 7 tokens, Verified: 7 tokens, Per-position acceptance rate: 1.000, 0.000, 0.000, 0.000, 0.000, 0.000, 0.000, Avg Draft acceptance rate: 14.3%
```

</details>

## Soak status

> ⚠️ **Soak: not included in this report.**
>
> This run used `--bench` (or `--verify`/`--stress` only) — the soak-continuous
> test was skipped. Cross-rig bench contributions on club-3090 want the soak
> verdict so we can tell whether Cliff 2b is open on your rig class.
>
> Run soak separately and paste its output as a follow-up:
>
> ```bash
> bash scripts/soak-test.sh --continuous   # auto-detects endpoint + container
> ```
>
> Takes ~25 min. The `[soak]` summary block (verdict, max VRAM growth, silent-empty %, TPS retention) is what ends up in the bench-template's "Soak verdict" dropdown. See [docs/CLIFFS.md](https://github.com/noonghunna/club-3090/blob/master/docs/CLIFFS.md) for context.

## Check summary

| Stage | Exit | Verdict | Detail |
|---|---:|---|---|
| bench.sh | 0 | PASS | — |

**Overall: PASS** — every stage that ran passed. `report.sh` exits 0.

---

_Generated by `bash scripts/report.sh`. Flags: `--verify` (verify-full), `--stress` (verify-stress, incl. the Cliff 2 needles), `--soak` (SOAK_MODE=continuous, catches Cliff 2b), `--bench` (canonical TPS), `--agentic` (multi-turn TTFT/decode curve-shape, ~8 min estimate), `--concurrency` (N=1/2/4 streams, capped at the served slots, ~5 min estimate), `--kv-agentic` (real agent workload for the KV offload tier — needs a slug booted with KV_OFFLOAD_GB, ~15 min estimate on 2x 3090 dual-fast, RAM mode), `--studio` (AI Studio / ComfyUI container log tails — for generation bugs), `--full` (all six, ~48 min estimate). Use `--no-redact` to disable redaction (internal sharing only). Exit code: 0 all-clear · 2 advisory-only · 1 hard failure._

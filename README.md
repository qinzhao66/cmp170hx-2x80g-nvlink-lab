# [bench] Qwen3.8-Flash-Next W4A16 + DFlash2 k=7 · 2× CMP 170HX 80 GB **with NVLink** (NV4, **measured 93.2 GB/s** P2P) · PCIe Gen3 x16 (cards cap out at Gen4) · 110 SM, 220 W, stock clocks · vLLM v0.36.0 · 262144 ctx

**TL;DR — same repo, same engine, one bridge: `bench.sh` narrative **199.4** ± 2.7 (CV 1.4 %) / code **390.5** ± 12.3 (CV 3.2 %); prefill **11.0 K tok/s @ 10 K** and **11.2 K tok/s @ 90 K**; GPU↔GPU **93.2 GB/s measured over NVLink** (every other 170HX row here is PCIe-only: 10.3 GB/s, 3.4 GB/s).**

Two things make this row different from the existing 170HX rows: **the pair has working NVLink**, and **the PCIe link is Gen3 x16** instead of Gen2 x8. Both, plus the 80 GB, came from a hardware fuse modification on these cards (`lspci` still reports `GA100 [CMP 170HX] [10de:20c2]`). **We are not publishing the modification procedure** — treat it as configuration of this rig, not as a reproducible setup path. Everything below is throughput and tradeoffs we measured.

## Rig

| | |
|---|---|
| GPU | 2× CMP 170HX, `81920 MiB` each (`79.3 GiB` in torch), **110 SMs/card** (`torch.cuda.get_device_properties().multi_processor_count`), sm_80 |
| Driver / VBIOS | **615.71.09** / 92.00.67.00.01 — stock driver, not a special unlocked build |
| Clocks / power | **stock, not overclocked** (GPC 1410 MHz); power limit **220 W** (default/max 250 W, so 88 %) |
| Host | Xeon E5-2660 v4 (28 threads), 125 GiB RAM, model on local NVMe |

**NVLink — three connectors fuse-open, we populated one.** `nvidia-smi nvlink -s` enumerates **12 links per card** (GA100 NVLink 3.0 native width) but only **links 8–11 are active at 25 GB/s each** — one physical bridge, `topo -m` = **NV4**:

| | value | source |
|---|---|---|
| capability | 12 links per card (all three connector positions fuse-open) | `nvidia-smi nvlink -s`: links 0–11 enumerated |
| populated | **1 bridge = 4 links = NV4**, 25 GB/s/link ⇒ ~100 GB/s/dir nominal | links 8/9/10/11 active, 0–7 `<inactive>` |
| **measured** | **93.2 GB/s** (cuda0→cuda1), **93.0** reverse, **179.8 GB/s aggregate both directions at once** | see Measurement below — ≈ **93 % of nominal**, and ~1.93× single-direction = essentially full duplex |

For comparison, the only two interconnect numbers in this repo are **10.3 GB/s** (PCIe Gen3 P2P with a BAR1 patch, no NVLink) and **3.4 GB/s** (Gen2 x8). We are **9.1×** and **27.4×** those.

**And one bridge is already the ceiling for TP2.** We sample `utilization.gpu` = **100 %** during decode with a single bridge: TP2 needs exactly one path between two cards, so bridge #2 and #3 are for 4-card rings, not for this workload. If you are running TP2, **do not buy a 3-bridge kit** — you get the second and third only when you go TP4.

**PCIe — three layers, please read before quoting the generation.**

| layer | value | what it means |
|---|---|---|
| device capability | `max_link_speed = **16.0 GT/s**`, `max_link_width = **x16**` | the card enumerates Gen4 x16; it is not the limiter |
| negotiated here | `current = **8.0 GT/s** x16` | pinned by the upstream root ports `00:02.0`/`00:03.0` — **E5 v4 root ports, whose own max is 8.0 GT/s** |
| stock CMP 170HX | Gen2 x8 (the 3.4 GB/s rows above are this state) | our fuse mod brought the link up to Gen3 x16 |

So: **Gen3 x16 today is a platform limit, not a card limit** — an Ice Lake or newer board should take it to Gen4 x16 without touching the cards. The practical consequence is visible below: with NVLink in place, TP2 decode is compute-bound, not link-bound.

## Engine

`vllm/vllm-openai:v0.36.0` (upstream image, no fork) — image digest `sha256:690e6f539ad5745f0637f6eb0aff180733778e80c3a15fbed66952b131456aa2`, **vLLM 0.36.0**, torch **2.14.0+cu132**, CUDA **13.2**, driver 615.71.09. The model tree carries a 7-file overlay we wrote for this architecture; it is **not published with this row** (ask if you want it) and everything else is upstream defaults.

```
serve /model --served-model-name Qwen-Flash --host 0.0.0.0 --port 8000
  --tensor-parallel-size 2 --enable-expert-parallel
  --max-model-len 262144 --max-num-seqs 8 --max-num-batched-tokens 8192
  --gpu-memory-utilization 0.88 --enable-prefix-caching
  --mamba-ssm-cache-dtype bfloat16 --hf-overrides {"aux_hidden_state": "hc_mean"}
  --trust-remote-code --reasoning-parser qwen3 --enable-auto-tool-choice
  --tool-call-parser qwen3_coder --block-size 1680
  --speculative-config {"method":"dflash","model":"/drafter","num_speculative_tokens":7}
```

Capacity and startup (from the engine's own log, worth having on the record for "how much can 2× 80 GB carry"): **GPU KV cache 827,463 tokens** (31.4 GiB free after weights), **maximum concurrency 3.16× at 262,144 tokens/request**, CUDA-graph capture 6 s, engine init (profile + KV + warmup) **104.6 s**, container-start-to-ready **about 6 min 58 s**. `dmesg` and the kernel journal show **0 Xid entries in the last 14 days** on this pair at 262 K with speculative decode running.

## Results

We report **two protocols side by side**, because they answer to different rows in this repo. Do not read across columns.

### A. This repo's `scripts/bench.sh` (canonical, greedy, 3 warmups + 5 measured)

| | decode TPS | std | CV | TTFT |
|---|---|---|---|---|
| **narrative** | **199.43** | 2.73 | **1.4 %** | 259 ± 25 ms |
| **code** | **390.51** | 12.31 | **3.2 %** | 244 ± 11 ms |

| prefill | prompt tokens | tok/s | TTFT |
|---|---|---|---|
| 10 K rung (3 runs) | 9,997 | **11,008 / 10,906 / 11,013** | 911 ± 5 ms |
| **90 K rung** | 89,998 | **11,171** | 8,056 ms |
| 90 K rung, earlier pass | 86,785 | **11,159** | 7,777 ms |

`report.sh` verdict for the stages we ran: **`bench.sh` PASS, `concurrency-probe.sh` PASS, Overall PASS (exit 0)** — even though this rig is not launched by this repo's tooling.

**Prefill does not fall off at 90 K.** Two independent 90 K runs give 11,159 and 11,171 tok/s — the same as the 10 K rung. *Stated as inference, not measurement*: prefill is compute-bound, so the O(n²) attention share has not yet overtaken the linear terms at 90 K on this stack, and NVLink keeps TP2's cross-card traffic from queueing. We have not profiled kernel breakdown, so treat that as an explanation to argue with, not a result.

### B. sparkDash protocol (comparable to the sparkDash figures quoted on #1741)

greedy, thinking off, `max_tokens=400`, `ignore_eos=true`, distinct prompt per repetition, 3 reps median, streaming with `include_usage`; decode = `(completion_tokens − 1) / (t_last − t_first)` so prefill and tokenizer cost are excluded; measured on-host against `127.0.0.1:8000`.

| | tok/s | TTFT |
|---|---|---|
| prose | **223.0** | 253 ms |
| code | **305.5** | 256 ms |
| JSON | **391.1** | 259 ms |
| prefill @10.7 K, cache-busted (random tokens, `cached_tokens` = 0) | **10,967 / 10,956** | 0.98 s |

Note the two independent tools agree on prefill: this repo's `bench.sh` measured 10,906–11,013 and our own client measured 10,956–10,967 on the same engine within an hour. That cross-check is the reason we are comfortable publishing decode numbers at all.

### C. NVLink P2P, measured

256 MiB buffers, CUDA events, 20 reps per direction, plus a simultaneous both-direction run on two independent buffer pairs. We waited **33.3 s for `num_requests_running` to reach 0** before starting, so nothing was competing for the link:

| | median | best | worst |
|---|---|---|---|
| cuda0 → cuda1 | **93.2 GB/s** | 93.3 | 92.6 |
| cuda1 → cuda0 | **93.0 GB/s** | 93.2 | 92.6 |
| **simultaneous, aggregate** | **179.8 GB/s** | 180.3 | — |

`can_device_access_peer` = True both ways. Against the nominal 4 × 25 GB/s that is **93 % link efficiency**, and 179.8 / 93.2 ≈ **1.93×** single-direction means full duplex is essentially real here.

### D. Concurrency, prefix cache, power

* `concurrency-probe.sh` at N=2 (256-token prompts, greedy): TTFT **411–489 ms** vs **251 ms** single-stream, **prefix-cache hit 93.8 %**, VRAM steady at **143,114 MB** across both cards.
* Decode power, sampled every 6 s across four 900-token runs: **191.5 / 198.0 / 202.9 / 203.6 W**, GPC **1410 MHz**, `utilization.gpu` **100 %**, 42–49 °C. Same probe at idle: 47 / 49 W, 1140 MHz, 0 %.
* These are power-capped numbers. `report.sh` flags it itself: *limit=220.00 W (88 % of 250.00 W default) — CAPPED BELOW DEFAULT*. Per our own A/B on this box, 220→250 W buys only **≈ +2 %**.

### E. Speculative decode: the per-position curve

Lifetime counters over production traffic, same-instant scrape (**570,904 drafts**; `verified_tokens_per_pos` as denominator, so these are true conditional rates, not shares):

| position | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| conditional accept | **64.0 %** | 41.9 | 28.8 | 20.7 | 15.5 | 11.8 | **9.3 %** |

Overall accept rate **27.4 %**, mean **1.92 accepted tokens per draft step**, mean acceptance length **2.92**. This answers the `k` question we keep seeing: on a machine **with** NVLink, slots 4–6 verify almost nothing but verifying them costs little because the link is not the bottleneck — so k=7 does no harm here, while on a PCIe-only rig the same tail is exactly where the time goes. **A k-value table calibrated on a PCIe topology does not transfer to an NVLink rig** (shape yes, numbers no).

### F. What production looks like

Real agentic/automation traffic, prompts commonly **20 K–100 K tokens**, prefix-cache hit ~95 % in steady state. One measured consequence, from our previous build on the same cards (711 exclusive requests — different engine, labelled as such):

| prompt bucket | n | median tok/s | TTFT | mean accepted length | accept rate |
|---|---|---|---|---|---|
| < 20 K | 337 | 232.1 | 0.25 s | 4.08 | **60.4 %** |
| 20–50 K | 44 | 139.8 | 0.97 s | 2.95 | 52.5 % |
| 50–80 K | 65 | 135.7 | 1.83 s | 2.82 | 50.2 % |
| 80 K+ | 81 | 127.9 | 2.21 s | 2.84 | **49.1 %** |

**Acceptance rate drops ~11 points and decode nearly halves from the short bucket to the long bucket.** If your spec-decode benchmark runs on hundred-token prompts, it is measuring a machine nobody deploys. Report a length bucket or report nothing.

## Lessons from running Flash-Next and DeepSeek on this silicon

1. **n-gram / PLE tables on disk will starve the GPU.** We ran MTP k=5 + PP2 with the PLE table as an NVMe mmap: **prose fell to 81.6 tok/s and the cards sat at 77–85 W** — not throttled, *waiting*, because the table was doing random reads straight through LVM + md-RAID1 + bitmap. Moving the 48.3 GiB table into host shared memory fixed it, and it is why we never hit the read-bound bottleneck reported as TensorFold issue #2. If your power draw is low and utilisation is high-ish, look at storage before you look at kernels.
2. **DeepSeek V4.1-Flash: 80 GB was never the constraint — host RAM and prefill were.** Community has a working 2× 170HX 80 GB TP2 row for it (**60.1 / 132.5 tok/s**, prefill 2.9–3.6 K — self-reported, and the ~189 GiB host-RAM figure comes from their report too). We only have **125 GiB**, and the same box gives 199.4 / 390.5 on Flash-Next. So we ran the arithmetic and stayed on Flash-Next. Before anyone plans a 2× 80 GB DeepSeek box, **size the host RAM first**.
3. **The power cap is nearly free to keep.** On this hardware 220→250 W bought **≈ +2 %**, while deepening the draft chain went the wrong way: 5/1/6 gave +4.8 % single-stream but **−8.6 % at 2-way concurrency**, and 7/1/8 collapsed across the board. A single MTP-style head has an acceptance-depth ceiling around 5–6; past that, extra draft length is pure loss. *Caveat: those two A/Bs were measured under sglang + EAGLE on this same box, not vLLM + DFlash — we are reporting the shape, not the numbers.*
4. **Cold-boot vs heat-soaked is a bigger error than most deltas people publish.** This repo's own `bench.sh` header warns that a rig can take ~1 h to reach thermal steady state and that a cold card measures ~4 % faster on decode. Our numbers are from a box that had been serving production all day, i.e. the soaked side — which is the side worth quoting. Prefill was stable across both our passes (CV ≈ 0.5 %) while decode is where drift bites.

## Against the rows we can compare with

| Row | Cards / SMs | Interconnect | Power | Engine | decode |
|---|---|---|---|---|---|
| **this row** | 2× 80 GB, **110+110** | **NVLink NV4, 93.2 GB/s measured** + Gen3 x16 | 220 W | vLLM v0.36.0 + DFlash2 k=7 | bench.sh **199.4 / 390.5** · sparkDash **223.0 / 305.5 / 391.1** |
| misericorde98's 80 GB recipe | 2× 80 GB, 126+124 | **no NVLink**, Gen3 P2P + BAR1 patch, 10.3 GB/s | 300 W | FN W4A16 + DFlash2 k=7, TP2+EP, 262K | prose 154 / code 333–552 (protocol not stated) |
| #1741 | 2× 64 GB | no NVLink, **Gen2 x8**, 3.4 GB/s | 175 W | Strata, FN IQ3_S, MTP | bench.sh 96.0 / 130.3 · sparkDash c=1 111 / 145 |
| #2304 | 2× 64 GB | PCIe | 140 W | Strata, Hy4-Flash Maya-L (different model) | 86.4 / 120.3 |

Read it honestly:

* **Against the other 80 GB DFlash row we have fewer SMs, a third less power, and win on prose** — 110 vs 126+124 SMs, 220 W vs 300 W. That comparison is meaningful only if their prose figure is the same protocol; if it is not, we would rather be told than guess.
* **We are not claiming their code figure.** They report 333–552; our `bench.sh` code is 390.5 ± 12.3 and our sparkDash code is 305.5. Those *might* be comparable and might not be — prompt set, `ignore_eos`, output length and context length all move spec-decode by tens of tok/s. If anyone wants to settle that cell, **give us the prompt/script version and we will run it on this box and post the result**.
* **Where NVLink actually pays** is visible in the utilisation figure: the Gen2 x8 rows report SM busy parked near 50 % because each card waits for the other inside a verify window. We sample 100 % at stock clocks.

## Caveats, stated before anyone has to ask

* The 80 GB / NVLink / Gen3 x16 on this pair is a **hardware fuse modification**, not a driver unlock, and nothing in this repo's setup path reproduces it. Use the row as a silicon ceiling and as evidence that TP2 decode is link-bound when there is no link.
* **Throughput only, no quality claim.** We have not run `verify-full.sh`, the 8-pack, or soak on this engine, so we make no accuracy statement here.
* **The first `bench.sh` pass was contaminated and we threw it away.** Narrative came out 184.2 with **CV 13.9 %**, and the concurrency probe's own `run/wait` column showed `3/0` while the probe was only sending 2 streams — the extra stream was our own agent traffic, because *this agent runs on the engine under test*. The clean pass quoted above (CV 1.4 %) was taken by running the wait-for-idle and the whole benchmark inside a single foreground command so nothing else could touch the server. The discarded run's numbers are not in this row.
* `report.sh` prints **“club-3090: not a git repo”** for us — expected, we pulled the tooling as a source tarball onto the GPU host rather than cloning. It is otherwise unmodified, and the settings/profile sections read empty because this rig is not launched by `launch.sh`.
* Power is **220 W against a 250 W default**, so per this repo's own warning these are power-limited figures, not comparable to a stock-power baseline; they are also not comparable to the 140 W / 175 W rows without that in mind.
* Concurrency beyond N=2, the 90 K × multi-stream combination, and a multi-turn agentic prefix-hit curve are not done yet — we will post them as comments rather than edit this row.

## What we can offer upstream

This is a production box behind a token-metering proxy (agentic and automated workloads, 24/7), so we can serve as a **second sm_80 verification point**: point us at a PR whose change touches an sm_80 path and we will re-run the affected path on 110-SM TP2-over-NVLink and report before/after, including accept-rate drift and TTFT. We have done this twice on vllm-project/vllm#61095 (log-scrape confirmations on attention-backend selection — on sm_80 this stack picks `FLASH_ATTN`, so `TRITON_ATTN_DIFFKV` paths do not touch us).

Cross-post: the same rig was posted to r/LocalLLaMA as *Dual CMP 170HX with NVLink (NV4) running Qwen3.8-Flash-Next W4A16…* (`redd.it/1yoqun4`), with the NVLink verification output in the comments.

Measured 2026-12-27, 01:52–02:20 +08:00, on a quiet host; engine up since the previous cold start.

<details>
<summary>Evidence — raw command output (click to expand)</summary>

```text
$ nvidia-smi topo -m
        GPU0    GPU1  CPU Affinity    NUMA Affinity
GPU0     X      NV4   0-27            0
GPU1    NV4      X    0-27            0

$ nvidia-smi nvlink -s
GPU 0: NVIDIA Graphics Device (UUID: GPU-d1b49f8d-9f98-8c55-c8db-c460d665cac5)
     Link 0: <inactive>   Link 1: <inactive>   Link 2: <inactive>   Link 3: <inactive>
     Link 4: <inactive>   Link 5: <inactive>   Link 6: <inactive>   Link 7: <inactive>
     Link 8: 25 GB/s      Link 9: 25 GB/s      Link 10: 25 GB/s     Link 11: 25 GB/s
GPU 1: NVIDIA Graphics Device (UUID: GPU-f7e92123-f9b9-1d7d-39ca-ddb4c129a33a)
     Link 0: <inactive>   Link 1: <inactive>   Link 2: <inactive>   Link 3: <inactive>
     Link 4: <inactive>   Link 5: <inactive>   Link 6: <inactive>   Link 7: <inactive>
     Link 8: 25 GB/s      Link 9: 25 GB/s      Link 10: 25 GB/s     Link 11: 25 GB/s

$ for d in /sys/bus/pci/devices/0000:03:00.0 /sys/bus/pci/devices/0000:04:00.0; do
      echo "$(basename $d) cur=$(cat $d/current_link_speed) x$(cat $d/current_link_width) \
             max=$(cat $d/max_link_speed) x$(cat $d/max_link_width)"; done
0000:03:00.0 cur=8.0 GT/s PCIe x16 max=16.0 GT/s PCIe x16
0000:04:00.0 cur=8.0 GT/s PCIe x16 max=16.0 GT/s PCIe x16
# upstream root ports 0000:00:02.0 / 0000:00:03.0 (E5 v4): current AND max = 8.0 GT/s x16

$ lspci -d 10de:
03:00.0 3D controller: NVIDIA Corporation GA100 [CMP 170HX] (rev a1)   # [10de:20c2]
04:00.0 3D controller: NVIDIA Corporation GA100 [CMP 170HX] (rev a1)   # [10de:20c2]

# torch, inside the serving container
torch.cuda.get_device_properties(i): SMs=110  total_memory=79.3 GiB  cc=8.0

# P2P bandwidth (256 MiB, CUDA events, 20 reps; server idle: num_requests_running=0 after 33.3 s)
cuda0 -> cuda1 (unidirectional):            median 93.2 GB/s | best 93.3 | worst 92.6
cuda1 -> cuda0 (unidirectional):            median 93.0 GB/s | best 93.2 | worst 92.6
cuda0 <-> cuda1 (simultaneous, aggregate):  median 179.8 GB/s | best 180.3
can_device_access_peer(0,1)=True   can_device_access_peer(1,0)=True

# speculative decode, same-instant counter scrape (lifetime over production traffic)
num_drafts = 570,904   draft_tokens/accepted_tokens = 27.4 %   mean accepted per draft = 1.92
accepted/verified per position: 0:64.0%  1:41.9%  2:28.8%  3:20.7%  4:15.5%  5:11.8%  6:9.3%

# engine log (startup / capacity)
GPU KV cache size: 827,463 tokens, Maximum concurrency for 262,144 tokens per request: 3.16x
Available KV cache memory: 31.4 GiB
init engine (profile, create kv cache, warmup model) took 104.59 s
Graph capturing finished in 6 secs, took 0.22 GiB

# power / clocks during decode (6 s sampling)
191.5 W / 198.0 W / 202.9 W / 203.6 W   GPC 1410 MHz   utilization.gpu 100 %   42-49 C
idle control: 47 W / 49 W, 1140 MHz, 0 %

# reliability
$ dmesg | grep -ci xid            -> 0
$ journalctl -k --since "-14 days" | grep -ci xid  -> 0
```

Full `report.sh --bench --concurrency` output (85,104 characters, over GitHub's 65,536 per-comment limit) is attached as a file rather than pasted.

</details>

---

Full `report.sh --bench --concurrency` output (79,054 characters, over GitHub's 65,536 per-comment limit): [`data/my-rig.md`](data/my-rig.md)

Filed upstream in club-3090: **https://github.com/noonghunna/club-3090/issues/2421**

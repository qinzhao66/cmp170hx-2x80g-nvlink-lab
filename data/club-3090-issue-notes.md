Everything below is what `report.sh` cannot see about this machine. The report above is the canonical record; this is context.

## 1. Interconnect — what we actually have, and what one bridge buys

The rig is 2× CMP 170HX 80 GB (`lspci` still reports `GA100 [CMP 170HX] [10de:20c2]`), **110 SM per card**, sm_80, driver **615.71.09 (stock, no patched fork)**, stock clocks, power cap **220 W of 250 W default**. The report flags the cap; we treat every number here as power-limited and we measured the cost of that cap ourselves (§4).

The 80 GB, the NVLink, and the Gen3 link all come from a **hardware fuse modification** on the cards. We are not publishing the method — please treat it as a configuration fact about our rig, not a setup path this repo's `launch.sh` can reproduce.

**NVLink, three layers:**

| layer | value |
|---|---|
| enumerated capability | **12 links per card** — all three connector positions wire up |
| physically attached | **one bridge = 4 links** → `topo -m` reports `NV4`; active links are exactly 8/9/10/11 at 25 GB/s each, links 0–7 `<inactive>` |
| measured payload | **93.2 GB/s** one-way, **179.8 GB/s** both directions at once |

Method: 256 MiB per direction, CUDA events (not wall clock), 20 reps, and — the part that matters — we **waited for `num_requests_running=0`** (33 s) before starting, because the serving engine was live on these cards. Unidirectional medians 93.2 / 93.0 GB/s (best 93.3, worst 92.6). Simultaneous aggregate 179.8 GB/s (best 180.3). Against the 4×25 GB/s nominal that is **93 % efficiency**, and 179.8/93.2 ≈ 1.93× means full duplex is essentially real, not marketing.

The two other 170HX rows in this repo are PCIe-only: **10.3 GB/s** (Gen3 P2P + BAR1) and **3.4 GB/s** (stock Gen2 x8). So the bridge is **9.1× / 27.4×** respectively — but see §2 for where that money actually lands.

**The part we did not expect and would like to contribute:** with **one** bridge, `utilization.gpu` during decode already sits at **100 %** on both cards (sampled: 191.5 / 198.0 / 202.9 / 203.6 W at 1410 MHz, idle control 47/49 W at 1140 MHz, 0 %). TP2 needs one wire between two cards. **Do not buy a three-bridge kit for a TP2 box** — the second and third bridges are for TP4 ring shapes. We now believe the only honest use of the extra connector positions on a 2-card rig is TP4 ambitions.

## 2. Where NVLink pays, stated as a mechanism

Several rows here self-report SM busy stuck near ~50 % — that is two cards waiting on each other inside one verify window, not a compute shortage. Our default-clock sampling hits 100 %. The bridge does not make the GEMMs faster; it removes the wait. If your SM busy is already ~100 % on PCIe, a bridge buys you nothing on decode and you should spend the money on context or slots.

## 3. PCIe, three layers — please read before quoting a link width at us

| layer | value |
|---|---|
| device capability (`max_link_speed`) | **16.0 GT/s x16** — the card is a Gen4 x16 device |
| negotiated today (`current_link_speed`) | **8.0 GT/s x16** |
| why it stops there | upstream root ports `00:00:02.0` / `00:00:03.0` on this E5-2660 v4 platform: their **own** `max_link_speed` is 8.0 GT/s |
| stock 170HX posture | Gen2 x8 (that is the 3.4 GB/s row) |

So: Gen3 x16 here is a **platform limit, not a card limit**. A newer socket would take these cards to Gen4 x16 without touching them. When you compare host-memory-offload rows, this is the variable that moves, and it is the reason our n-gram/PLE-to-DRAM experiment behaves as in §4.

## 4. Four lessons, each of which cost us a day

**(a) Putting n-gram / PLE tables on disk starves the GPU.** We ran MTP k=5 + PP2 with the PLE table mmap'd on NVMe: **81.6 tok/s prose, whole card at 77–85 W**. The GPU was not slow, it was *idle waiting on the host* — random reads punching through LVM + md1 + a dirty bitmap. Moving the table into host shared memory (48.3 GiB) restored normal numbers, and it also sidesteps the read-path bottleneck described in this repo's TensorFold issue #2. **If your wattage is low while utilisation looks plausible, audit the storage path before you audit kernels.**

**(b) On DeepSeek V4.1-Flash, 80 GB was never the binding constraint — host RAM and prefill were.** There is a working 2×80G TP2 row in this community (**60.1 / 132.5**, self-reported; the ~189 GiB of host memory in that report is also self-reported). Our box has **125 GiB**. Same two cards run Flash-Next at 199.4 / 390.5 (§A above). We did the arithmetic and stayed on Flash-Next. **If you are speccing 2×80G specifically for DS, measure your host RAM first — the card memory is not the wall.**

**(c) The power cap cost us about 2 %.** Same-box A/B: 220 W → 250 W default moved throughput by **≈ +2 %**. Going the other way, deeper caps look like an engine regression, exactly as `report.sh` warns. Related and more interesting: the draft chain does not scale with watts. 5/1/6 gave **+4.8 % single-stream but −8.6 % at N=2**; 7/1/8 fell apart everywhere; a single drafter layer caps useful accept depth around 5–6. *Both A/B pairs are from our earlier sglang+EAGLE era on this same box — the shapes are transferable, the numbers are not current-engine.*

**(d) Cold-boot vs soaked disagreement is larger than most differences people report.** `bench.sh` itself warns that a hot steady state can take ~1 h and that a cold card can decode ~4 % faster. Our numbers come from an engine that had been up and carrying production traffic all day (soaked side). Prefill moved ~0.5 % CV across two rounds; it is decode that drifts. **Report which side of a reboot you are on or your number is not a number.**

## 5. Speculative decode: the per-position curve, not the headline accept rate

Lifetime counters over real production traffic — **570,904 drafts**, denominator `verified_tokens_per_pos`, so these are true conditional rates:

| position | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| accepted | **64.0 %** | 41.9 % | 28.8 % | 20.7 % | 15.5 % | 11.8 % | **9.3 %** |

Headline accept **27.4 %**, mean bonus tokens per draft **1.92**, mean accepted length **2.92**.

The shape is the finding. Slots 5 and 6 earn ~12 % and ~9 % — they pay for themselves only when verification is nearly free. **On NVLink we could not tell you what those last two slots cost, and that is an honest admission: they neither help nor hurt. On a PCIe rig they are where your time goes.** Which means a k-table calibrated on a PCIe topology is not portable to a bridged box — the shape carries over, the numbers do not.

## 6. What this box looks like in production, by prompt length

Real load is agent/automation traffic with prompts routinely **20 K–100 K tokens** and ~95 % steady-state prefix hits. Bucketed decode over 711 exclusive requests (*previous build on this box, different engine — labelled as such, not current vLLM*):

| prompt length | decode tok/s | accept rate |
|---|---|---|
| < 20 K | **232.1** | 60.4 % |
| 20–50 K | 139.8 | 52.5 % |
| 50–80 K | 135.7 | 50.2 % |
| 80 K+ | **127.9** | 49.1 % |

Accept rate falls ~11 points and throughput roughly halves from the shortest bucket to the longest. **Anyone who benchmarks speculative decoding on a hundred-token prompt is measuring a machine nobody deploys.** Report a length bucket or don't report the number.

## 7. How we read the comparison table

| rig | interconnect | power | canonical bench.sh | sparkDash |
|---|---|---|---|---|
| **ours** — 2×80G, 110+110 SM | **NVLink NV4, measured 93.2 GB/s** | 220 W | **199.4 / 390.5** | 223.0 / 305.5 / 391.1 |
| misericorde98 — 2×80G, 126+124 SM | none; Gen3 P2P + BAR1, 10.3 GB/s | 300 W | not labelled — prose 154, code 333–552 | — |
| #1741 — 2×64G | none; Gen2 x8, 3.4 GB/s | 175 W | 96.0 / 130.3 | 111 / 145 (c=1) |
| #2304 — 2×64G | none | 140 W | 86.4 / 120.3 (different model) | — |

Three honest readings:

1. **We win on prose with fewer SMs and a third less power** — *if* the other row's protocol is the same. If it isn't, say so and we will not pretend otherwise; we would rather be corrected than guess.
2. **We are not claiming their code number.** They report 333–552, we report 390.5 ± 12.3 (bench.sh) and 305.5 (sparkDash). Those may or may not be the same measurement — prompt, `ignore_eos`, output length and context length each move this by tens of tok/s. **Whoever wants that cell nailed: publish the prompt and the script version, and we will run it on this box and post the result.**
3. **Do not read across the two protocol columns.** Our own two tools, within one hour, disagree by design.

## 8. A run we threw away, declared up front

Our first `--bench` pass produced narrative **184.2 with CV 13.9 %**. The probe's own `run/wait` showed `3/0` while it only opens two streams — **the third request was our own agent traffic, because the person filing this bench runs on the engine being benched.** We discarded that run; the numbers in §A come from a clean pass (CV 1.4 %) obtained by putting "wait for idle, then the whole measured pass" inside one foreground command and touching nothing meanwhile. **The discarded numbers are not in this row.**

## 9. What is missing from this submission

- **Soak-continuous: not yet run.** This report was generated with `--bench`, and the report says so in its own `Soak status` block. We picked "Not yet run" rather than asserting a verdict we do not have; given that our production load is exactly the multi-turn accumulating-context shape Cliff 2b describes, we consider this the most informative gap in the submission and we will follow up in a comment.
- **Report generated without root.** DIMM count / configured memory speed and PCIe ACS state were skipped (`report.sh` flags this at the top of the report). Not an oversight — we will not hand an agent account sudo on a box that carries live trading traffic.
- `report.sh` prints **"club-3090: not a git repo"** because we placed the tooling on the GPU host from a source tarball rather than a clone. No script was modified. The settings / profile sections read empty because this box is not booted by `launch.sh`.
- Concurrency beyond N=2, 90 K × multiple streams, and the prefix-hit curve over a long agent session are **not measured**. Those will come as comments, not by editing this row.
- **Quality claims: none.** No `verify-full`, no 8-pack, no soak. Speed only.

## 10. What we can offer upstream

This is a production box behind a token-metering proxy, serving agent and automation traffic 24/7, at 262 K context. We can be a **second sm_80 verification point**: point us at a PR that touches an sm_80 path and we will re-run the affected path on 110-SM TP2-over-NVLink and report before/after, including accept-rate drift and TTFT. We have done this twice already on vllm-project/vllm#61095 (with captured logs — note that on sm_80 this stack selects `FLASH_ATTN`, so the `TRITON_ATTN_DIFFKV` path does not reach us).

Cross-link: the same machine has a main post on r/LocalLLaMA (`redd.it/1yoqun4`), with the NVLink verification output in the comments.

# DCVC-RT on Android — Task Understanding & Solution Report

> Synthesized from `references/ChatGPT-AI Codec 低吞吐解決方案.md`, `references/ChatGPT-Bursty Traffic 5G Handling.md`, `references/ChatGPT-DCVCRT RX端處理與I-frame壓縮.md`, and `references/ChatGPT-GRACE paper與repo分析.md`.

---

## 1. Task / Scenario / Goal

### 1.1 System under construction
Real-time AI video streaming using **DCVC-RT** (Microsoft, CVPR 2025) running on a UE phone with a **4-core NPU** (target SoC family: MediaTek D9400, per `DCVC_RT_Android_Implementation_Plan.md`). Maximum clip length ≈ **10 s**. Scenario simulates **low-throughput / congested 5G uplink** — exactly the regime where AI codec rate gain is supposed to pay off.

### 1.2 Current pipeline (TX side)
- `GoP = 15`.
- Each GoP has a **periodic anchor / key P-frame structure**: `I A PPPP A PPPP A PPPP …` (sub-GoP = 5).
- Reference rules: **A refs I or previous A**, **P refs the nearest A**, **P never updates the reference state**. This is by design, since RX cannot send NACK/ACK.
- To overcome NPU under-throughput, the encoder/decoder runs **6 GoPs in parallel** (6 threads). TX therefore produces 6 GoPs' I/A almost simultaneously.
- RX **buffers ≈ 1–2 s** before starting playback so that the slow NPU has a head start.

### 1.3 Hard constraints
- **No RX-side feedback** (no NACK/ACK). Anything that needs handshake (GRACE-style dynamic resync, retransmit of late I) is unavailable.
- **I/A are atomic**: once TX commits to a given I/A bitstream size, RX **must receive it whole and use it whole** — no base/enhancement layering, no partial decode.
- AM (RLC-AM) is being used to protect I/A but only buys reliability, **not deadline**. P frames that arrive on time are still useless if their A is late.
- DCVC-RT model facts that limit options:
  - P-frame DPB size = 1; ctx/ctx_t are deterministically rebuilt by `feature_extractor.forward_part1/part2` from the RX-DPB. Any TX/RX DPB divergence ⇒ entropy decoder drift / corruption.
  - In DCVC-FM/RT, **higher QP index = higher quality / higher bitrate** (opposite of H.26x). `qp_p` is further offset by `shift_qp(qp, fa_idx)` → effective QP can be base + 0/4/8.
  - I-frame uses `DMCI` with 4-pass entropy; P-frame uses `DMC` with 2-pass. Pass count is an **entropy-context knob, not a size knob** — reducing 4→2 generally **increases** I-frame bits, doesn't decrease them.

### 1.4 The failing failure mode
Under low throughput:
1. 6 parallel GoPs synthesize ~6 large I/A near-simultaneously → **anchor burst into 5G PDCP/RLC queue**.
2. AM-protected I/A queue up; **eventually arrive but past their decode deadline**.
3. Non-reference P frames arrive on time but cannot be used (their A is missing).
4. RX 1–2 s buffer drains and stalls; if any A in the chain is late, every downstream A and P is blocked.

### 1.5 Goal of this report
Find solutions that, under the above constraints, **guarantee I/A reach the decode deadline** so the reference chain never breaks and playback never stalls — while the NPU still cannot single-thread keep up. Display quality is secondary; **stall-free playback and DPB sync are primary**.

---

## 2. Solution Catalogue

Each solution is rated:
- **Effectiveness** — how directly it removes the deadline-miss / stall failure mode (★ = marginal, ★★★★★ = decisive).
- **Hardness** — engineering / training cost & risk (◆ = trivial wrapper change, ◆◆◆◆◆ = needs retraining + protocol redesign).

The list is roughly sorted **by effectiveness/hardness ratio** (best ROI first), with the most decisive items toward the top of each tier.

---

### Tier A — Must-do, low cost, high impact

#### A1. Decode-deadline-aware TX scheduler (replace FIFO)
- **What:** Stop sending in inference-completion order. Each packet carries `{frame_id, gop_id, frame_type (I/A/P), decode_deadline, importance, dependency_list}`. Scheduler picks by Earliest-Decode-Deadline-First with importance tie-break. If the scheduler predicts an I/A cannot meet its deadline, **stop sending P** and reserve all bandwidth for I/A.
- **Effectiveness:** ★★★★★ — directly addresses the "P arrives, A doesn't" failure.
- **Hardness:** ◆◆ — pure application-layer scheduler; no model change.
- **Sources:** 低吞吐方案 §方案 4 / §最重要的 TX scheduler 改法; Bursty §3.

#### A2. Stagger 6 parallel GoPs at the network layer
- **What:** Keep 6-thread parallel inference (it's needed for NPU throughput) but **decouple inference completion order from network release order**. Release `GOP0-I → GOP0-A5 → GOP1-I → GOP0-A10 → GOP1-A5 → GOP2-I …` instead of `I I I I I I A A A A A A`.
- **Effectiveness:** ★★★★★ — eliminates the 6× synchronized anchor burst that is currently the worst single offender for the 5G uplink queue.
- **Hardness:** ◆ — TX queue reordering only.
- **Sources:** Bursty §7; 低吞吐方案 §問題 1.

#### A3. Token-bucket / leaky-bucket sender pacing
- **What:** Slice each I/A bitstream into chunks (~MTU-sized). Use a token bucket whose rate tracks a conservative uplink-rate estimate. Cap `bytes_in_flight ≤ latency_budget × estimated_rate` to avoid PDCP/RLC bufferbloat. (Note: pacing alone does **not** let RX decode partial I/A; its job is to prevent modem queue blow-up.)
- **Effectiveness:** ★★★★ — removes self-inflicted queueing delay; works with any other change.
- **Hardness:** ◆◆ — well-understood pattern.
- **Sources:** Bursty §2, §8; RX-端處理 §4.

#### A4. I/A feasibility pre-check + adaptive QP / resolution
- **What:** Before committing to encode an I/A, check `Σ bits(I/A with deadline ≤ T) ≤ conservative_throughput × time_to_T`. If infeasible, **lower the I/A target rate** (raise QP if you confirmed the QP→bits direction empirically; if reversed in DCVC-RT, lower QP), drop resolution, or stretch startup buffer. Never emit an I/A you've already proven can't arrive on time.
- **Effectiveness:** ★★★★★ — turns a deadline miss into a quality dip rather than a stall.
- **Hardness:** ◆◆ — needs an offline `(qp, resolution, content) → bits` lookup table and a BWE estimator (no ACK ⇒ rely on uplink BSR / app-side timestamp delta / 5G modem stats).
- **Caveat:** Verify DCVC-RT QP direction empirically per `references/ChatGPT-DCVCRT RX端處理與I-frame壓縮.md` §1 (higher QP usually = higher quality in DCVC-FM/RT, opposite of H.26x).
- **Sources:** 低吞吐方案 §問題 2 / §1.; RX-端處理 §3, §1.1.

#### A5. P-frame quality ramp instead of high-QP P after low-QP I
- **What:** Don't go `I=42 → P=63` (which can bloat the first P due to bad reference context and create a *new* burst). Use `I_low → P1_low → P2_mid → P3_mid+ …`. Use `shift_qp` carefully — base QP 63 + shift 8 = 71 may fall outside the model's range.
- **Effectiveness:** ★★★ — kills the "burst moved from I to P1" anti-pattern; prevents flicker.
- **Hardness:** ◆ — schedule-only change in `test_video.py`-style frame loop.
- **Sources:** RX-端處理 §2 / §C side-effect; 低吞吐方案 §方案 1.

#### A6. RX-side reference-first NPU decode queue
- **What:** RX NPU must **decode I/A first**, then P only if its A is ready and its display deadline is still valid. Drop expired P before they hit the NPU. Currently the RX is likely doing display-order decode, which wastes NPU on P frames whose anchor never arrived.
- **Effectiveness:** ★★★★ — the single biggest RX-side win when NPU is the bottleneck.
- **Hardness:** ◆◆ — re-prioritize the inference job queue; needs to know per-packet `frame_type` + `ref_a_id`.
- **Sources:** 低吞吐方案 (revised) §RX 端也要改; §最重要的 TX scheduler 改法.

---

### Tier B — High impact, moderate cost

#### B1. Application-level FEC on I/A (replace or supplement AM)
- **What:** Without RX feedback, AM is the wrong tool — retransmits help reliability but blow the deadline. Replace with **proactive FEC**: split each I/A into `k` data shards, add `r` parity shards; RX reconstructs from any `k` of `k+r`. The atomicity constraint ("RX must receive whole I/A") is preserved — FEC just makes the *whole* arrive on time more often.
- **Effectiveness:** ★★★★ — directly attacks the deadline miss for atomic I/A under loss.
- **Hardness:** ◆◆◆ — FEC scheme (Reed-Solomon / RaptorQ), shard sizing, per-class redundancy tuning, header for shard ordering.
- **Sources:** 低吞吐方案 (revised) §AM 不一定是最好的保護方式; GRACE §1, §3.

#### B2. Anchor admission control + adaptive sub-GoP
- **What:** Make sub-GoP length **adaptive** to estimated throughput. Good tput → sub-GoP = 5 (current). Medium → 10. Bad → 15 / anchor-only. Lowers the unavoidable anchor-bit overhead in exactly the regime that's failing today.
- **Effectiveness:** ★★★★ — one of the few levers that lowers I/A *bit demand* rather than re-arranging when it's sent.
- **Hardness:** ◆◆ — encoder schedule change only; verify TX/RX agree on the active sub-GoP via a header.
- **Sources:** 低吞吐方案 (revised) §對 subGoP=5 的重新評估.

#### B3. Bound A-chain dependency depth ("anchor reset")
- **What:** Today, A5→A10→A15→… is one long serial chain — one late A kills every later A. Force `A_(n·k)` to reference I (or another well-known anchor) every k anchors. A late A then only kills k anchors, not the whole 10 s clip.
- **Effectiveness:** ★★★★ — turns catastrophic chain failure into bounded blast-radius.
- **Hardness:** ◆◆◆ — needs encoder support for "anchor reset" reference selection plus a small re-anchor cost; verify DCVC-RT respects the chosen reference (DPB size 1 makes this non-trivial).
- **Sources:** 低吞吐方案 (revised) §A-chain 還有一個隱藏風險.

#### B4. Anchor prefetch using the parallel-inference lookahead
- **What:** Parallel inference already "knows the future". Use that to send the **next 1–2 s of I/A first**, before sending most of the P frames in the current second. RX therefore always has its next anchor on hand when buffer drains.
- **Effectiveness:** ★★★★ — converts the parallel-inference advantage into a network-deadline advantage.
- **Hardness:** ◆◆ — TX scheduler change. Plays well with A1/A2.
- **Sources:** 低吞吐方案 §方案 5; 低吞吐方案 (revised) §rolling anchor prefetch.

#### B5. Hold-frame / motion-extrapolation concealment for late P
- **What:** When a P misses its display deadline, do not stall: hold the last frame, optical-flow extrapolate, or blend. Combined with A6, this guarantees timeline progress: the worst case becomes "lower fps / motion judder", not "black screen".
- **Effectiveness:** ★★★ — keeps the demo alive under sustained low tput.
- **Hardness:** ◆◆ — small classical CV pass on RX; doesn't touch the codec.
- **Sources:** 低吞吐方案 (revised) §P frame 要變成可丟棄.

#### B6. NPU thread-count tuning
- **What:** 6 threads on a 4-core NPU is almost certainly costing more in context-switch / memory-bandwidth contention than it gains. Benchmark 2/3/4/6 threads, watch thermal throttling at 3/5/10 s. A pipelined arrangement (`net rx | rANS | NPU inference | render`) often beats independent GoP workers.
- **Effectiveness:** ★★★ — buys raw NPU throughput without touching protocol or model.
- **Hardness:** ◆◆ — measurement + tuning; risk is mostly time.
- **Sources:** 低吞吐方案 §方案 10.

---

### Tier C — Larger surgery, retains current model

#### C1. Bootstrap-I + delayed refine-I (sequential, no scalability)
- **What:** First I = low-rate, deadline-critical, builds the DPB. After ~0.5–2 s of stable bandwidth, send a **new full I**, which `clear_dpb()`s and re-anchors. Not the same as base+enhancement layering — every I is still atomic, but the system enters a low-quality reference cheaply and trades up later.
- **Effectiveness:** ★★★★ — particularly good for startup.
- **Hardness:** ◆◆◆ — outer scheduler / rate controller; one visible quality jump per refine.
- **Caveat:** Cross-resolution refine (540p→1080p) requires a fresh SPS and a clean `clear_dpb()` — DPB cannot mix resolutions.
- **Sources:** RX-端處理 §5.1.

#### C2. Application-level rolling region/ROI refresh (à la GRACE I-patch)
- **What:** Replace most full I-frames with **per-frame intra patches** that scan the picture every k frames (paper uses k≈30). The first I is small; thereafter the codec mostly sends P + a small intra patch, eliminating periodic full-I bursts. Requires app-layer NAL: `REFRESH_TILE`, with `apply_refresh_tile_to_dpb()` updating both TX and RX DPB identically, plus a `ref_version` field on every P so that out-of-order P never decodes against an unrefreshed reference.
- **Effectiveness:** ★★★★ — for >5 s clips this is the single biggest reduction in burst demand. Aligns directly with the GRACE design that handles your problem in spirit.
- **Hardness:** ◆◆◆◆ — non-trivial protocol design; DCVC-RT does not natively support tile-level intra refresh, so the harness around `DMCI`/`DMC` is custom; `ref_version` must be enforced bit-exactly TX/RX.
- **Sources:** RX-端處理 §6; GRACE §6.

#### C3. Simulcast: low-res mandatory + high-res opportunistic
- **What:** Two fully-independent DCVC-RT streams. RX always plays the low-res; switches up if/when the high-res arrives on time. No shared DPB. This is essentially "fallback stream" as a first-class citizen.
- **Effectiveness:** ★★★★ — best demo-survivability play; black-screen probability collapses.
- **Hardness:** ◆◆◆◆ — 2× encode/decode cost (NPU is already saturated!), so practical only if low-res can run on CPU/GPU instead of NPU, or if a classical low-bitrate H.264 fallback is used for the safety stream.
- **Sources:** 低吞吐方案 §方案 8; RX-端處理 §5.2.

#### C4. Randomized-interleave packetization (GRACE pattern)
- **What:** Map latent elements to packets via a pseudo-random permutation (`packet_i = {idx | hash(idx, seed) % N == i}`) instead of contiguous tiles. A lost packet then degrades the whole frame *uniformly* rather than wiping out one spatial region.
- **Effectiveness:** ★★★ — only meaningful if you allow partial-decoded I/A (currently disallowed by your atomicity constraint), so this is a pre-requisite for C5 below, not a stand-alone win in your current spec.
- **Hardness:** ◆◆◆ — packetizer change + RX zero-fill on missing packets; shared CDF / per-channel Laplace prior to keep distribution metadata small (else 40 %+ overhead, per GRACE).
- **Sources:** GRACE §3, §4.

---

### Tier D — Heavy lift, requires retraining or constraint relaxation

#### D1. Latent-loss-aware fine-tune (GRACE-style)
- **What:** Fine-tune DCVC-RT with **random masking on quantized `y_hat` / `z_hat` / motion latent** (e.g., 5/10/20/40 % zero-out) so the decoder learns graceful partial-latent reconstruction. Pair with C4.
- **Effectiveness:** ★★★★★ for loss resilience, **but only if you can relax atomicity** (otherwise C4 is also disabled, so this trains for a perturbation the system never sees). Under your current atomicity rule, the value is limited to robustness against minor pre-AM losses.
- **Hardness:** ◆◆◆◆◆ — full training pipeline + datasets + evaluation. Risk of RD regression.
- **Sources:** GRACE §2; GRACE §8 ("PoC A").

#### D2. True scalable I-frame (base+enhancement, retrained)
- **What:** Split `y` into base/enhancement channels at training time so a future RX can decode `y_base` alone for a usable, low-quality but complete I. Critical correctness rule: **P frames must reference only the version both sides are guaranteed to have** (i.e., `y_base`); enhancement is display-only.
- **Effectiveness:** ★★★★ if delivered, but contradicts the user-stated atomicity constraint, so adopting it requires explicit constraint change.
- **Hardness:** ◆◆◆◆◆ — encoder/decoder redesign + retraining + RD-curve validation + bit-exact `ref_version` protocol.
- **Sources:** RX-端處理 §5.3; 低吞吐方案 (initial) §方案 1, §2.

#### D3. Switch P 4-pass / 2-pass for I (or other entropy-pass redesign)
- **What:** Cited as a candidate for shrinking I bits. **Verdict from references: this does NOT shrink I bits;** fewer entropy passes → less context → larger entropy code in expectation. Only worth pursuing if the goal is lower I-frame *latency*, not lower bits, and only with retrained matched encoder/decoder masks.
- **Effectiveness:** ★ for the stated problem.
- **Hardness:** ◆◆◆◆◆.
- **Sources:** RX-端處理 §"I-frame 太肥…2-pass" full discussion.

---

## 3. Recommended Implementation Order (effectiveness / hardness)

| Phase | Items | Why first | Touches |
|------:|-------|-----------|---------|
| **P0 (week 1)** | A1, A2, A3, A6, A5 | Removes self-inflicted burst + uses NPU correctly. No model change. | TX scheduler, packetizer, RX inference queue, frame-loop QP picker |
| **P1 (week 2)** | A4, B2, B6 | Adds adaptive admission control & sub-GoP; tunes NPU. Still no model change. | Rate controller, encode params, threading |
| **P2 (week 3-4)** | B1, B3, B4, B5 | FEC for atomic I/A, anchor-chain reset, anchor prefetch, RX concealment. Demo-grade robustness. | Transport (FEC), encoder ref-selection, RX concealer |
| **P3 (later)** | C1, C2 | Quality-jump and rolling-refresh once the timeline is stable. | Outer rate controller; new `REFRESH_TILE` NAL + `ref_version` |
| **P4 (research)** | D1 + C4, D2 | Only if atomicity constraint can be relaxed and a retraining cycle is acceptable. | Training, model surgery |

The P0 set alone resolves the **headline failure mode** ("P arrived, A didn't, RX stalls") without touching the DCVC-RT model or training.

---

## 4. Single-sentence summary of the right strategy

> **Treat I/A as an unbreakable reference backbone: budget them before encoding so they fit on-time at conservative throughput, ship them deadline-first with FEC instead of FIFO + AM, decode them ahead of P on the RX NPU, and let P become opportunistic display data that may be dropped, ramped, or concealed.** Layered/scalable I-frames and GRACE-style loss-aware retraining are higher-ceiling but cost retraining and (for layering) a relaxation of the current "I/A atomic" constraint.

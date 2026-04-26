# AI Codec 低吞吐解決方案

**User:** Anonymous  
**Created:** 4/25/2026 8:42:37  
**Updated:** 4/25/2026 9:13:17  
**Exported:** 4/26/2026 22:54:55  
**Link:** [https://chatgpt.com/c/69ec0d9a-3228-83e8-930b-7c2246ce14ab](https://chatgpt.com/c/69ec0d9a-3228-83e8-930b-7c2246ce14ab)  

## Prompt:
2026/4/25 上午8:42:37

我現在用AI DCVC-RT codec，在有 4 core 的 UE phone NPU 上 inference 來不及 所以用以下方式workaround(但其實還是來不及
inference 方式是: GoP=15, 一次開啟6個thread 共inference 6個GoP, TX端會近乎同時得到6個first frame in 各個GoP，依此類推，收端會buffer 1-2 sec後等收到一固定量的GoP後開始decode，這樣才來的急在RX端decode inference順暢撥放直到影片結束(影片總長最多10s)

另外有一大難點，我們要模擬擁塞低tput場景，AI codec能揮發效用，但 I frame 和重要 periodic reference p frame(LTR) 的封包，就算用AM保護，但是可能太晚到，其他後面的non reference pframe都到了，I frame/key reference p frame 可能還沒到齊全 (I frame bitsize又特別大) 讓buffer想要解決decode太慢的目的也失效

想想辦法幫我解決問題 不然專案要失敗了

## Response:
2026/4/25 上午8:42:37

> **Searching for DCVC-RT real-time video codec papers**
>
> [Towards Practical Real-Time Neural Video Compression](https://arxiv.org/abs/2502.20762)
> [microsoft/DCVC: Deep Contextual Video Compression](https://github.com/microsoft/dcvc)
> [Towards Practical Real-Time Neural Video Compression](https://openaccess.thecvf.com/content/CVPR2025/papers/Jia_Towards_Practical_Real-Time_Neural_Video_Compression_CVPR_2025_paper.pdf)
> [DCVC-RT : Towards Practical Real-Time Neural Video ...](https://dcvccodec.github.io/)
> [Loss-Resilient Real-Time Video through Neural Codecs](https://www.usenix.org/system/files/nsdi24-cheng.pdf)
> [PERCEPTUAL NEURAL VIDEO COMPRESSION WITH ...](https://openreview.net/pdf/1c575c262fa2344f35564e1c3967d77b6aa3555a.pdf)
> [Advances in Neural Video Compression: A Review and ...](https://www.preprints.org/manuscript/202604.0035)
> [GRACE: loss-resilient real-time video through neural codecs](https://dl.acm.org/doi/10.5555/3691825.3691854)
> [Reinforced Rate Control for Neural Video Compression via ...](https://ojs.aaai.org/index.php/AAAI/article/view/38480/42442)
> [JVET-AM_notes_d0.docx](https://www.itu.int/wftp3/av-arch/jvet-site/2025_06_AM_Daejeon/JVET-AM_notes_d0.docx)
> [應用先進技術強化基於條件式高斯化流的學習式視訊壓縮](https://thesis.lib.nycu.edu.tw/bitstreams/c9673792-3054-4e08-a9e7-5cb3a1cffaff/download)
> [Daily Papers](https://huggingface.co/papers?q=generative+neural+video+compression)
> [Multiple description coding for robust image and video ...](https://theses.hal.science/tel-04826346v1/file/2024COAZ4028.pdf)
> [Towards Practical Real-Time Neural Video Compression](https://www.researchgate.net/publication/394512434_Towards_Practical_Real-Time_Neural_Video_Compression)
> [Towards Robust And Practical Neural Video-Conferencing](https://dspace.mit.edu/handle/1721.1/153826)
> [arXiv:2207.05315v3 [cs.CV] 15 Aug 2022](https://mapl.cs.nycu.edu.tw/content/pages/papers/2207.05315.pdf)
> [Hairpin: Rethinking Packet Loss Recovery in Edge-based ...](https://zilimeng.com/papers/hairpin-nsdi24.pdf)
>
> **Searching for accurate citations and PDFs**
>
> [GitHub - microsoft/DCVC: Deep Contextual Video Compression · GitHub](https://github.com/microsoft/dcvc)
> [Towards Practical Real-Time Neural Video Compression](https://arxiv.org/html/2502.20762v1)
>
> **Solving real-time video decoding issues**
>
> It seems like the NPU's inference is struggling with parallel GOPs, causing delays with I-frames and reference P-frames arriving late, which blocks decoding. One workaround could involve treating each GOP as independent to avoid inter-dependencies. The RX needs to buffer and decode based on this approach, despite out-of-order transport.
>
> **Proposing solutions for network delays in video encoding**
>
> The idea is to move away from real-time processing and switch to chunk-based encoding with lower-res fallback layers. Prioritize reference frames with scheduled deadlines to reduce congestion caused by simultaneous bursts. A staggered, importance-based transmission schedule could be helpful, while coding with layered anchors might avoid some deadline misses.
>
> **Redesigning video stream architecture for better redundancy**
>
> I’m brainstorming a potential solution to handle bottlenecks by creating two streams: a primary high-quality AI-driven DCVC-RT stream, which can be scheduled non-real-time, and a low-bitrate "rescue" stream, using common codecs like H.264 or AV1, for fast fallback in case of congestion.
>
> **Optimizing NPU usage for inference bottleneck**
>
> To handle the inference bottleneck, I should carefully manage NPU core usage, avoiding excessive parallel GOPs that overload memory bandwidth. A wavefront pipeline at the frame level, with thread affinity, could help optimize the workload. Also, I need to think about pre-decoding anchors for smoother playback after receiving full data.
>
> Thought for 56s

我先把問題拆成兩條主線：一條是「算不動」導致必須離線式/批次式 buffer；另一條是「低吞吐擁塞下，reference frame 太晚到」導致 DPB/解碼鏈卡死。下面我會優先找能救專案的工程 workaround，而不是只講理想架構。

我先抓到一個關鍵矛盾：你現在的 6-thread/6-GoP parallel 會把「每個 GoP 的 first frame / anchor」集中在同一時間產生，這在低 tput 下反而製造 reference burst，讓最重要的大封包最容易排隊延遲。這不是單純 AM/RLC 保護能解的，因為問題是 deadline miss，不只是 packet loss。

你這個專案**還有救**，但我會建議立刻停止把問題定義成「buffer 不夠大」或「AM 保護不夠」。真正問題是：

> **你現在用 buffer 解 inference latency，但同時把 reference frame 變成低吞吐網路下的 blocking dependency。**  
> 一旦 I / LTR 太晚到，後面 non-reference P frame 全部變成「已收到但不能用」的垃圾等待。

DCVC-RT 本身雖然宣稱在 GPU 上可達 real-time，但它的論文也明講 NVC 的實際速度瓶頸不只 MACs，而是 memory I/O、function call、hardware communication 等 operational complexity；這在 UE phone NPU 上會更嚴重。([arXiv](https://arxiv.org/html/2502.20762v1)) 另外，loss-resilient NVC 研究也指出 real-time video 裡 retransmission/late packet 會造成 stall，因此不能只靠 retransmit；比較好的方向是 FEC、partial decode、state sync、loss-aware training。([arXiv](https://arxiv.org/html/2305.12333v4))

---

## 先講結論：你現在的 6-GoP parallel 架構要改

你現在大概是這樣：

```text
TX inference order:
GOP0-f0, GOP1-f0, GOP2-f0, GOP3-f0, GOP4-f0, GOP5-f0
GOP0-f1, GOP1-f1, GOP2-f1, GOP3-f1, GOP4-f1, GOP5-f1
...

Network sees:
[I0][I15][I30][I45][I60][I75]  ← 一堆巨大 anchor burst
[P1][P16][P31]...
```

這對 inference 可能有幫助，但對 low-throughput network 是災難。因為你把最重要、最大、最不能晚到的東西集中送出。

應該改成：

```text
Inference 可以 parallel
Transmission 不可以照 parallel 完成順序送

TX scheduler should send by:
1. decode deadline
2. reference importance
3. base-layer first
4. enhancement later or drop
```

也就是：

```text
Network order should be more like:

GOP0 I_base
GOP0 ref_base
GOP1 I_base early
GOP0 non-ref P
GOP0 enhancement if bandwidth remains
GOP1 ref_base
GOP2 I_base early
...
```

---

# 方案 1：I / LTR 不要再是一包完整大 frame，要拆成「可準時到的 base anchor」

你現在最大的死點是：

```text
I frame / LTR 太大
↓
AM 雖然保證可靠
↓
但不能保證 deadline
↓
reference frame 晚到
↓
RX DPB 無法更新
↓
後面 P frame 都 blocked
```

所以 I / LTR 要改成兩層：

```text
I / LTR frame
├── Anchor Base Layer：小、一定要準時到、可獨立形成 reference
└── Enhancement Layer：大、有到就變好、沒到就丟
```

重點是：**後面的 P frame 必須以 Anchor Base Layer 的 decoded result 當 reference 編碼**，不能用 full-quality I frame 當 reference，否則 TX/RX DPB 會不一致。

也就是 TX 要這樣做 closed-loop encoding：

```text
TX:
encode I_base
decode I_base locally
use decoded I_base as reference for following P frames
send I_enhancement only for display quality, not for reference state
```

RX：

```text
RX:
只要 I_base 到了，就可以開始 decode 後面 P
I_enhancement 如果晚到：
    可以拿來 improve display
    但不要 retroactively 改 DPB reference
```

這點非常重要。否則你會遇到：

```text
TX reference = high quality I
RX reference = low quality / incomplete I
↓
P frame residual 完全對不上
↓
DPB drift
↓
後面一路雪崩
```

---

# 方案 2：建立「reference-only stream」和「display-enhancement stream」

我建議把 bitstream 語意改成這樣：

```text
Class A: Reference base stream
- I_base
- LTR_base
- z/header/hyperprior
- minimum y latent needed for stable decode
- deadline critical
- small size
- AM / FEC / highest priority

Class B: Reference refinement stream
- improves LTR quality
- only usable at next sync point
- medium priority

Class C: Non-reference display P frame
- can be late-dropped
- no AM
- no blocking

Class D: Enhancement / details
- only send if bandwidth remains
- late packet drop
```

視覺化：

```text
                must arrive before decode deadline
                         │
                         ▼
┌────────────────────────────────────────────┐
│ Class A: I_base / LTR_base / z / headers   │  ← protect hard
└────────────────────────────────────────────┘
┌────────────────────────────────────────────┐
│ Class B: ref enhancement                   │  ← protect lightly
└────────────────────────────────────────────┘
┌────────────────────────────────────────────┐
│ Class C: non-ref P                         │  ← drop if late
└────────────────────────────────────────────┘
┌────────────────────────────────────────────┐
│ Class D: visual enhancement                │  ← best effort
└────────────────────────────────────────────┘
```

你現在的錯誤是把「I/LTR 整包 frame」當 Class A。這會導致 Class A 太大，低 tput 下根本不可能準時到。**Class A 必須變小，而不是只是更可靠。**

---

# 方案 3：不要讓 AM 造成 head-of-line blocking

在低 throughput 場景，AM 對大 I frame 有時候反而是毒藥：

```text
large I frame on AM
↓
retransmission / queueing
↓
late but eventually arrives
↓
video stall
```

你要改成 deadline-aware：

```text
if packet cannot arrive before decode deadline:
    do not retransmit
    do not keep blocking queue
    drop enhancement
    fallback to base anchor
```

建議：

```text
I_base / LTR_base:
    AM or strong FEC

I_enhancement:
    UM + optional FEC
    late drop

non-reference P:
    UM
    late drop

visual enhancement:
    UM
    no retransmit
```

AM 只保護「小而關鍵」的東西，不保護整張大 I frame。

---

# 方案 4：TX 需要一個 decode-deadline scheduler，不是 FIFO scheduler

你現在應該不要「誰 inference 完就送誰」。

每個 packet 都應該有：

```text
packet = {
    frame_id,
    gop_id,
    layer_type,     // base / enhancement
    ref_type,       // I / LTR / ref-P / non-ref-P
    size_bits,
    decode_deadline,
    importance,
    dependency_list
}
```

排程邏輯：

```text
score(packet) =
    importance_weight / remaining_time_to_deadline
```

更直接一點：

```pseudo
for each scheduling tick:
    estimate_available_bits = tput_estimate * scheduling_window

    send all Class A packets by earliest-decode-deadline first

    if Class A cannot fit before deadline:
        lower QP / lower resolution / send smaller I_base
        drop enhancement immediately

    then send Class B

    then Class C only if it will arrive before display deadline

    Class D only if bandwidth has slack
```

簡圖：

```text
Current:
TX completion order → network FIFO → RX waits

Proposed:
TX completion order → dependency/deadline scheduler → RX can always decode base timeline
```

---

# 方案 5：把 future GOP anchor 提前送，但只送 base，不要送 full I

你現在其實有一個優勢：因為你 parallel inference，TX 很早就知道 future GOP 的 first frame。

不要浪費這個優勢去 burst full I frames。應該這樣：

```text
At t = 0:
send GOP0 I_base
send GOP1 I_base early
maybe send GOP2 I_base early if budget allows
do NOT send GOP0/GOP1/GOP2 full I enhancement yet
```

時間線：

```text
playback buffer = 1.5s
GOP = 15 frames @ 30fps = 0.5s

Before playback starts, RX should already have:
GOP0 I_base
GOP1 I_base
GOP2 I_base
at least some ref_base packets
```

這樣 RX 播放時不會等大 I frame。

---

# 方案 6：I/LTR packetization 要能 partial decode

DCVC-RT 如果你的 bitstream 是：

```text
z bitstream + y bitstream
y split into 12 tiles
```

那你要做重要度分層：

```text
Highest priority:
- frame header
- qp / shape / entropy metadata
- z bitstream
- tile manifest
- base latent subset

Medium:
- important y tiles
- low-frequency / large-energy latent channels
- reference frame center ROI

Low:
- enhancement latent channels
- non-reference detail
```

你應該避免：

```text
one RANS stream per whole frame
```

因為缺一段就整張不能 decode。

改成：

```text
independent RANS chunks:
I_base:
    z_base chunk
    y_base tile 0
    y_base tile 1
    ...
I_enh:
    y_enh tile 0
    y_enh tile 1
    ...
```

RX 如果缺 tile：

```pseudo
if tile missing:
    fill latent with zero / learned prior mean
    pass erasure mask to decoder
    mark this area as unreliable reference
```

如果你現在模型沒有 erasure mask input，短期 workaround 是：

```text
missing latent → zero fill / mean fill
decoded frame → 不作為 high-confidence reference
```

中期要 retrain：

```text
train decoder with random latent erasure
train with missing-tile mask
train with incomplete reference frame
```

GRACE 類型的研究就是這個方向：不是只在 decoder 端 conceal，而是 encoder/decoder joint training 去適應 packet loss；它們也特別處理 reference state mismatch 問題。([arXiv](https://arxiv.org/html/2305.12333v4))

---

# 方案 7：維持兩個 DPB：Base DPB 和 Display DPB

這是我覺得最能救你專案的架構。

```text
Base DPB:
- 只由準時收到的 I_base / LTR_base / ref_base 更新
- TX/RX 必須完全一致
- 所有未來 P frame 都 reference 這個 DPB

Display DPB:
- 可以使用 enhancement
- 可以比較漂亮
- 但不能影響未來 reference
```

圖：

```text
                 ┌──────────────────────────┐
received base →   │ Base DPB                 │ → used for future prediction
                 │ deterministic, synced     │
                 └──────────────────────────┘

                 ┌──────────────────────────┐
received enh  →   │ Display DPB              │ → used only for screen output
                 │ prettier but non-critical │
                 └──────────────────────────┘
```

這樣就算 enhancement 晚到，也不會污染 reference chain。

---

# 方案 8：如果 reference 真的來不及，要允許「decode 不漂亮，但不能 stall」

目前你的 RX 可能是：

```pseudo
if reference missing:
    wait
```

這會讓專案直接死。

要改成：

```pseudo
if I_base/LTR_base missing before deadline:
    use previous confirmed LTR
    or use low-res fallback frame
    or hold last frame
    or motion-interpolate
    but never block playback
```

策略：

```text
Missing non-ref P:
    drop

Missing display enhancement:
    drop

Missing LTR enhancement:
    ignore

Missing LTR_base:
    use previous LTR_base
    force next mini-sync

Missing I_base:
    fallback to low-res classical stream or placeholder base image
```

這裡我會很務實地建議：**加一條 ultra-low-bitrate fallback stream**。

例如：

```text
Fallback stream:
- 160p / 240p / 360p
- H.264 / AV1 / HEVC very low bitrate
- only for guaranteed continuous playback
- AI DCVC-RT stream acts as enhancement / main quality stream
```

這不會讓 AI codec 失去價值，反而能讓 demo 活下來：

```text
bad network:
    fallback stream keeps playback alive

good enough network:
    AI stream improves quality

reference late:
    fallback frame becomes temporary display
```

---

# 方案 9：不要每 15 frame 都做大 I；改成「small sync + gradual refresh」

GoP=15 對低吞吐不一定好，因為每 0.5 秒就有一次大 anchor pressure。

你可以改成：

```text
Longer GOP
+ smaller periodic LTR_base
+ gradual intra refresh
```

例如：

```text
Instead of:

I -------- P P P P P P P P P P P P P P
I -------- P P P P P P P P P P P P P P

Use:

I_base --- P P P rP P P rP P P rP P P
          ↑     ↑     ↑
          small reference refresh
```

或 tile-based refresh：

```text
Frame t:     refresh tile 0,1
Frame t+1:   refresh tile 2,3
Frame t+2:   refresh tile 4,5
...
```

這會把大 I frame 的 network burst 攤平。

---

# 方案 10：inference 端不要盲目開 6 threads

4-core NPU 上開 6 thread 很可能不是加速，而是讓：

```text
NPU context switch
memory bandwidth contention
RANS/CPU/NPU sync overhead
tensor copy overhead
thermal throttling
```

DCVC-RT 論文本來就指出 operational complexity 是 NVC real-time 的核心瓶頸，不只是算力。([arXiv](https://arxiv.org/html/2502.20762v1))

建議你量測：

```text
per frame:
1. NPU inference time
2. CPU RANS decode time
3. tensor copy CPU <-> NPU
4. YUV/RGB conversion
5. rendering
6. thread waiting time
7. memory bandwidth
8. NPU utilization
9. thermal throttling after 3s / 5s / 10s
```

然後嘗試：

```text
6 threads → 4 threads → 3 threads → 2 threads
```

很多手機 NPU 上，**3 或 4 threads 可能比 6 threads 更快、更穩**。

更好的 pipeline：

```text
Thread A: network receive + depacketize
Thread B: entropy decode / RANS
Thread C: NPU inference queue
Thread D: render / display
```

而不是：

```text
6 independent GOP workers all fighting for NPU
```

---

# 我建議你立刻改成這個架構

```text
                ┌───────────────────────────────┐
                │ 6-GoP parallel inference        │
                │ allowed, but not FIFO sending   │
                └───────────────┬───────────────┘
                                │
                                ▼
                ┌───────────────────────────────┐
                │ Frame / packet classifier      │
                │ A: I_base / LTR_base / z       │
                │ B: ref enhancement             │
                │ C: non-ref P                   │
                │ D: display enhancement          │
                └───────────────┬───────────────┘
                                │
                                ▼
                ┌───────────────────────────────┐
                │ Deadline-aware TX scheduler    │
                │ EDF + importance + tput budget │
                └───────────────┬───────────────┘
                                │
                                ▼
                ┌───────────────────────────────┐
                │ UEP transport                  │
                │ A: AM/FEC                      │
                │ B/C/D: UM + late drop          │
                └───────────────┬───────────────┘
                                │
                                ▼
┌──────────────────────────────────────────────────────────┐
│ RX                                                       │
│                                                          │
│  Base DPB       ← only synced base references             │
│  Display DPB    ← enhancement allowed, not for reference  │
│                                                          │
│  Missing enhancement → drop                              │
│  Missing non-ref P   → drop/interpolate                  │
│  Missing LTR_base    → use previous LTR / fallback        │
│  Missing I_base      → low-res fallback stream            │
└──────────────────────────────────────────────────────────┘
```

---

# 最小可行救援版

你如果時間很趕，我會照這個順序做。

## Step 1：先不要送 full I/LTR，先做 I_base / LTR_base

先粗暴一點也可以：

```text
I_base:
- lower resolution
- higher QP
- fewer latent channels
- lower-quality image codec output
```

然後 P frame 都用這個 low-quality decoded anchor 當 reference。

這一步最重要，因為它能解除「I frame 太大導致整條 decode chain 卡死」。

---

## Step 2：TX scheduler 改成 deadline + importance

不要 FIFO。

```pseudo
priority:
    I_base / LTR_base / z/header
    > ref-P base
    > non-ref P
    > enhancement
```

如果估計 I_base 也來不及：

```pseudo
reduce anchor size immediately
do not wait for AM rescue
```

---

## Step 3：RX 不准因為 non-ref 或 enhancement stall

```pseudo
if non_ref_P late:
    drop

if enhancement late:
    drop

if ref enhancement late:
    ignore until next sync

if base ref late:
    fallback
```

播放要維持 timeline，而不是追求所有 frame 都 decode。

---

## Step 4：加 fallback stream

這是 demo 保命。

```text
fallback low bitrate stream:
- always decodable
- very ugly也沒關係
- 只負責不黑屏、不 stall
```

AI DCVC-RT stream 再把畫質補上去。

---

# 你專案現在最可能失敗的點

不是 AI codec 沒價值，而是目前架構把三件事綁死：

```text
reference correctness
display quality
network reliability
```

你要把它們拆開：

```text
reference correctness:
    small, deterministic, deadline-protected

display quality:
    best effort, can be late, can drop

network reliability:
    only protect tiny critical base, not full frame
```

一句話版本：

> **不要再保護整張 I/LTR。只保護一個小到保證準時到的 reference base。其他全部變成 enhancement，可以晚到、可以丟、不能阻塞。**

---

**Sources:**

- [Towards Practical Real-Time Neural Video Compression](https://arxiv.org/html/2502.20762v1)

## Prompt:
2026/4/25 上午9:11:29

我少給了一些context 請幫我重新評估
RX不能回nack ack，所以我們是GoP=15 加上 periodic anchor/key P frame subGoP=5
I A PPPP A PPPP ... I A PPPP,   A reference I或上一張A, P reference A
這樣只要I,A能送到(被保護)就能確保decode鍊不會unsync between Rx Tx
Tx 端I A 一旦確定要送多少，Rx端一定要完整收到並完整使用，沒辦法分什麼base layer + enhance layer...

## Response:
2026/4/25 上午9:11:31

> **Searching for niche technical papers and references**
>
> [Towards Practical Real-Time Neural Video Compression](https://arxiv.org/abs/2502.20762)
> [Packet Scheduling for Video Streaming over Wireless with ...](https://www.ee.nthu.edu.tw/cwlin/pub/mmsp06wifi.pdf)
> [LDMP-FEC: A Real-Time Low-Latency Scheduling ...](https://www.mdpi.com/2079-9292/14/3/563)
> [Towards Practical Real-Time Neural Video Compression](https://openaccess.thecvf.com/content/CVPR2025/papers/Jia_Towards_Practical_Real-Time_Neural_Video_Compression_CVPR_2025_paper.pdf)
> [An enhanced algorithm for improving real-time video ... - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8809212/)
> [Advances in Neural Video Compression: A Review and ...](https://www.preprints.org/manuscript/202604.0035)
> [Loss-Resilient Real-Time Video through Neural Codecs](https://www.usenix.org/system/files/nsdi24-cheng.pdf)
> [DCVC-RT : Towards Practical Real-Time Neural Video ...](https://dcvccodec.github.io/)
> [microsoft/DCVC: Deep Contextual Video Compression](https://github.com/microsoft/dcvc)
> [GRACE: loss-resilient real-time video through neural codecs](https://dl.acm.org/doi/10.5555/3691825.3691854)
> [Prediction-based Loss Recovery for Frame-level Streaming ...](https://wshnt.kuas.edu.tw/MyPapers/Prediction-based%20Loss%20Recovery%20for%20Frame-level%20Streaming%20Video.pdf)
> [Grace++: Loss-Resilient Real-Time Video Communication ...](https://scispace.com/pdf/grace-loss-resilient-real-time-video-communication-under-1xnavz6c.pdf)
> [Streaming High-Definition Real-Time Video to Mobile Devices ...](https://dr.ntu.edu.sg/bitstreams/2ddfa83b-d6f6-49fa-9ef1-17314180f187/download)
> [Evaluating DCVC-RT: A Real-Time Neural Video Codec ...](https://streaminglearningcenter.com/articles/evaluating-dcvc-rt-a-real-time-neural-video-codec-that-delivers-on-speed-and-compression.html)
>
> **Structuring response for crisis and proposal**
>
> The user seems in crisis, so I need to focus on clarity and structure. I'll start with a reassessment, suggesting the architecture is strong, with A functioning as a mini IDR. The focus should be on deadline and backlog issues. I’ll propose alternatives for admission control and bitrate management based on constraints.
>
> **Proposing video encoding adjustments**
>
> I’m considering adjustments around video encoding. For starters, using a formula widget might not be necessary, but I could directly use a math block for clarity. I'll suggest separating queues and use preemptive scheduling to avoid delays. Staggering GoP schedules and implementing P debt management could also help optimize performance.
>
> **Considering dynamic A references in encoding**
>
> I’m thinking about dynamic A intervals and what happens if one is missing. If A references the previous one, losing it could stall the chain. Perhaps alternating between referencing A or I could help, but it could still break the chain if A_i is missing. I’ll need a robust schedule or two reference chains.
>
> **Considering A references and cyclic reset for robustness**
>
> I’m thinking about how A references I frames instead of previous A frames. If A is delayed, maybe I should use a low-res I frame instead, but I’d lose a base layer. Adding a "redundant anchor" with cyclic resets might help, or using A as a low-bit refresh. It feels tricky!
>
> **Optimization for video transmission under constraints**
>
> I’m thinking about optimizing transmission under constraints. For instance, adjusting size, frame rate, and bitrate can help meet deadlines. It's crucial to use conservative estimates for throughput with no ACK/NACK, and the leaky bucket approach for token control. I also wonder if pre-sending anchors could help with both files and live streaming.
>
> **Optimizing anchor transmission ahead of P frames**
>
> I’m thinking about preemptively sending future anchors before P frames, especially when dealing with low throughput. While this could cause poor initial quality, it ensures a stable decode chain. Sending all anchors first could prevent discovery stalls, but if the I/A size is too large, it might block P frames. Still, it's better than stalling.
>
> Thought for 58s

收到，這個 constraint 會大幅改變建議：既然 I/A 必須完整收到、完整使用，而且 RX 不能 NACK/ACK，那核心就不是 layering，而是「如何讓 I/A 在 deadline 前可保證到、且不要被 P/多 GoP burst 擠爆」。我會重新按這個不可分層的前提來設計。

重新評估後，我認為你目前的 I/A/P reference 設計其實是正確方向：A 類似 mini-IDR / periodic anchor，P 不更新 reference，所以 P 掉了不會造成 TX/RX state drift。現在要救的是「I/A deadline admission control」跟「P 必須可犧牲」，不是再去設計 base/enhancement。

你補的 context 很關鍵。重新評估後，我會把前一版的 **base/enhancement layering 建議收回**。在你這個設計裡：

```text
I A P P P P A P P P P A P P P P ...
```

而且：

```text
A reference I 或上一張 A
P reference 最近的 A
P 不更新 reference state
RX 不能 NACK / ACK
I/A 一旦決定要送多少，RX 必須完整收到、完整使用
```

那真正問題變成：

> **I/A 是不可犧牲的 reference backbone。P 是 display-only。  
> 所以低吞吐時，所有系統設計都要圍繞「保證 I/A 在 deadline 前到」；P 必須被犧牲。**

你現在最危險的不是 DPB unsync，而是：

```text
I/A 太晚到
↓
A-chain 無法建立
↓
P 雖然到了，但沒有 reference
↓
RX decode buffer 和 NPU schedule 全部卡住
```

---

# 先給最重要結論

你現在要改成這個原則：

```text
I / A：mission-critical，不准 late
P：opportunistic，有空才送，有空才 decode
```

而不是：

```text
I/A/P 都盡量送完
```

也不是：

```text
AM 保護 I/A 就好
```

因為 **AM 只能增加可靠性，不能保證 deadline**。在 real-time video 裡，高 latency 網路下 retransmission 很容易讓 frame 變成「最後有到，但已經太晚」，這也是 loss-resilient neural codec 研究一直強調不能只靠 retransmission 的原因；像 GRACE 就是從「retransmission 不適合 strict latency」出發，改用 loss-aware neural codec / FEC / concealment 類方向。([arXiv](https://arxiv.org/abs/2305.12333?utm_source=chatgpt.com))

---

# 你的系統現在應該長這樣

```text
TX inference output
    │
    ▼
┌─────────────────────┐
│ Frame classifier     │
│ I/A = critical       │
│ P   = disposable     │
└─────────┬───────────┘
          ▼
┌────────────────────────────┐
│ Deadline-aware scheduler   │
│ 1. reserve bandwidth for I/A│
│ 2. send I/A first           │
│ 3. send P only if safe      │
└─────────┬──────────────────┘
          ▼
Network
          ▼
┌────────────────────────────┐
│ RX reference decode lane   │
│ I/A decode first            │
│ P decode only if time left  │
└────────────────────────────┘
```

你現在的 6 GoP parallel inference 可以保留，但**送出順序不能照 inference 完成順序**。

---

# 問題 1：6 GoP parallel 會製造 anchor burst

你現在的 TX 很可能是這樣：

```text
GOP0 I
GOP1 I
GOP2 I
GOP3 I
GOP4 I
GOP5 I
GOP0 A5
GOP1 A5
GOP2 A5
...
```

這會讓網路看到：

```text
[I][I][I][I][I][I][A][A][A][A][A][A]...
```

在 low throughput 下，這是最糟的形狀。因為你把最大、最重要、最不能晚到的東西集中 burst 出去。

你應該改成：

```text
Inference 可以 parallel
Transmission 必須 virtual playback order + deadline order
```

也就是：

```text
TX completion order ≠ TX sending order
```

送出順序應該接近：

```text
GOP0 I
GOP0 A5
GOP0 A10
GOP1 I
GOP1 A5
GOP1 A10
GOP2 I
...
```

或者更激進一點：

```text
先送未來 1~2 秒內所有 I/A
再送這段時間內的 P
```

---

# 問題 2：你需要一個 anchor admission control

因為你說 I/A 一旦決定要送多少，就必須完整收到、完整使用。那 TX 在決定 I/A bitrate 前，必須先問一個問題：

> **這張 I/A 在最壞 throughput 下，能不能在 deadline 前完整送達？**

如果不能，就不應該產生這麼大的 I/A。

這不是 scheduler 能救的，是 feasibility 問題。

你可以用這個硬條件：

```text
For any playback window T:

sum(bits of I/A whose deadline ≤ T)
    ≤ conservative_throughput × available_time_before_T
```

比較直覺地說：

```text
在某個時間點前必須收到的所有 I/A bits
不能超過這段時間內低估 throughput 能送的 bits
```

例如：

```text
startup buffer = 1.5 s
fps = 30
subGoP = 5 frames = 166.7 ms

A5 的 deadline 大約是 playback_start + 166 ms - decode_time - guard
A10 的 deadline 大約是 playback_start + 333 ms - decode_time - guard
下一個 I 的 deadline 大約是 playback_start + 500 ms - decode_time - guard
```

如果你的 I/A 加起來在這些 deadline 前送不完，那結論很殘酷：

```text
不是 buffer 不夠
不是 AM 不夠
不是 thread 不夠
而是 anchor bitrate 本身不可行
```

這時候只能做三件事：

```text
1. 降 I/A bitrate
2. 增加 startup delay
3. 降低 fps / resolution / anchor frequency
```

---

# 問題 3：A 不能分 base/enhance，但 A 可以變小

你說沒辦法分 base layer / enhancement layer，這點我接受。

但這不代表 A 一定要很大。

你可以做的是：

```text
A 必須完整收到
但 A 可以用比較低品質編碼
```

也就是：

```text
A is complete, but lower bitrate.
```

例如：

```text
I/A：
- 更高 QP
- 更低 latent rate
- 更低解析度
- 更 aggressive rate-control
- 更少 channel / smaller model mode
```

P 可以補畫質，但 P 不能決定 reference correctness。

你的 reference backbone 應該先活下來：

```text
I/A 很醜，但準時
P 有到就漂亮
P 沒到就跳過
```

而不是：

```text
I/A 很漂亮，但晚到
整條 decode chain 卡死
```

DCVC-RT 本身的實用化方向也包含 rate-control / integerization / operational cost reduction，而且它的論文特別指出實際速度瓶頸不只算力，memory I/O、function calls、hardware communication 這類 operational cost 也會主導 real-time 表現；所以手機 NPU 上光靠多 thread 不一定會改善。([arXiv](https://arxiv.org/abs/2502.20762?utm_source=chatgpt.com))

---

# 最重要的 TX scheduler 改法

你需要把所有 packet 分成兩類就好：

```text
Class R: Reference-critical
- I
- A
- frame header
- entropy metadata
- anything required to fully decode I/A

Class D: Display-only
- P
```

然後 scheduler 原則：

```pseudo
while sending:
    update conservative throughput estimate

    if any I/A is not guaranteed to meet deadline:
        stop sending P immediately
        reserve all bandwidth for I/A

    else:
        send earliest-deadline I/A first
        then send P by display deadline
```

更明確：

```pseudo
for each packet candidate:

    if packet belongs to I/A:
        send by earliest deadline first

    if packet belongs to P:
        only send if all future I/A in lookahead window are safe
        otherwise drop or delay P
```

這裡的 lookahead window 至少要覆蓋：

```text
startup buffer + 1 GOP
```

如果你的 buffer 是 1.5 秒、GOP=0.5 秒，那至少看 2 秒內的 I/A 是否安全。

---

# P frame 要變成「可丟棄」

因為你的 P 只 reference A，不更新 reference，所以這是很大的優勢。

P 的策略應該是：

```text
P arrived on time:
    decode and display

P late:
    drop

P missing:
    repeat previous frame / interpolate / display A-held frame

P would hurt future I/A delivery:
    do not send
```

也就是：

```text
P 永遠不能跟 I/A 搶 deadline bandwidth
```

你應該接受低 throughput 時畫面變成：

```text
I A _ _ _ _ A _ _ _ _ A _ _ _ _
```

而不是 stall。

顯示上可以做：

```text
missing P:
    hold last frame
    optical-flow interpolation
    frame blending
    simple motion extrapolation
```

這比卡住好很多。

---

# RX 端也要改：先 decode I/A，再 decode P

因為你 RX NPU 也來不及，所以 RX 不能照 display order 傻傻 decode：

```text
I, P1, P2, P3, P4, A5, P6...
```

你應該有兩條 decode priority：

```text
Priority 1:
    I/A decode chain

Priority 2:
    P display frames
```

也就是 RX 收到資料後：

```pseudo
if I/A complete:
    decode I/A immediately
    update reference state

if P complete:
    decode only if:
        its reference A is ready
        and display deadline still valid
        and no upcoming I/A decode is endangered
```

視覺化：

```text
RX NPU queue:

Current wrong:
[I][P][P][P][P][A][P][P][P][P][A]

Better:
[I][A][A][next I][next A]  ← reference lane first
[P][P][P][P]               ← display lane if time remains
```

這點很重要。因為 P 不影響 reference，所以 RX 應該先把未來 A-chain decode 起來，確保播放不會斷。

---

# 你可以做 rolling anchor prefetch

因為影片最多 10 秒，而且 TX 端會 parallel inference，所以你其實有 lookahead。

建議改成：

```text
低 throughput mode:

1. 先送接下來 1~2 秒內的 I/A
2. 確認 I/A byte queue 在 deadline 前可清空
3. 剩餘 bandwidth 才送 P
```

也就是：

```text
t = 0:
send GOP0 I, A5, A10
send GOP1 I, A5, A10
maybe GOP2 I, A5, A10
then send P frames if safe
```

不是：

```text
GOP0 I + P
GOP1 I + P
GOP2 I + P
```

因為 P 不能救 reference chain。

---

# 對 subGoP=5 的重新評估

subGoP=5 是合理的，因為它把 error propagation 限制在 5 frames。

但在低 throughput 下，subGoP=5 也可能太密，因為每 5 frames 就有一張 A，anchor overhead 很高。

你應該把 subGoP 做成 adaptive：

```text
good throughput:
    subGoP = 5

medium throughput:
    subGoP = 10

bad throughput:
    subGoP = 15 or anchor-only mode

very bad throughput:
    only I/A, drop most P
```

注意這裡不是為了防止 drift，而是為了降低不可犧牲的 anchor bitrate。

簡單說：

```text
subGoP 越短：
    recovery 更快
    但 I/A overhead 更高

subGoP 越長：
    I/A overhead 更低
    但 P miss 時畫面更容易卡成 hold
```

你的 bottleneck 如果是 I/A 太晚到，那應該優先試：

```text
subGoP=5 → subGoP=10
```

而不是盲目增加 buffer。

---

# A-chain 還有一個隱藏風險

你說：

```text
A reference I 或上一張 A
```

如果 A 是：

```text
A5 references I
A10 references A5
A15 references A10
...
```

那只要 A5 late，A10 即使到了也不能 decode。

這會形成：

```text
single serial anchor chain
```

風險是：

```text
一張 A late
↓
後面所有 A 都被 block
```

比較安全的做法是限制 A dependency depth。

例如：

```text
A5  references I
A10 references A5
A15 references I or independent refresh
A20 references A15
A25 references A20
A30 references I or independent refresh
```

也就是每隔幾個 A 做一次 chain reset。

視覺化：

```text
Less safe:
I → A5 → A10 → A15 → A20 → A25

Safer:
I → A5 → A10
I → A15 → A20
I → A25 → A30
```

缺點是 reset A 會比較大；但好處是某張 A late 不會毀掉整個 10 秒。

如果你真的不能讓 A reference I，至少要做：

```text
anchor dependency depth limit
```

例如最多讓 A-chain 連 2~3 個 anchor，不要一路串到底。

---

# AM 不一定是最好的保護方式

你現在用 AM 保護 I/A，但如果 low throughput + queueing，AM 可能讓 I/A 最後有到，卻過 deadline。

對 I/A，建議比較：

```text
方案 A:
RLC AM

方案 B:
UM + application-level FEC

方案 C:
AM for tiny headers / metadata
UM + FEC for I/A payload
```

因為你沒有 RX NACK/ACK，所以對 deadline-critical I/A，更適合的是：

```text
proactive redundancy
```

例如：

```text
I/A split into k chunks
add r parity chunks
RX receives any k of k+r chunks → reconstruct full I/A
```

這樣仍然滿足你的 constraint：

```text
RX 最後使用的是完整 I/A
不是 partial I/A
不是 base/enhance
```

差別只是 transport 層用 FEC 幫你湊完整 I/A。

簡圖：

```text
I/A payload:
[D1][D2][D3][D4][D5][D6]

Add FEC:
[P1][P2]

RX receives any 6 of 8:
[D1][D2][D4][D5][D6][P1]
→ recover full I/A
```

這比等 retransmission 更適合 no-feedback / low-latency 場景。

---

# 最小可行修改版

如果專案時間很急，我會照這個順序改。

## 1. 做 I/A feasibility checker

每次 encode I/A 前先估：

```text
Can this I/A arrive before deadline under conservative throughput?
```

如果不能：

```text
increase QP
reduce resolution
reduce latent rate
change model mode
or increase startup delay
```

不要 encode 出一張根本送不到的 A。

---

## 2. TX 改成 reference-first scheduler

送出順序：

```text
I/A first
P second
```

而且 P 需要通過檢查：

```pseudo
if sending this P may cause future I/A deadline miss:
    drop this P
```

---

## 3. RX NPU queue 改成 reference-first decode

RX 不要 display-order decode。

改成：

```text
I/A decode priority > P decode priority
```

P 快過期就直接丟，不要浪費 NPU。

---

## 4. 加 anchor-only fallback mode

當 throughput 很低時，直接進入：

```text
I A ____ A ____ A ____
```

中間 P 不送或少送。

顯示端用：

```text
hold frame / interpolation
```

這樣至少不 stall。

---

## 5. 測 subGoP=5 / 10 / 15

你現在 subGoP=5 可能 reference 很穩，但 anchor overhead 太高。

請直接跑三組：

```text
GOP=15, subGoP=5
GOP=15, subGoP=10
GOP=30, subGoP=10 or 15
```

量：

```text
I/A deadline miss rate
P displayed ratio
stall duration
average PSNR/MS-SSIM/VMAF
NPU decode queue waiting time
```

你的第一目標不是最高畫質，而是：

```text
I/A deadline miss rate = 0
stall duration = 0
```

畫質第二。

---

# 我會把你的系統改成這樣

```text
TX side
────────────────────────────────────────────

6-GoP parallel inference
        │
        ▼
Frame output buffer
        │
        ▼
┌──────────────────────────────┐
│ Reference admission control  │
│ - I/A size check              │
│ - deadline check              │
│ - conservative tput check     │
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│ Deadline scheduler            │
│ 1. I/A                        │
│ 2. P only if safe              │
│ 3. drop P if anchor debt       │
└──────────────┬───────────────┘
               ▼
Network

RX side
────────────────────────────────────────────

Receive buffer
        │
        ▼
┌──────────────────────────────┐
│ I/A completeness checker      │
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│ NPU decode scheduler          │
│ 1. Decode I/A chain first      │
│ 2. Decode P only if useful     │
│ 3. Drop expired P              │
└──────────────┬───────────────┘
               ▼
Playback
```

---

# 一句話版本

你這版 constraint 下，正確解法不是 base/enhancement，而是：

> **把 I/A 當成不可失敗的 reference backbone：在 encode 前先保證它送得完；在 transmission 時讓它永遠優先；在 RX NPU 上也永遠先 decode 它。P frame 全部變成 opportunistic display frame，必要時直接丟。**

如果 I/A 本身在低 tput 下送不完，那任何 AM、buffer、multi-thread 都救不了；只能降低 I/A bitrate、拉長 startup buffer、降低 anchor frequency，或改用 FEC 讓完整 I/A 更早湊齊。

---

**Sources:**

- [GRACE: Loss-Resilient Real-Time Video through Neural Codecs](https://arxiv.org/abs/2305.12333?utm_source=chatgpt.com)



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)
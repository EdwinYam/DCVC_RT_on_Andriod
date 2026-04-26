# GRACE paper與repo分析

**User:** Anonymous  
**Created:** 4/26/2026 9:58:49  
**Updated:** 4/26/2026 10:01:01  
**Exported:** 4/26/2026 22:50:52  
**Link:** [https://chatgpt.com/c/69ed7148-42dc-83e8-b203-cd3001a6e1dc](https://chatgpt.com/c/69ed7148-42dc-83e8-b203-cd3001a6e1dc)  

## Prompt:
2026/4/26 上午9:58:48

https://uchi-jcl.github.io/grace.html
請研究grace這篇paper+repo

## Response:
2026/4/26 上午9:58:49

> **Browsing for research papers and related repositories**
>
> [Home | GRACE](https://uchi-jcl.github.io/grace.html)
>
> **Searching for open papers and GitHub repositories**
>
>
> **Clarifying the need for click separation**
>
> [[2305.12333] Grace: Loss-Resilient Real-Time Video through Neural Codecs](https://ar5iv.org/pdf/2305.12333.pdf)
> [GitHub - UChi-JCL/Grace · GitHub](https://github.com/UChi-JCL/Grace)
>
> **Searching for repository paper sections and code lines**
>
> [GitHub - UChi-JCL/Grace · GitHub](https://github.com/UChi-JCL/Grace)
>
> **Browsing for raw files and README access**
>
> [GitHub - UChi-JCL/Grace · GitHub](https://github.com/UChi-JCL/Grace)
>
> **Exploring training, masking, loss function, and more**
>
> [[2305.12333] Grace: Loss-Resilient Real-Time Video through Neural Codecs](https://ar5iv.org/pdf/2305.12333.pdf)
>
> **Considering how to handle arXiv paper request**
>
> I need to figure out if I'm supposed to take a screenshot for a PDF, but the source I clicked is HTML, not a PDF document. The user requested a paper, so I might have to open the direct PDF link first and then maybe capture the relevant pages with figures for analysis.
>
> **Opening and analyzing PDF from arXiv**
>
> [arxiv.org](https://arxiv.org/pdf/2305.12333)
>
> **Considering the need for a screenshot**
>
> I think I might need to capture a screenshot of something, but I’m not entirely sure why yet. I’ll just review what’s being asked and what content needs a screenshot before proceeding. It seems like it could be important for clarity or analysis, so I’ll be mindful of that.
>
> **Requesting screenshot**
>
>
> **Inspecting code files and exploring GitHub**
>
> I might need to open raw code files, and GitHub could be a good place for that. It seems like using an API could be useful, but maybe it’s easier to browse public repos directly through the web. I’m considering opening specific files like README, index, or modules like grace-gpu to inspect the code.
>
> **Exploring GitHub code via raw URLs and API**
>
> [raw.githubusercontent.com](https://raw.githubusercontent.com/UChi-JCL/Grace/master/README.md)
>
> **Considering options for code analysis**
>
> It looks like the raw web content is squashed into a few lines because of missing newlines. I’m thinking about downloading the repo, possibly using a container to clone it with Git. I wonder if the internet access in the container will work for that—I'll need the code for analysis.
>
> **Cloning Git repository using container**
>
>
> **Exploring options for inspecting files**
>
> It seems like the container doesn’t have internet access, which limits some options. I can use the web to open specific files, though. GitHub has a file list, and I’m thinking about using its API or directly opening the raw files to inspect key ones like `grace_gpu_interface.py` and `net.py`. Maybe clicking through folders could help.
>
> **Inspecting GitHub repository files through raw access**
>
> [raw.githubusercontent.com](https://raw.githubusercontent.com/UChi-JCL/Grace/master/grace/grace_gpu_interface.py)
>
> **Clarifying citation needs and repo inspection**
>
> I’m considering whether I need more precise citations from code lines, especially since the API returns content in a single line. It might be better to use PDF citations with specific line ranges, especially for implementation details. I also want to check if the repo supports real streaming protocols or just simulations. There’s also the issue of citing factual data with web sources for accuracy.
>
> **Considering code citation and inspection needs**
>
> I’ve noticed that the README includes scripts, but the code seems to only test things rather than having real network/WebRTC integration. I’m thinking I might need to cite specific code lines, such as `run_one_file`. I also want to check for I-frame patch details in the paper appendix to sync things better.
>
> **Citing code lines and papers for web and repo**
>
> [arxiv.org](https://arxiv.org/pdf/2305.12333)
>
> **Structuring response on DCVC-RT issue**
>
> I’m thinking of breaking down the answer into concise sections, maybe in Chinese since the user asked "研究...". I'll summarize the problem, core design (like joint loss training, random masking, I-patch, etc.), repo mapping, and limitations. I'll also explain how concepts from GRACE might transfer to DCVC-RT despite some differences.
>
> Thought for 1m 27s

我會先讀 project page，追到 paper / code repo，再把它整理成「它解決什麼問題、核心方法、架構流程、可復現程度、和你 DCVC-RT / 6G token communication 可能怎麼連起來」。

下面是我對 **GRACE: Loss-Resilient Real-Time Video through Neural Codecs** 這篇 paper + repo 的整理。重點先講：**GRACE 不是單純在 decoder 做 concealment，也不是單純加 FEC；它是把「packet loss」變成 codec training objective 的一部分，讓 encoder 學會把資訊分散在 latent 裡，decoder 則學會從部分 latent 重建 frame。**

---

## 1. GRACE 想解的問題

Real-time video call / cloud gaming / XR 這種場景，buffer 只有幾十 ms，不能像 YouTube/Netflix 用長 buffer 或 TCP 重傳慢慢補。GRACE 將 packet loss 定義得很實際：**不只是真正 dropped packet，也包含「deadline 前沒到的 packet」**，所以即使網路層 loss 很低，某個 video frame 仍可能出現很高的 effective packet loss。([arXiv](https://arxiv.org/pdf/2305.12333))

傳統做法有兩類：

```text
           packet loss ↑

FEC:          撐到 redundancy 上限 → 超過後整個崩
Concealment:  decoder 猜 missing block → loss 越高越糊
GRACE:        codec 本身學會 partial latent recovery → graceful degradation
```

paper 的核心 claim 是：GRACE 在多種影片與 real network trace 上，比 FEC baseline 少 95% undecodable frames、少 90% stall duration；user study 中 MOS 比 baseline 高 38%。([arXiv](https://arxiv.org/pdf/2305.12333))

---

## 2. 核心方法：把 packet loss 放進 neural codec training

GRACE 基於 DVC-like neural video codec：  
P-frame 流程大致是：

```text
current frame + reference frame
        │
        ▼
motion estimation
        │
        ▼
MV encoder → quantized MV latent
        │
        ▼
motion compensation → predicted frame
        │
        ▼
residual = current - prediction
        │
        ▼
residual encoder → quantized residual latent
        │
        ▼
entropy coding / packetization
```

paper 說 GRACE 的 encoder / decoder 是 jointly trained；encoder 產生 coded tensor，decoder 從 tensor 重建 frame，傳統 NVC 假設 encoder output = decoder input，但 GRACE 在 training 時會對 encoder output 做 random masking，也就是隨機把一部分 latent element 歸零，用來模擬 packet loss。([ar5iv](https://ar5iv.org/pdf/2305.12333.pdf))

視覺化如下：

```text
普通 NVC training:

encoder latent:
[ a b c d e f g h i j k l ]
        │ no loss
        ▼
decoder input:
[ a b c d e f g h i j k l ]

GRACE training:

encoder latent:
[ a b c d e f g h i j k l ]
        │ random masking, e.g. 33% loss
        ▼
decoder input:
[ a 0 c d 0 f g h 0 j k l ]
        │
        ▼
decoder learns to reconstruct frame anyway
```

這個設計的意義是：  
**encoder 也知道未來可能會 loss，所以它會學會把同一個 pixel / residual / motion 的資訊分散到多個 latent elements，而不是集中在某個 tile 或某段 bitstream。**

這點跟傳統 decoder-side concealment 不一樣。傳統 concealment 是「encoder 不知道會被怎麼補」，decoder 只能猜；GRACE 是 encoder 和 decoder 一起學會「loss-aware representation」。paper 也說只 fine-tune decoder、不動 encoder，效果達不到完整 GRACE。([ar5iv](https://ar5iv.org/pdf/2305.12333.pdf))

---

## 3. Runtime packetization：把真實 packet loss 對齊 training masking

Training 時是 random zeroing latent elements；但 runtime 傳輸時是 packet loss。GRACE 為了讓兩者一致，用 **reversible randomized packetization**：

```text
latent tensor elements:
[0][1][2][3][4][5][6][7][8][9]...

不是連續切 packet：
packet 0 = [0,1,2,3]
packet 1 = [4,5,6,7]

而是 pseudo-random mapping：
packet 0 = [0,7,13,22,...]
packet 1 = [1,9,15,30,...]
packet 2 = [2,5,18,27,...]
```

如果 packet 1 掉了，decoder 就把所有 map 到 packet 1 的 latent element 設成 0。這樣 **x% packet loss ≈ x% latent random zeroing**，跟 training 時看到的 perturbation 一致。([ar5iv](https://ar5iv.org/pdf/2305.12333.pdf))

這對你之前 DCVC-RT tile loss 問題很關鍵：  
你現在如果 y_hat 被切成 tile，掉一個 tile 可能是某個 spatial / channel 區塊整片消失，後續 frame 會因 DPB drift 雪崩。GRACE 的 random interleaving 不是讓 loss 消失，而是把「局部集中毀滅」變成「全域稀疏退化」。

---

## 4. Entropy coding 的關鍵：independent packet 會有 distribution overhead

GRACE 每個 packet 要能 independent decode，所以每個 subtensor 都要能 entropy decode。問題是：每個 packet 若都帶自己的 symbol distribution，overhead 很大。

paper 的做法是把 encoder output channel regularize 成 zero-mean Laplace distribution。這樣每個 packet 只需要存每個 channel 的 variance，paper 說 distribution metadata 從 packet size 的約 40% 降到 5%。([ar5iv](https://ar5iv.org/pdf/2305.12333.pdf))

這點很值得你放進 DCVC-RT 思考：

```text
如果你把 y_hat / z_hat 切 packet：
    每包都要能 entropy decode
        ↓
    每包都可能需要 CDF / scale / hyperprior metadata
        ↓
    metadata overhead 可能爆炸
        ↓
    需要：
      1. shared CDF
      2. per-channel simple distribution
      3. group-level scale
      4. 或限制 packetization 方式
```

repo 裡 `GraceEntropyCoder` 確實是把 code 拆成 MV、residual、z，然後分別估算或用 torchac 做 entropy coding；`entropy_encode()` 會 reshape MV/residual，再用 residual prior decoder 產生 sigma 估 residual size。`grace_model.py`

---

## 5. DPB / reference drift：GRACE 需要 feedback resync

GRACE 不是完全無 feedback。它的 streaming protocol 假設：decoder 如果用 incomplete frame decode，會把 loss details 回報給 encoder。encoder 收到後，會用 decoder 實際收到的 packet subset，重新 decode 最近幾張 frame，讓 encoder reference frame 對齊 decoder reference frame。paper 稱為 **optimistic encoding with dynamic state resync**。([arXiv](https://arxiv.org/pdf/2305.12333))

流程如下：

```text
Frame 6 packet loss
        │
        ▼
RX 用 partial packets decode frame 6'
        │
        ▼
RX 繼續 decode 7', 8'，不 stall
        │
        ▼
RX 回報：frame 6 收到哪些 packets
        │
        ▼
TX 重新 decode frame 6' → 7' → 8'
        │
        ▼
TX 用對齊後的 8' 當 reference encode frame 9
```

這對你現在的條件非常重要：  
你前面說 **RX 不能 ACK/NACK**，所以 GRACE 的 dynamic state resync **不能直接套用**。GRACE 可以承受短期 out-of-sync，是因為稍後可以靠 feedback 修正 reference；你沒有 feedback，就必須靠 deterministic anchor / sub-GoP / forced reference policy 來避免 drift 無限擴散。

所以對你的系統：

```text
GRACE 原版：
loss happens → RX partial decode → RX feedback → TX resync reference

你的系統：
loss happens → RX partial decode → 沒 feedback
        ↓
只能靠：
  1. I / A anchor 必達
  2. P 永遠 reference 最近完整 A
  3. 不讓 loss-affected P 成為未來 reference
  4. 或 deterministic packet mask / erasure pattern 雙方可預知
```

---

## 6. I-frame burst 的解法：GRACE 用 rolling I-patch，而不是頻繁 full I-frame

GRACE 的 paper 裡有一段對你現在「I-frame 太肥造成 bursty traffic」很有參考價值。它不是頻繁送 full I-frame，而是在每個 P-frame 額外帶一小塊 BPG-encoded I-patch。這些 patch 會在 k 個 frames 內掃過整張圖；paper 預設 k=30，並說 10 到 30 都可行。這樣可以減少 full I-frame 造成的 frame size spike。([arXiv](https://arxiv.org/pdf/2305.12333))

視覺化：

```text
傳統 full I:
I   P P P P P P P P P   I   P P P P ...
▲                       ▲
huge burst              huge burst

GRACE I-patch:
I0  P+patch1  P+patch2  P+patch3 ... P+patch30
▲   small      small      small        small
只第一張大，後面把 intra refresh 攤平
```

這個 concept 可以直接對應你說的：

> low-quality but on-time bootstrap I  
> base/enhancement I-frame 分層  
> intra/region refresh 取代 frequent full I

GRACE 的答案其實更接近：**bootstrap I + rolling region refresh**。

---

## 7. Repo 實際內容與可復現程度

repo 不是一個完整 WebRTC production stack，比較像 paper evaluation / offline test framework。README 提供 conda env、模型與測試影片下載、以及幾個 runner：`grace-gpu.py`、`pretrained-gpu.py`、`h26x.py`、`error-concealment.py`，跑完後用 `results/plot.py` 畫結果。`README.md`

主要檔案：

```text
Grace/
├── grace-gpu.py              # 跑 GRACE evaluation
├── pretrained-gpu.py         # 跑原始 pretrained AE / DVC-like model
├── h26x.py                   # H.264/H.265 baseline
├── error-concealment.py      # error concealment baseline
├── grace/
│   ├── grace_gpu_interface.py
│   ├── grace_model.py
│   ├── net.py
│   └── subnet/
├── models/                   # 需另外下載 pretrained models
├── videos/                   # 需另外下載 test videos
└── results/
```

`grace_gpu_interface.py` 把 model 包成 `GraceInterface.encode()`、`entropy_encode()`、`decode()` 三個主要 API；loss simulation 主要是把 code tensor element 隨機歸零。`grace_gpu_interface.py`

`net.py` 裡的 `VideoCompressor` 包含 motion estimation、MV encoder/decoder、warpnet、residual encoder/decoder、residual prior encoder/decoder、bit estimators。這與 paper 描述的 DVC-like pipeline 對得上。`net.py`

需要注意 license：README 說大部分 code 是 UChicago Academic Software License，且 `baselines/error_concealment`、`grace/subnet`、`grace/net.py` 不是作者原創，可能受不同條款限制。`README.md`

---

## 8. 對 DCVC-RT / 6G token communication 的啟發

我會把 GRACE 拆成「可直接借用」和「不能直接借用」。

### 可借用

**1. latent masking training**

你可以在 DCVC-RT training / fine-tuning 時對 quantized latent 做 masking：

```text
y_hat / z_hat / motion latent
        │
random mask / packet-loss mask
        ▼
decoder reconstructs frame
        │
loss = distortion + rate + temporal consistency penalty
```

重點不是 mask bitstream，而是 mask entropy decoded 後的 latent，因為 bitstream loss 不可微，也會讓 range coder / rANS 直接爆掉。

**2. randomized interleaving packetization**

不要讓一個 packet 對應一整塊 contiguous tile。可以改成：

```text
packet i = latent elements where hash(index, seed) % N == i
```

這可以降低「掉一包 → 掉一整個 spatial tile / channel block → DPB 雪崩」的風險。

**3. rolling I-patch / region refresh**

對你「I-frame 太肥造成 bursty traffic」最直接。不要頻繁 full I。改成：

```text
Frame 0: bootstrap I, low quality but on-time
Frame 1: P + region refresh patch 1
Frame 2: P + region refresh patch 2
...
Frame k: P + region refresh patch k
```

**4. deadline-based partial decode**

GRACE 的精神是：deadline 到了就 decode partial frame，不等重傳。對 5G weak network / bursty traffic，這比「等完整 frame」更符合 real-time。

---

### 不能直接借用

**1. GRACE dynamic resync 需要 RX feedback**

你的 RX 不能 ACK/NACK，所以不能照搬。你需要的是：

```text
I / A anchor 必達
P 不參考上一張 P
P reference 最近完整 A
A reference I 或上一張 A
```

這其實就是你現在的：

```text
I A P P P P A P P P P ...
```

只要 I/A 被保護好，P 掉了不會污染後續 reference chain。

**2. GRACE 是 DVC-based，不是 DCVC-RT**

DCVC-RT 有自己的 context model、hyperprior、y_hat/z_hat、multi-pass entropy coding、temporal context。GRACE 的 random masking 概念可以借，但不能期待直接把 repo code 插到 DCVC-RT。

**3. repo 不等於完整 production streaming stack**

paper 有完整 protocol 設計，但 repo README 主要是 offline scripts / evaluation runners，不是直接可接 WebRTC 的 sender/receiver。`README.md`

---

## 9. 我會建議你下一步這樣做

針對你現在的 DCVC-RT + no feedback + anchor design，我建議不要先完整重做 GRACE，而是做一個小 PoC：

```text
PoC A: DCVC-RT latent-loss robust fine-tune

Input:
  - existing DCVC-RT model
  - GoP = 15
  - anchor every 5 frames
  - P references nearest A only

Training perturbation:
  - y_hat random element mask: 5%, 10%, 20%, 40%
  - optionally z_hat protected / not protected separately test
  - loss only applied to P first, then test A

Evaluation:
  - no loss PSNR/MS-SSIM drop
  - 10/20/40% packet loss quality
  - DPB drift length
  - stall-free decode rate
  - frame size burstiness p95 / p99
```

再做第二個：

```text
PoC B: rolling I-patch / region refresh

Goal:
  reduce bootstrap/full-I burst

Method:
  - first I use lower quality, deadline first
  - every A or every P carries one small intra patch
  - patch scans whole frame every K frames
  - protect patch stronger than ordinary P residual

Metric:
  - p95 frame bytes
  - p99 frame bytes
  - recovery time after corruption
  - MOS proxy: VMAF / MS-SSIM / LPIPS
```

一句話總結：**GRACE 對你最有價值的不是它的 repo 本身，而是三個 design pattern：loss-aware latent training、randomized latent packetization、rolling I-patch。dynamic resync 則因為你沒有 RX feedback，不能直接搬。**

---

**Sources:**

- [](https://arxiv.org/pdf/2305.12333)
- [[2305.12333] Grace: Loss-Resilient Real-Time Video through Neural Codecs](https://ar5iv.org/pdf/2305.12333.pdf)



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)
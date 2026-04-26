# DCVCRT RX端處理與I-frame壓縮

**User:** Anonymous  
**Created:** 4/25/2026 8:52:42  
**Updated:** 4/26/2026 22:26:58  
**Exported:** 4/26/2026 22:30:09  
**Link:** [https://chatgpt.com/c/69ec0fd8-6008-83e8-a7ea-fffc6ded710c](https://chatgpt.com/c/69ec0fd8-6008-83e8-a7ea-fffc6ded710c)  

## Prompt:
2026/4/25 上午8:52:42

in dcvcrt，tx rx encode decode分開，DPB不共用 ， rx端有需要重新encode ctx,ctx_t嗎???
dcvcrt i frame太肥了 可以y hat encode 4 pass改成只用2 pass 進而減少bitstream size嗎 ???

## Response:
2026/4/25 上午8:52:42

> **Searching for DCVC-RT code and documentation**
>
> [microsoft/DCVC: Deep Contextual Video Compression](https://github.com/microsoft/dcvc)
> [Real-Time Neural Video Compression with Unified Intra and Inter Coding](https://arxiv.org/abs/2510.14431)
> [Towards Practical Real-Time Neural Video Compression](https://openaccess.thecvf.com/content/CVPR2025/papers/Jia_Towards_Practical_Real-Time_Neural_Video_Compression_CVPR_2025_paper.pdf)
> [DCVC-RT : Towards Practical Real-Time Neural Video ...](https://dcvccodec.github.io/)
> [DCVC-RT：迈向实用的实时神经视频压缩](https://zhuanlan.zhihu.com/p/2027388216450332256)
> [Evaluating DCVC-RT: A Real-Time Neural Video Codec ...](https://streaminglearningcenter.com/articles/evaluating-dcvc-rt-a-real-time-neural-video-codec-that-delivers-on-speed-and-compression.html)
> [Towards Practical Real-Time Neural Video Compression](https://www.researchgate.net/publication/389510462_Towards_Practical_Real-Time_Neural_Video_Compression)
> [Towards Practical Real-Time Neural Video Compression](https://alphaxiv.org/overview/2502.20762v2)
> [arXiv:2207.05315v3 [cs.CV] 15 Aug 2022](https://mapl.cs.nycu.edu.tw/content/pages/papers/2207.05315.pdf)
> [Efficient Variable Bit-Rate Neural Image Compression with ...](https://openreview.net/pdf/2c0ae16e69a6c8c3d663b23fc7f4161837bd54c7.pdf)
> [Towards Practical Real-Time Neural Video Compression](https://www.semanticscholar.org/paper/5f3d9a2f92085ccaf478fbe480181f44af0c8ad6)
> [Neural Video Compression with Diverse Contexts](https://www.microsoft.com/en-us/research/wp-content/uploads/2023/06/Neural-Video-Compression-with-Diverse-Contexts.pdf)
>
> **Searching for open-source code resources**
>
> [GitHub - microsoft/DCVC: Deep Contextual Video Compression · GitHub](https://github.com/microsoft/dcvc)
> [[2502.20762] Towards Practical Real-Time Neural Video Compression](https://arxiv.org/abs/2502.20762)
> [www.microsoft.com](https://www.microsoft.com/en-us/research/wp-content/uploads/2023/06/Neural-Video-Compression-with-Diverse-Contexts.pdf)
>
> **Searching GitHub for DCVC-RT code references**
>
> [GitHub - microsoft/DCVC: Deep Contextual Video Compression · GitHub](https://github.com/microsoft/dcvc)
>
> **Searching for "maybe click" code examples**
>
> [GitHub - microsoft/DCVC: Deep Contextual Video Compression · GitHub](https://github.com/microsoft/DCVC/tree/main)
>
> **Exploring GitHub raw content access without internet**
>
> [DCVC/DCVC-family at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/tree/main/DCVC-family)
>
> **Suggesting longer content options**
>
> [DCVC/src at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/tree/main/src)
>
> **Getting code file names and models**
>
> [DCVC/src/models at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/tree/main/src/models)
>
> **Finding open image and video models**
>
> [DCVC/src/models/video_model.py at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py)
>
> **Retrieving raw click ID 77 data**
>
> [raw.githubusercontent.com](https://github.com/microsoft/DCVC/raw/refs/heads/main/src/models/video_model.py)
>
> **Searching for functions to handle raw collapsed text**
>
> [raw.githubusercontent.com](https://github.com/microsoft/DCVC/raw/refs/heads/main/src/models/video_model.py)
>
> **Cloning and previewing GitHub repository code**
>
>
> **Clarifying decoding steps and context dependencies**
>
> I need to highlight that `ctx` and `ctx_t` are deterministic, derived from reference state and `q`, not in the bitstream. The `z` decoding can happen independently of the bitstream and bit estimator. I also need to note potential issues like packet loss or partial decoding causing context drift, which could lead to errors with arithmetic decoding.
>
> **Deciding on fetching common_model details**
>
> I think I might need to fetch the `common_model` to dive into specifics about 4x/2x. I'll open the raw `common_model` to check out more details. It's probably an important step to get this right, but I’ll need to confirm those details first. Let’s do this!
>
> **Fetching and detailing common_model data**
>
> [DCVC/src/models/common_model.py at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/common_model.py)
>
> **Opening lines to review details**
>
> I think I need to open the lines starting from 919 to see what’s there. I’m trying to make sure I’m getting all the right information, and reviewing these lines should help me understand things more clearly. Let me dive into that and check it out!
>
> **Opening lines 919 and beyond**
>
> [DCVC/src/models/common_model.py at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/common_model.py)
>
> **Opening file lines from 919 onward**
>
> [DCVC/src/models/common_model.py at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/common_model.py)
>
> **Finalizing with direct answer and citations**
>
> I should directly address the points:
> 
> - RX doesn’t need "re-encoding ctx/ctx_t", but must recompute/generate the context from its DPB for entropy decoding and pixel reconstruction.
> - If the tx/rx DPB isn’t shared but should remain synchronized deterministically, it relies on the transmitted I/P bitstream and model conditions.
> 
> I’ll include citations for raw lines 1-2 too, even if it's a bit long!
>
> Thought for 51s

我先把問題拆成兩個核心：RX 是否要重建 entropy context，以及「4-pass 改 2-pass」到底會不會讓 I-frame 變小。這兩件事很容易被混在一起，但結論方向其實相反。

我已經對照到官方 DCVC-RT code 的實作：P-frame 走 `compress_prior_2x/decompress_prior_2x`，但 I-frame 的 `DMCI` 走 `compress_prior_4x/decompress_prior_4x`。所以你的第二個想法要分清楚「pass 數」和「bitrate」不是同一個控制旋鈕。

結論：

**1. RX 端不需要「重新 encode ctx / ctx_t」，但必須重新「推導 / inference 出 ctx、ctx_t」。**  
`ctx` / `ctx_t` 不是 bitstream 直接傳的東西，也不是用原始 frame 重新 encode 出來的；它們是 **RX 端根據自己的 DPB reference feature/frame 跑 feature extractor 得到的 deterministic context**。DCVC-RT 的 P-frame decode flow 裡，RX 會先從自己的 DPB 取 reference，跑 `feature_extractor.forward_part1()` 得到 `ctx_t`，用 `z_hat + ctx_t` 產生 entropy prior，再 decode `y_hat`，之後再跑 `forward_part2()` 得到 `ctx` 給 decoder 用。官方 code 的 `DMC.decompress()` 就是這個流程；`compress()`/`decompress()` 都各自維護自己的 DPB，但 decode 端會自己 `add_ref_frame(feature, x_hat)` 更新 RX DPB。([GitHub](https://github.com/microsoft/DCVC/raw/refs/heads/main/src/models/video_model.py))

可以這樣看：

```text
TX side:
source x_t + TX-DPB
   -> ctx, ctx_t
   -> y, z
   -> entropy encode bitstream
   -> TX-DPB stores reconstructed feature

RX side:
bitstream + RX-DPB
   -> recompute ctx_t from RX-DPB
   -> decode z_hat
   -> use z_hat + ctx_t to decode y_hat
   -> recompute ctx
   -> reconstruct x_hat / feature
   -> RX-DPB stores reconstructed feature/frame
```

重點是：**TX/RX 的 DPB 不共用，但必須 bit-exact 或至少 numerically consistent 地同步演進。**  
一旦 RX 因 packet loss、partial frame decode、錯誤 concealment，把不同的 feature/frame 放進 DPB，下一個 P-frame 的 `ctx_t / ctx` 就會跟 TX 不同；entropy PMF 也會不同，輕則畫面 drift，重則 arithmetic/RANS decode 直接錯位。

---

**2. I-frame 太肥，不能單純把 `y_hat encode 4-pass` 改成 2-pass 來減少 bitstream size。**

這個直覺要反過來看：**pass 數不是「要傳幾份資料」，而是 entropy model 使用多少已解碼 context 來估機率。**  
I-frame 的 `DMCI.compress()` 目前走 `compress_prior_4x()`，會用 4 個 mask 分 4 步 encode `y`；decoder 端 `decompress_prior_4x()` 必須完全鏡像這 4 步。官方 `common_model.py` 裡 4x flow 是 mask0→mask1→mask2→mask3，每一步都用前面已 decode 的 `y_hat_so_far` 去重新估 scales/means。([GitHub](https://github.com/microsoft/DCVC/raw/refs/heads/main/src/models/image_model.py)) ([GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/common_model.py))

所以把 4-pass 改成 2-pass，通常效果是：

```text
4-pass:
更細 spatial/channel context
-> PMF 更準
-> entropy coding bits 較少
-> 但 serial steps / latency 較高

2-pass:
context 變少
-> PMF 較不準
-> y symbols 一樣都要傳
-> bitstream 通常變大，不是變小
-> latency / function call 可能下降
```

也就是：**2-pass 有機會減少 decode/encode latency，但不會自然減少 I-frame size，反而很可能增加 bits。**

---

更重要的是，DCVC-RT 的 P-frame `compress_prior_2x()` 不是可以直接套到 I-frame 的。P-frame 2x 用的是 video prior 格式：`q_dec, scales, means = params.chunk(3, 1)`；I-frame 4x 用的是 image prior 格式：`q_enc, q_dec, scales, means = separate_prior(common_params, False)`，而且有 `y_spatial_prior_reduction` 與 3 個 adaptor。這兩套 prior interface 不一樣。([GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/common_model.py))

所以若你真的要做 **I-frame 2-pass variant**，需要做的是：

```text
DMCI.compress_prior_2x_image()
DMCI.decompress_prior_2x_image()
對應的 2x masks
對應的 image-prior scales/means path
重新 fine-tune / retrain entropy model
重新做 RD curve
```

不是把 `compress_prior_4x()` 改名或直接呼叫 video 的 `compress_prior_2x()`。

---

我會建議你解 I-frame 太肥的方向改成這些，優先順序如下：

**A. I-frame 用更低 rate / 更高 QP，而不是改 pass 數。**  
DCVC-RT 本來就支援 bitrate/rate control，官方 README 也提到單模型可做 wide bitrate range 與 rate control。([GitHub](https://github.com/microsoft/dcvc))  
你的低 throughput 場景可以讓 I-frame 先求「準時到 + 可當 reference」，不要追求很漂亮。

**B. 把大 I-frame 拆成可獨立解碼的 tiles / slices / packets。**  
目前你最大的痛點不是 I-frame bits 多而已，而是 **I-frame 晚到會 block 後面所有 dependent P-frame**。比起壓小一點，更重要是讓 I-frame 可以 progressive / partial usable，例如：

```text
I-frame base layer: 低解析 / 低 channel / 強保護 / 必到
I-frame enhancement: 細節補強 / 可晚到 / 可丟
P-frame depends only on base reference first
```

**C. 減少 full I-frame，改用 intra-refresh / key-region refresh。**  
不要每個 GOP 都塞完整 I-frame。可以做：

```text
frame 0: full I / low quality I
frame 1~N: P-frame + selected region intra refresh
scene change / DPB drift: local refresh
```

這比較符合低 throughput：避免某一個巨大 I-frame 卡住整條播放鏈。

**D. 對 reference frame 做 deadline-aware coding。**  
你真正要保的是「能建立 DPB 的最低可用 reference」，不是完整 high-quality I-frame。可以把封包分級：

```text
Tier 0: SPS / z / critical y groups / base ref feature  必到
Tier 1: reference quality enhancement                 可晚到
Tier 2: non-reference visual detail                   可丟
```

---

一句話回答你的兩個問題：

**RX 要重新算 ctx/ctx_t，但不是重新 encode；它必須用 RX 自己的 DPB deterministic 地重建 context。I-frame 的 4-pass 改 2-pass通常不能減少 bitstream size，只是可能減少 latency，而且需要改 encoder/decoder 對稱流程與重新訓練 entropy model，否則大概率 RD 變差或直接 decode 不相容。**

---

**Sources:**

- [raw.githubusercontent.com](https://github.com/microsoft/DCVC/raw/refs/heads/main/src/models/video_model.py)

## Prompt:
2026/4/25 上午9:05:28

重建ctx/ctx_t是用哪一個sub model (請看github repo

## Response:
2026/4/25 上午9:05:28

> **Searching for DCVC-RT code and related info**
>
> [microsoft/DCVC: Deep Contextual Video Compression](https://github.com/microsoft/dcvc)
> [Towards Practical Real-Time Neural Video Compression](https://arxiv.org/html/2502.20762v2)
> [Towards Practical Real-Time Neural Video Compression](https://openaccess.thecvf.com/content/CVPR2025/papers/Jia_Towards_Practical_Real-Time_Neural_Video_Compression_CVPR_2025_paper.pdf)
> [Towards Practical Real-Time Neural Video Compression](https://www.researchgate.net/publication/389510462_Towards_Practical_Real-Time_Neural_Video_Compression)
> [Evaluating DCVC-RT: A Real-Time Neural Video Codec ...](https://streaminglearningcenter.com/articles/evaluating-dcvc-rt-a-real-time-neural-video-codec-that-delivers-on-speed-and-compression.html)
>
> **Improving code with web raw file access**
>
> [raw.githubusercontent.com](https://raw.githubusercontent.com/microsoft/DCVC/main/src/models/video_model.py)
>
> **Formatting and referencing raw lines for GitHub**
>
> [DCVC/src/models/video_model.py at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py)
>
> **Searching for Class DMC init compress/decompress details**
>
> [DCVC/src/models/video_model.py at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py)
>
> **Opening lines for add_ref from line 1552 onwards**
>
> [DCVC/src/models/video_model.py at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py)
>
> **Searching for DMC video model and reference frame integration**
>
> [microsoft/DCVC: Deep Contextual Video Compression](https://github.com/microsoft/dcvc)
> [Towards Practical Real-Time Neural Video Compression](https://arxiv.org/html/2502.20762v1)
>
> **Explaining DMC feature extraction and ctx/ctx_t handling**
>
> [DCVC/src/models/image_model.py at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/image_model.py)
>
> Thought for 27s

我會直接對照 DCVC repo 的 `video_model.py` / `image_model.py`，把 `ctx`、`ctx_t` 分別是哪個 module 產生、在哪個 function 被呼叫整理出來。

看 GitHub repo 後，**重建 `ctx` / `ctx_t` 的 sub-model 是 `DMC.feature_extractor = FeatureExtractor()`，不是 `encoder`，也不是重新 encode frame。**

在 `src/models/video_model.py` 裡：

```python
self.feature_adaptor_i = DepthConvBlock(g_ch_src_d, g_ch_d)
self.feature_adaptor_p = nn.Conv2d(g_ch_d, g_ch_d, 1)
self.feature_extractor = FeatureExtractor()
```

這三個跟 `ctx / ctx_t` 最直接相關。`feature_adaptor_i / p` 先把 RX-DPB 裡的 reference 轉成 feature，然後 `FeatureExtractor` 產生 `ctx_t` 和 `ctx`。([GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py))

---

## RX decode 時實際流程

在 `DMC.decompress()` 裡，RX 端是這樣做的：

```python
feature = self.apply_feature_adaptor()

c1, ctx_t = self.feature_extractor.forward_part1(feature, q_feature)

z_hat = self.bit_estimator_z.get_z(...)
params = self.res_prior_param_decoder(z_hat, ctx_t)

infos = self.decompress_prior_2x_part1(params)

ctx = self.feature_extractor.forward_part2(c1)

y_hat = self.decompress_prior_2x_part2(...)
x_hat, feature = self.get_recon_and_feature(y_hat, ctx, ...)
self.add_ref_frame(feature, x_hat)
```

也就是：

```text
RX-DPB reference
   ↓
apply_feature_adaptor()
   ↓
FeatureExtractor.forward_part1()
   ├── c1
   └── ctx_t
          ↓
   res_prior_param_decoder(z_hat, ctx_t)
          ↓
   entropy prior / params for y_hat

c1
 ↓
FeatureExtractor.forward_part2()
 ↓
ctx
 ↓
Decoder(y_hat, ctx)
 ↓
x_hat + reconstructed feature
 ↓
update RX-DPB
```

官方 code 明確在 `decompress()` 裡呼叫 `feature_extractor.forward_part1()` 產生 `ctx_t`，再呼叫 `feature_extractor.forward_part2()` 產生 `ctx`；最後用 `get_recon_and_feature()` 解出 `x_hat, feature` 並 `add_ref_frame()` 回 RX-DPB。([GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py))

---

## `FeatureExtractor` 裡面怎麼產生？

`FeatureExtractor` 定義是：

```python
class FeatureExtractor(nn.Module):
    self.conv1 = nn.Sequential(
        DepthConvBlock(g_ch_d, g_ch_d),
        DepthConvBlock(g_ch_d, g_ch_d),
    )

    self.conv2 = nn.Sequential(
        DepthConvBlock(g_ch_d, g_ch_d),
        DepthConvBlock(g_ch_d, g_ch_d),
        DepthConvBlock(g_ch_d, g_ch_d),
        DepthConvBlock(g_ch_d, g_ch_d),
    )

    def forward_part1(self, x, quant):
        x1 = self.conv1(x)
        ctx_t = x1 * quant
        return x1, ctx_t

    def forward_part2(self, x1):
        ctx = self.conv2(x1)
        return ctx
```

所以：

```text
ctx_t = FeatureExtractor.conv1(ref_feature) * q_feature
ctx   = FeatureExtractor.conv2(conv1_output)
```

`ctx_t` 比較像是給 **temporal entropy prior** 用的 temporal context；`ctx` 則是給 **P-frame encoder/decoder reconstruction path** 用的 contextual feature。([GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py))

---

## `apply_feature_adaptor()` 又是什麼？

RX-DPB 裡可能存的是 frame，也可能存的是 feature。repo 裡 `apply_feature_adaptor()` 是：

```python
if self.dpb[0].feature is None:
    return self.feature_adaptor_i(F.pixel_unshuffle(self.dpb[0].frame, 8))

return self.feature_adaptor_p(self.dpb[0].feature)
```

意思是：

```text
如果 DPB 只有 ref frame:
    ref frame -> pixel_unshuffle(8) -> feature_adaptor_i -> ref_feature

如果 DPB 已經有 ref feature:
    ref feature -> feature_adaptor_p -> adapted ref_feature
```

所以 RX 不是拿原始 frame 去重新 encode，而是拿 **RX 自己 DPB 裡的 reconstructed reference** 經過 adaptor + feature extractor 來重建 context。([GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py))

---

## `ctx_t` 用在哪？

`ctx_t` 會進 `res_prior_param_decoder()`：

```python
hierarchical_params = self.hyper_decoder(z_hat)
temporal_params = self.temporal_prior_encoder(ctx_t)
params = self.y_prior_fusion(torch.cat((hierarchical_params, temporal_params), dim=1))
```

所以 `ctx_t` 不是給畫面重建直接用，而是幫助 decode `y_hat` 的 entropy prior，也就是估 `y` latent 的 distribution / scale / mean。([GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py))

---

## `ctx` 用在哪？

`ctx` 主要進 `Decoder`：

```python
feature = self.decoder(y_hat, ctx, q_decoder)
x_hat = self.recon_generation_net(feature, q_recon)
```

所以 `ctx` 是參與 P-frame reconstruction 的 contextual feature。`Decoder.forward_torch()` 裡也可以看到它把 `up(y_hat)` 和 `ctx` concat 起來再卷積。([GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py))

---

## 最重要的修正

**RX 端需要跑：**

```python
apply_feature_adaptor()
feature_extractor.forward_part1()
feature_extractor.forward_part2()
temporal_prior_encoder()
hyper_decoder()
y_prior_fusion()
y_spatial_prior
decoder()
recon_generation_net()
```

**RX 端不需要跑：**

```python
encoder(x, ctx, q_encoder)
hyper_encoder(y)
```

因為 RX 沒有 source `x`，也不會重新 encode `y/z`。

---

## I-frame 有沒有 `ctx / ctx_t`？

**沒有。**  
I-frame 走 `DMCI` in `image_model.py`，它是 intra codec。`DMCI.decompress()` 裡是：

```python
z_hat = bit_estimator_z.get_z(...)
params = self.hyper_dec(z_hat)
params = self.y_prior_fusion(params)
y_hat = self.decompress_prior_4x(...)
x_hat = self.dec(y_hat, curr_q_dec)
```

這條 path 沒有 `feature_extractor`、沒有 `ctx`、沒有 `ctx_t`、沒有 DPB temporal context。([GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/image_model.py))

所以簡化成一句話：

**P-frame 的 `ctx/ctx_t` 是 `video_model.py::DMC.feature_extractor` 從 RX-DPB reference feature 推導出來的；I-frame 的 `DMCI` 不使用 `ctx/ctx_t`。**

---

**Sources:**

- [DCVC/src/models/video_model.py at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py)

## Prompt:
2026/4/25 下午2:09:08

Dcvc rt 可以接受I frame 是 QP42 但下一張p frame QP63嗎？ 這會造成什麼問題嗎 side effect 
因為 I frame 太肥 會造成bursty traffic 對於低頻寬壅塞或弱網 要怎麼解決

## Response:
2026/4/25 下午2:09:09

> **Browsing Microsoft DCVC-RT GitHub for QP specifics**
>
> [microsoft/DCVC: Deep Contextual Video Compression](https://github.com/microsoft/dcvc)
> [Real-Time Neural Video Compression with Unified Intra ...](https://arxiv.org/html/2510.14431v5)
> [Neural Video Compression with Diverse Contexts](https://www.microsoft.com/en-us/research/wp-content/uploads/2023/06/Neural-Video-Compression-with-Diverse-Contexts.pdf)
> [(PDF) Evaluating Video Quality Metrics for Neural and ...](https://www.researchgate.net/publication/397232025_Evaluating_Video_Quality_Metrics_for_Neural_and_Traditional_Codecs_using_4KUHD-1_Videos)
> [draft-herz-moq-nmsf-01](https://datatracker.ietf.org/doc/html/draft-herz-moq-nmsf-01)
> [DCVC-RT：迈向实用的实时神经视频压缩](https://zhuanlan.zhihu.com/p/2027388216450332256)
> [Advances in Neural Video Compression: A Review and ...](https://www.preprints.org/manuscript/202604.0035)
> [Towards Practical Real-Time Neural Video Compression](https://openaccess.thecvf.com/content/CVPR2025/papers/Jia_Towards_Practical_Real-Time_Neural_Video_Compression_CVPR_2025_paper.pdf)
> [Daily Papers](https://huggingface.co/papers?q=ultra-low+bitrate)
> [arXiv:2207.05315v3 [cs.CV] 15 Aug 2022](https://mapl.cs.nycu.edu.tw/content/pages/papers/2207.05315.pdf)
> [Evaluating DCVC-RT: A Real-Time Neural Video Codec ...](https://streaminglearningcenter.com/articles/evaluating-dcvc-rt-a-real-time-neural-video-codec-that-delivers-on-speed-and-compression.html)
>
> **Searching for open repositories and configurations**
>
> [GitHub - microsoft/DCVC: Deep Contextual Video Compression · GitHub](https://github.com/microsoft/dcvc)
>
> **Reviewing test_video source code and rate_idx specifics**
>
> [raw.githubusercontent.com](https://raw.githubusercontent.com/microsoft/DCVC/main/test_video.py)
>
> **Searching for solutions to open specific lines**
>
> [raw.githubusercontent.com](https://raw.githubusercontent.com/microsoft/DCVC/main/test_video.py)
>
> **Extracting citations from code and README files**
>
> [GitHub - microsoft/DCVC: Deep Contextual Video Compression · GitHub](https://github.com/microsoft/dcvc)
>
> **Checking GitHub for shift_qp model code**
>
> [DCVC/src/models/video_model.py at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py)
>
> **Finding source lines for DMC functions**
>
> [DCVC/src/models/video_model.py at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py)
>
> **Continuing from 1514 and related topics**
>
> [DCVC/src/models/video_model.py at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py)
>
> **Searching for continued information around 1514**
>
> [DCVC/src/models/image_model.py at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/image_model.py)
>
> **Clarifying DCVC-RT QP and Bitrate**
>
> It looks like in DCVC-RT, the higher QP values generally lead to better quality and larger bitrates, which is opposite to conventional expectations. If QP is 42 and P is 63, higher P could indicate better quality — though I should double-check official documentation since the specific behavior depends on parameters and usage.
>
> **Understanding QP shifts and quality**
>
> So, P with shifts can be 63 + 8 = 71. That makes sense. Looking at DCVC-RT, if QP is higher, it’s typically higher quality. So, if QP is 42 and P is 63, the quality might be lower for the Q frame. But I still need to verify by testing or reviewing the code — the README isn’t super clear.
>
> **Verifying QP values and bitrate/quality relationships**
>
> [Evaluating Video Quality Metrics for Neural and Traditional Codecs using 4K/UHD-1 Videos](https://arxiv.org/pdf/2511.00969)
>
> **Clarifying QP shifts and bitstream encoding**
>
> To give a robust answer: The model can accept QP values within its range, and they are encoded in the bitstream. For test_video, QP values for I and P frames are separate arrays, and P’s value involves a shift (e.g., QP63 becoming QP71 due to frame indexing). So, P63 isn’t necessarily low bitrate — in fact, higher QP means higher quality.
>
> **Reducing burst but considering P frame quality**
>
> Lowering I QP might help reduce bursts, but keeping P63 high could result in larger P frame bits—especially if the reference is good, but scene motion can cause fluctuations. If the I frame quality is too low, it worsens context, and P frame bits may increase, affecting overall quality and causing flicker.
>
> **Final answer with citations and explanation**
>
> For the final answer, I’ll ensure all web-derived factual claims are properly cited. Explaining the concepts with references to the GitHub README and including pseudo code will help clarify things. I'll also mention the reversed quality trend for DCVC-FM/RT based on higher QP values (cite arxiv). A diagram might add clarity, but I’ll avoid images.
>
> **Summarizing and citing code for video compression and quality**
>
> [DCVC/test_video.py at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/blob/main/test_video.py)
>
> **Searching for lines around 280 in code**
>
> [DCVC/test_video.py at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/blob/main/test_video.py)
>
> **Answer with citations and explanation**
>
> Yes, the official architecture allows for different I and P QP values. The test_video exposes `--qp_i` and `--qp_p`, where streams store and decode per-frame QP. DMC compresses using indexed QP values. In DCVC-RT, higher QP means higher quality, so an IQ=42 and PQ=63 might cause quality inversion.
>
> **Clarifying potential issues with base QP and shifts**
>
> There’s a potential issue if the base P QP value exceeds the model’s maximum limit. If the base is 63 and a shift of 8 is applied, the resulting QP of 71 is fine, but setting a base higher than 63 may be out-of-range. For P, the model allocates `get_qp_num()` plus extra_qp.
>
> **Summarizing video compression QP handling and citations**
>
> [DCVC/src/models/common_model.py at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/common_model.py)
>
> **Exploring ways to reduce burst traffic and improve efficiency**
>
> If the QP direction is wrong, reducing I quality by lowering `qp_i` could help. A higher QP in DCVC-RT means better quality, so lower I QP for reduced size. For low bandwidth, also consider capping P (e.g., I=34-42, P=38-50). Other solutions include limiting I frames, using longer GOP, and pre-encoding I frames for buffer optimization.
>
> Thought for 1m 1s

我會先把「能不能跑」和「RD/traffic side effects」分開回答：語法上通常可行，但對 neural inter codec 會有幾個比傳統 codec 更敏感的副作用，尤其是 reference quality mismatch。

有一個很關鍵的細節：在官方 test script 裡，`--qp_i` 和 `--qp_p` 可以分開給，但 P-frame 還會再經過 `shift_qp()` 做 frame-level quality pattern，所以你以為的 P=63 可能實際變成 63/67/71 其中之一。這會影響你判斷 bitrate。

可以。**DCVC-RT 可以接受 I-frame QP=42、下一張 P-frame QP=63**，只要 TX/RX 都用同一個 per-frame QP metadata decode，而且 QP index 沒超出模型支援範圍。官方 repo 本來就支援 `--qp_i` 和 `--qp_p` 分開設定，README 也說 DCVC-RT 支援 wide bitrate range 與用 QP 做 rate control。([GitHub](https://github.com/microsoft/dcvc))

但這裡有兩個很重要的坑。

## 1. DCVC-RT 的 QP 方向和傳統 codec 相反

在 DCVC-FM / DCVC-RT，**QP 越大通常代表品質越高、bitrate 越高**；這和 H.264/H.265/VVC 傳統 QP 越大品質越低相反。這點有第三方 DCVC-RT 評測明確提到：DCVC-FM/RT 的 0–63 quality levels 裡，higher value corresponds to higher quality。([arXiv](https://arxiv.org/pdf/2511.00969))

所以：

```text
I QP = 42  -> 中高品質 I-frame，但比 63 小
P QP = 63  -> 幾乎最高品質 P-frame，可能不是省 bitrate
```

如果你的目標是弱網低頻寬，**I=42, P=63 不是自然的弱網設定**。它比較像：

```text
先用比較便宜的 I-frame 建 DPB
下一張 P-frame 用很高 bitrate 嘗試補品質
```

這在視覺上可能可行，但 traffic 上不一定好，因為第一張 P-frame 可能也會變肥。

---

## 2. 你以為的 P=63，官方 test flow 可能實際變成 63/67/71

`video_model.py` 裡有：

```python
qp_shift = [0, 8, 4]
extra_qp = max(qp_shift)

def shift_qp(self, qp, fa_idx):
    return qp + self.qp_shift[fa_idx]
```

而 P-frame 的 quant table 會開到 `get_qp_num() + extra_qp`，也就是 64+8，所以 P-frame base QP=63 經過 shift 變成 71 仍然在官方設計內。([GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py)) ([GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py)) ([GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py))

所以你如果用官方 `test_video.py` 的邏輯，**下一張 P-frame 不一定是 63，可能是 71**。這會讓 bitrate 更高，不適合低頻寬擁塞場景。

---

# 會造成什麼 side effect？

## A. Reference mismatch：低品質 I 當 reference，P-frame 可能要花更多 bits 補償

I-frame decode 完後會被放進 P-frame DPB 當 reference。官方 flow 裡 I-frame encode 後會 `p_frame_net.clear_dpb()`，再把 `encoded['x_hat']` 加進 P-frame DPB；P-frame 之後會從 DPB 取 reference 產生 context，再 encode/decode residual。P-frame model 裡 `q_encoder/q_decoder/q_feature/q_recon` 都是依照 P-frame QP index 取出的。([GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py))

所以如果 I QP=42 的 `x_hat` 已經比較 blur / artifact，下一張 P-frame 的 reference context 也會比較差。結果可能是：

```text
I-frame 較粗糙
   ↓
P-frame ctx / ctx_t 較差
   ↓
entropy prior 較不準 + reconstruction context 較差
   ↓
P-frame 要花更多 y/z bits 補回品質
```

也就是：**I-frame 變小，不代表 GOP 總 bits 一定下降**。你可能只是把 bits 從 I-frame 搬到 P-frame。

---

## B. Quality pop / flicker：I 模糊，下一張 P 突然變清楚

I=42、P=63 會讓畫質階梯變很大：

```text
Frame 0: I, medium quality, blur
Frame 1: P, very high quality, sharp
Frame 2: P, high quality
...
```

使用者看到的可能是第一張或前幾張很糊，然後突然變清楚。這在人臉、文字、UI、直播畫面會很明顯。

---

## C. 第一張 P-frame 可能變成新的 burst

你想解的是：

```text
I-frame 太大
→ burst traffic
→ 弱網 queueing delay
→ I-frame 太晚到
→ 後面 P-frame 到了也不能 decode
```

但如果你把 P-frame 設到 63/71，可能變成：

```text
I-frame 變小一點
但 P1 變大
→ burst 從 I 搬到 P1
→ P1 也可能 delayed
```

所以這不是根本解法。

---

## D. Packet loss / late arrival 時，低品質 I 更危險

如果 I-frame 本來就低品質，又發生 partial loss 或 late arrival，後面所有 P-frame 都依賴這個 DPB 起點。DCVC-RT 的 P-frame decode 會用 RX-DPB 重建 `ctx_t`、decode `z_hat/y_hat`、再重建 `x_hat` 並更新 DPB；如果起始 reference 很差或沒準時到，整串 P-frame 都會被卡住。([GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py))

---

# 我會怎麼解 I-frame 太肥 + weak network bursty traffic

優先順序我會這樣排：

## 方案 1：不要 P=63，改成「I 低一些、P 漸進拉高」

不要一開始就：

```text
I=42, P=63
```

我會先試：

```text
弱網啟動:
I = 34~42
P1 = 38~46
P2~P5 = 42~50
穩定後才提高 P
```

原因是第一張 P-frame 還在修補低品質 I reference，不要讓它直接爆 bitrate。比較合理的 pattern 是：

```text
Frame 0 I: 低到中等品質，準時到最重要
Frame 1 P: 中等品質，建立穩定 DPB
Frame 2 P: 中等偏高
Frame 3+P: 視 throughput 再提高
```

---

## 方案 2：用 deadline-based rate control，而不是固定 QP

弱網下不要只看 QP，要看 deadline：

```text
每個 frame 有 deadline:
I-frame deadline = playback_start - safety_margin
P-frame deadline = display_time - decode_margin

如果 predicted arrival > deadline:
    降 QP
    降解析
    或跳過 enhancement
```

也就是你要控制的是：

```text
bits / remaining_time <= estimated_goodput
```

簡化公式：

```text
target_bits(frame) = goodput_estimate × available_delivery_time × safety_factor
```

例如 30 fps、goodput 500 kbps，平均每 frame 只有：

```text
500 kbps / 30 ≈ 16.7 kb/frame ≈ 2.1 KB/frame
```

如果 I-frame 是 80 KB，它不是「大一點」而已，而是等於吃掉約 38 個 frame 的 budget。這就是 burst 的根本。

---

## 方案 3：I-frame 不要一次送完，要 pacing / shaping

即使 I-frame bitstream 沒變小，也不要一次丟進 RLC/PDCP queue。做 sender-side pacing：

```text
I-frame 80 KB
不要 1 個 frame time 內送完
改成 300~800 ms 分段送
```

示意：

```text
bad:
[I I I I I I I I I I][P][P][P]
     huge burst

better:
[I1][P1][I2][P2][I3][P3][I4][P4]
     paced delivery
```

但注意：如果 DCVC-RT I-frame 需要完整 bitstream 才能 decode，那這只是降低 network queueing，不是讓 RX 提早 partial decode。要 partial decode，需要改 bitstream / layer design。

---

## 方案 4：做 low-quality bootstrap I + enhancement，不要單層大 I

你真正需要的是：

```text
Base I-frame: 小、必達、準時、可建 DPB
Enhancement I-frame: 晚到可用，掉了也沒關係
```

架構：

```text
I_base:
  low-res / low-channel / low-QP-index
  strong protection
  deadline critical

I_enh:
  detail refinement
  lower priority
  can be delayed or dropped

P-frame:
  depends on I_base first
  later uses refined DPB if enhancement arrived
```

這比單純 I=42 更合理，因為它把「建立 reference」和「畫面細節」拆開。

---

## 方案 5：避免頻繁 full I-frame，改 intra refresh / reference refresh

如果你現在 GOP=15，每 15 frame 一個 I，弱網一定很痛。應該考慮：

```text
full I only at session start
之後不要 full I
改成 rolling intra refresh / region refresh / LTR refresh
```

概念：

```text
Frame 0: low-rate full I
Frame 1: refresh top-left region
Frame 2: refresh top-right region
Frame 3: refresh center/person face
Frame 4: refresh bottom region
...
```

這樣可以把一個巨大 I-frame 分散到很多 frame，避免 burst。

但 DCVC-RT 官方模型沒有直接提供傳統 codec 那種 slice-level intra refresh；如果要做，要在你的封包層 / tile 層 / model design 上加。

---

## 方案 6：低頻寬下先降解析，比狂降 I QP 更穩

對 neural codec 來說，超低 bitrate 下硬壓 full-res I-frame 很容易產生 smooth / hallucination-like loss of detail。弱網啟動時更實際的是：

```text
先 360p/540p 建 DPB
等 goodput 穩定再升到 720p/1080p
```

這會比：

```text
1080p I-frame QP 很低
```

更容易準時到。

---

# 建議你直接測的 matrix

不要只測 `I=42, P=63`。我建議至少測這 6 組：

```text
A: I=42, P=63   # 你的 baseline
B: I=34, P=46   # 弱網平衡
C: I=38, P=50   # 中等
D: I=42, P=50   # I 稍好、P 不爆
E: I=30, P=46   # 更小 I
F: I=42, P=42   # quality smooth baseline
```

每組記這些：

```text
I bits
P1 bits
P2~P15 avg bits
max frame bits
GOP total bits
startup delay
frame miss deadline ratio
PSNR/VMAF/STOI-like subjective note
flicker score / temporal quality jump
```

我會特別看：

```text
GOP_total_bits(I=42,P=63) 是否真的比 I=50,P=50 小？
P1_bits 是否暴增？
max_frame_bits 是否仍然超過 weak network deadline？
```

---

# 最短結論

**可以用 I QP=42、P QP=63，但這不是我會優先推薦的弱網解法。**  
因為 DCVC-RT 裡 QP 越大通常品質/bitrate 越高，P=63 可能讓第一張 P-frame 變成新的 burst；而低品質 I-frame 會讓 P-frame 的 reference context 變差，可能造成 P-frame 花更多 bits 補償、畫質跳動、甚至 GOP total bits 不降反升。

更好的方向是：

```text
低品質但準時的 bootstrap I
+ P-frame 不要立刻最高 QP
+ deadline-based QP control
+ sender pacing
+ base/enhancement I-frame 分層
+ intra/region refresh 取代頻繁 full I
```

---

**Sources:**

- [GitHub - microsoft/DCVC: Deep Contextual Video Compression · GitHub](https://github.com/microsoft/dcvc)
- [Evaluating Video Quality Metrics for Neural and Traditional Codecs using 4K/UHD-1 Videos](https://arxiv.org/pdf/2511.00969)

## Prompt:
2026/4/25 下午2:40:30

低品質但準時的 bootstrap I

+ P-frame 不要立刻最高 QP

+ deadline-based QP control

+ sender pacing

+ base/enhancement I-frame 分層

+ intra/region refresh 取代頻繁 full I

How to do these 
請參考另一個我和你討論過的問題 作為背景

## Response:
2026/4/25 下午2:40:33

> **Considering context and language for answer**
>
> The user likely needs an answer in Chinese related to a prior conversation. They might refer to our discussion on the AI DCVC-RT codec. I’ll check relevant GitHub information—and since the question touches on implementation plans, I may need to browse for up-to-date code or key files while ensuring citations if necessary.
>
> **Browsing GitHub for DCVC-RT implementation details**
>
> [test_video.py - microsoft/DCVC](https://github.com/microsoft/DCVC/blob/main/test_video.py)
> [Real-Time Neural Video Compression with Unified Intra ...](https://arxiv.org/html/2510.14431v5)
> [Towards Practical Real-Time Neural Video Compression](https://openaccess.thecvf.com/content/CVPR2025/papers/Jia_Towards_Practical_Real-Time_Neural_Video_Compression_CVPR_2025_paper.pdf)
> [Advances in Neural Video Compression: A Review and ...](https://www.preprints.org/manuscript/202604.0035)
> [Towards Practical Real-Time Neural Video Compression](https://alphaxiv.org/overview/2502.20762v2)
> [(PDF) Low-Bitrate Video Compression through Semantic- ...](https://www.researchgate.net/publication/398226407_Low-Bitrate_Video_Compression_through_Semantic-Conditioned_Diffusion)
>
> **Searching for open file solutions**
>
> [DCVC/test_video.py at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/blob/main/test_video.py)
> [raw.githubusercontent.com](https://raw.githubusercontent.com/microsoft/DCVC/main/test_video.py)
> [Towards Practical Real-Time Neural Video Compression](https://arxiv.org/html/2502.20762v2)
>
> **Troubleshooting access to GitHub repo**
>
> It seems the raw access failed, possibly due to an incorrect path. I’ll check if I need to click on a specific link or open the GitHub page in HTML format to locate the relevant lines of code. These lines should help answer the user's question in detail.
>
> **Finding relevant lines in GitHub HTML files**
>
> [DCVC/test_video.py at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/blob/main/test_video.py)
>
> **Considering more lines for decoding**
>
> It seems I might need to include more lines for handling the decoding process, especially since the bitstream could involve a quantization parameter (QP). I'll take a closer look at how to incorporate this into the existing solution for a more complete approach.
>
> **Exploring decode and bitstream functionalities with qp**
>
> [DCVC/test_video.py at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/blob/main/test_video.py)
>
> **Exploring the functions for QP tables**
>
> I might need to look into functions for handling DMC QP tables. It seems like opening the video model around the shift_qp area could provide some insight. This feels like an important step to ensure the quality of the process when dealing with quantization parameters.
>
> **Finding DMC QP tables and video model functions**
>
> [DCVC/src/models/video_model.py at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py)
>
> **Exploring resources for code details and citations**
>
> I need to examine the GitHub HTML for line mapping and might look at raw data from codeload. Python could help, but I can't access the internet right now. I’ll need to cite the lines from the GitHub tests, as well as the README and relevant sections from the paper. I should also investigate the reset_interval function and its connection to certain references.
>
> **Identifying code details and citations for GitHub project**
>
> [DCVC/test_video.py at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/blob/main/test_video.py)
>
> **Providing a detailed how-to with mixed language answer**
>
> To approach this, I’ll provide citations where needed but won’t include extras like retraining details. I can offer a dual-stream method like "thumbnail I" and full-res P-frame approximations. The response will describe a low-quality bootstrap for I-frames and P-frames, mixed in Chinese and English. Should also mention "reference another issue" for context. Key details: adjust QP, stagger encoding, and tweak frame scheduling.
>
> **Refining answer and including necessary citations**
>
> I need to include citations in my final answer, possibly from sources like the DCVC-RT paper, specifically about rate control and QP, along with hierarchical QC and integer consistency. I'll also reference lines 443-444 for packet replacement consistency. I must mention the `reset_interval` setting and look into shift_qp in the video model.
>
> **Investigating citations, code, and cross-device consistency**
>
> [DCVC/src/models/video_model.py at main · microsoft/DCVC · GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py)
>
> **Summarizing key points to include in the final answer**
>
> I need to include references to specific lines in the repo, such as the ones about `curr_qp` and rate control via QP (lines 1676, 1762-1767/1777, and 284-287). I'll also mention the bitrate range (lines 392-393). I'll clarify details about `Force_intra_period` and suggest longer GOP for weak networks, but potential downsides of frequent I-frames and DPB drift. I'll reference refresh size for packet loss scenarios.
>
> **Clarifying QP schedule and citing sources**
>
> I'll explain the per-frame QP scheduling and how QP impacts bitrate in DCVC-RT. For example, with 30fps and weak network conditions (300kbps), I'll mention starting QP values and adjustments based on BWE. I'll emphasize that lower QP = lower bitrate. It seems we may want to cite sources like arxiv, though caution is needed for their authority.
>
> Thought for 1m 23s

我會把它寫成「可以直接改 DCVC-RT pipeline 的工程方案」，不是只講概念。背景我會沿用你前面提到的：4-core UE NPU inference 來不及、GOP=15、RX buffer 1–2 sec、弱網下 I/LTR 可能晚到，導致後續 P-frame 即使到了也不能 decode。

我目前看到 repo 的可直接切入點是 `test_video.py` 的 frame loop：I-frame 分支會 `i_frame_net.compress()` 後清 DPB 並把 reconstructed I 放進 P-frame DPB；P-frame 分支則用 `shift_qp(args['qp_p'], fa_idx)` 算 per-frame QP，再把 `curr_qp` 寫進 bitstream header。這表示你可以先做「外層排程 / rate-control / packet pacing」，不用先改神經網路本體。

關鍵限制也很清楚：DCVC-RT 的 P-frame DPB size 是 1，P-frame decode 會更新 DPB；因此你不能隨便讓 RX 「少 decode 一張 P 但繼續 decode 下一張 P」，否則 ctx/ctx_t 會立刻不一致。弱網策略要以「reference chain 不要斷」為第一原則。

下面我把 6 個策略改成 **DCVC-RT 可落地的做法**。核心原則只有一個：

```text
弱網下不要追求「每張 frame 都漂亮」
而是要保證：
1. reference frame 準時到
2. TX/RX DPB reference chain 一致
3. 大 I-frame 不要一次塞爆 RLC/PDCP queue
4. P-frame 不要依賴一個還沒到的 I/LTR/reference
```

DCVC-RT repo 本身已經支援 wide bitrate range 與透過 QP 做 rate control；官方 README 也明確說它支援「single model continuous bitrate adjustment」和因應 dynamic network conditions 的 QP rate control。([GitHub](https://github.com/microsoft/dcvc)) 但官方 test pipeline 是離線測試，不是 weak-network streaming，所以你要加的是 **外層 streaming controller**。

---

# 0. 先認清 DCVC-RT 的 weak-network 痛點

官方 `test_video.py` 的 I-frame path 是：

```text
if frame_idx == 0 or intra_period hit:
    encoded = i_frame_net.compress(...)
    p_frame_net.clear_dpb()
    p_frame_net.add_ref_frame(None, encoded['x_hat'])
```

也就是 I-frame decode 後會直接成為 P-frame 的 reference 起點。([GitHub](https://github.com/microsoft/DCVC/blob/main/test_video.py))

P-frame path 則是：

```text
curr_qp = p_frame_net.shift_qp(args['qp_p'], fa_idx)
encoded = p_frame_net.compress(x_padded, curr_qp)
```

而且 `curr_qp` 會被寫進 bitstream，RX 端讀出同一個 QP 後再 decompress。([GitHub](https://github.com/microsoft/DCVC/blob/main/test_video.py))

所以你可以在 **不改 model 的前提下** 先做：

```text
per-frame QP scheduling
+ frame dependency scheduling
+ packet pacing
+ deadline-based dropping / delaying
+ low-rate bootstrap I
```

比較危險的是：**不能讓 RX 少 decode 某張 reference P，然後繼續 decode 下一張 P。**  
因為 `DMC` 的 DPB size 是 1，P-frame decode 會用目前 DPB 產生 context，再把 reconstructed result 加回 DPB。([GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py)) 一旦 TX/RX DPB 不一致，後面 `ctx/ctx_t` 就會不一致，entropy decode 和 reconstruction 都會出問題。P-frame decompress 也確實會用 DPB feature 產生 `ctx_t`/`ctx`，最後更新 DPB。([GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py))

---

# 1. 低品質但準時的 bootstrap I：怎麼做？

你的問題是 I-frame 太肥，造成：

```text
I-frame burst
   ↓
RLC/PDCP queue delay
   ↓
I/LTR 晚到
   ↓
後面 P-frame 即使到了也不能 decode
   ↓
RX buffer 1–2 sec 也救不了
```

所以第一步不是讓 I-frame 變漂亮，而是讓它 **準時到並可建 DPB**。

## 1.1 最簡單版本：固定使用低 bitrate I 作為 bootstrap

把第一張 I 改成「低 rate anchor」：

```python
if is_i_frame:
    curr_qp = rc.select_bootstrap_i_qp(
        bwe_kbps=bwe_est,
        deadline_ms=startup_deadline_ms,
        target_bits=target_i_bits,
    )
    encoded = i_frame_net.compress(x_padded, curr_qp)
    p_frame_net.clear_dpb()
    p_frame_net.add_ref_frame(None, encoded["x_hat"])
```

你要改的位置就是官方 `test_video.py` 裡這段：

```python
encoded = i_frame_net.compress(x_padded, args['qp_i'])
p_frame_net.clear_dpb()
p_frame_net.add_ref_frame(None, encoded['x_hat'])
```

官方現在是吃固定 `args['qp_i']`。你要把它改成 per-frame dynamic `curr_qp_i`。([GitHub](https://github.com/microsoft/DCVC/blob/main/test_video.py))

建議先做 lookup table：

```text
I_QP -> I_bits_360p / I_bits_540p / I_bits_720p / I_bits_1080p
P_QP -> P_bits by motion class
```

不要用傳統 H.264/H.265 QP 直覺。對 DCVC-RT 你應該直接量：

```text
for qp in 0..63:
    encode I
    record bitstream size
    record PSNR/VMAF/LPIPS
```

然後選「可以在 deadline 前送完」的 QP。

---

## 1.2 更實用版本：bootstrap I 不追求 full-res

弱網啟動時可以先用：

```text
540p 或 720p low-rate I
→ 建立低解析 DPB
→ 先讓畫面開始播
→ 等 bandwidth 穩定後，再送 full-res re-anchor I
```

但注意：**DCVC-RT P-frame 不能直接拿 540p I 當 1080p P 的 DPB reference。**  
因為 SPS 裡 height/width 會決定 decode shape，P-frame DPB 也必須同 resolution。官方 bitstream 也會寫 SPS，包括 height/width、entropy coder part、use_ada_i 等。([GitHub](https://github.com/microsoft/DCVC/blob/main/test_video.py))

所以你要做成兩段：

```text
Phase 0: 低解析 stream
  I_540p -> P_540p -> P_540p ...

Phase 1: bandwidth 夠了
  full-res I_1080p re-anchor
  clear DPB
  P_1080p -> P_1080p ...
```

不要混用不同解析度 DPB。

---

# 2. P-frame 不要立刻最高 QP：怎麼做？

你現在的直覺可能是：

```text
I 低品質
P 下一張開很高品質補回來
```

但這很容易把 burst 從 I-frame 搬到 P1：

```text
I 變小
P1 爆大
P1 晚到
後面 P2/P3 還是卡住
```

所以應該做 **P-frame ramp-up**：

```text
Frame 0: I_low, 準時建 DPB
Frame 1: P_low/medium, 不要爆
Frame 2: P_medium
Frame 3: P_medium+
Frame 4+: 根據 bandwidth 慢慢拉高
```

官方 P-frame 原本是：

```python
fa_idx = index_map[frame_idx % 8]
curr_qp = p_frame_net.shift_qp(args['qp_p'], fa_idx)
encoded = p_frame_net.compress(x_padded, curr_qp)
```

其中 `index_map = [0, 1, 0, 2, 0, 2, 0, 2]`，而 `DMC.shift_qp()` 會再加上 `qp_shift`，所以你的 base QP 還會被 frame-level offset 改動。([GitHub](https://github.com/microsoft/DCVC/blob/main/test_video.py))

你應該改成：

```python
fa_idx = index_map[frame_idx % 8]

base_qp_p = rc.select_p_qp(
    frame_idx=frame_idx,
    frames_since_last_i=frames_since_last_i,
    bwe_kbps=bwe_est,
    tx_queue_bits=tx_queue_bits,
    deadline_ms=frame_deadline_ms,
    is_reference=True,
)

curr_qp = p_frame_net.shift_qp(base_qp_p, fa_idx)
encoded = p_frame_net.compress(x_padded, curr_qp)
```

一個簡單 ramp schedule：

```python
def select_p_qp(frames_since_i, q_boot, q_target):
    # 注意：q 的方向請以你實測 bit table 為準
    # 不要一開始就跳到最高 rate
    ramp = [0, 2, 4, 6, 8]
    step = ramp[min(frames_since_i - 1, len(ramp) - 1)]
    return min(q_boot + step, q_target)
```

視覺上是這樣：

```text
Bad:
I_low ── P_high ── P_high ── P_high
        ↑ new burst

Better:
I_low ── P_low ── P_mid ── P_mid+ ── P_target
```

---

# 3. Deadline-based QP control：怎麼做？

弱網不能只看平均 bitrate，要看 **這張 frame 會不會準時到**。

你要替每張 frame 算：

```text
frame_budget_bits =
    estimated_goodput_bits_per_sec
    × remaining_time_to_deadline_sec
    − current_tx_queue_bits
    − safety_margin_bits
```

也就是：

```python
def compute_budget_bits(now_ms, display_time_ms, decode_margin_ms,
                        bwe_bps, tx_queue_bits, safety=0.75):
    deadline_ms = display_time_ms - decode_margin_ms
    remaining_sec = max(0, (deadline_ms - now_ms) / 1000)
    raw_budget = bwe_bps * remaining_sec - tx_queue_bits
    return max(0, int(raw_budget * safety))
```

然後用 lookup table 選 QP：

```python
def select_qp_by_deadline(frame_type, resolution, motion_class, budget_bits):
    candidates = qp_table[frame_type][resolution][motion_class]

    # candidates: [(qp, expected_bits, expected_quality), ...]
    feasible = [c for c in candidates if c.expected_bits <= budget_bits]

    if feasible:
        return best_quality(feasible).qp

    return lowest_rate_qp(candidates).qp
```

整體 controller：

```text
Input:
  BWE estimate
  TX queue length
  frame display deadline
  decode latency estimate
  frame type: I/P/reference/non-reference
  predicted bits table

Output:
  qp_i / qp_p
  whether to encode
  whether to skip / freeze
  packet priority
  pacing rate
```

比較完整的 pseudo-code：

```python
for frame in capture_frames:
    now = clock.now_ms()

    display_time = stream_start_ms + frame.poc * frame_interval_ms
    budget = compute_budget_bits(
        now_ms=now,
        display_time_ms=display_time,
        decode_margin_ms=decode_margin_ms,
        bwe_bps=bwe_est.bps,
        tx_queue_bits=pacer.queue_bits(),
        safety=0.70,
    )

    if frame.is_i:
        qp = rc.select_i_qp(budget, content_complexity)
        encoded = i_frame_net.compress(x, qp)
        priority = "REFERENCE_CRITICAL"

    else:
        if not ref_chain.ready:
            # reference 還沒送完，後面 P 不要繼續塞
            hold_or_encode_lower_priority(frame)
            continue

        qp_base = rc.select_p_qp(
            budget=budget,
            frames_since_i=frames_since_i,
            motion=motion_score,
            ref_importance=True,
        )
        qp = p_frame_net.shift_qp(qp_base, fa_idx)
        encoded = p_frame_net.compress(x, qp)
        priority = "REFERENCE" if is_ref_p else "DISPLAY_ONLY"

    pacer.enqueue(encoded.bit_stream, priority, deadline=display_time)
```

重點：**如果 I 或 reference P 還沒送完，不要再把後面 dependent P 大量塞進 queue。**  
你前面遇到的問題就是「後面 non-reference P 到了，但 I/LTR 還沒到」，這些後面 P 其實只是增加 queue pressure。

---

# 4. Sender pacing：怎麼做？

這個最容易先做，而且不用改 model。

現在 bad case 是：

```text
time →
[I I I I I I I I I I I I][P][P][P][P]
 huge burst
```

你要改成 token bucket pacing：

```text
time →
[I1][I2][P1][I3][P2][I4][P3]...
```

但要注意：**如果 DCVC-RT bitstream 必須完整 frame 才能 decode，pacing 不能讓 RX 更早 decode I。**  
pacing 的用途是避免 TX 一次把 I-frame 塞爆 RLC/PDCP queue，降低 queueing delay。

## 4.1 Packetizer

先把 frame bitstream 切 chunk：

```python
def packetize_frame(frame_id, bitstream, chunk_size=1000):
    packets = []
    for offset in range(0, len(bitstream), chunk_size):
        packets.append(Packet(
            frame_id=frame_id,
            offset=offset,
            data=bitstream[offset:offset+chunk_size],
            is_last=(offset + chunk_size >= len(bitstream)),
        ))
    return packets
```

## 4.2 Pacer

```python
class TokenBucketPacer:
    def __init__(self, rate_bps, bucket_bits):
        self.rate_bps = rate_bps
        self.bucket_bits = bucket_bits
        self.tokens = bucket_bits
        self.last_time = now()

    def update(self):
        dt = now() - self.last_time
        self.tokens = min(self.bucket_bits, self.tokens + self.rate_bps * dt)
        self.last_time = now()

    def can_send(self, packet):
        self.update()
        return self.tokens >= packet.size_bits

    def send(self, packet):
        self.tokens -= packet.size_bits
        network_send(packet)
```

## 4.3 Priority queue

```text
Priority 0: SPS / headers / I-frame / refresh tile / LTR
Priority 1: reference P
Priority 2: normal P
Priority 3: enhancement / visual detail
```

在弱網時：

```python
if pacer.backlog_deadline_miss():
    drop_or_delay(priority=3)

if reference_not_delivered():
    stop_sending_new_dependent_p()
```

這點很重要：不要讓 non-reference P 搶掉 I/LTR 的空口資源。

---

# 5. Base/enhancement I-frame 分層：怎麼做？

這要分三個等級。

---

## 5.1 Level 0：不改 model 的假分層，最推薦先做

這不是 true scalable coding，而是 streaming layer 分層：

```text
I_base:
  low-QP / low-bitrate / 必送 / 準時到
  目的：建立 DPB

I_refine:
  之後 bandwidth 夠時送一個更高品質 re-anchor I
  目的：重設 DPB，提高後續 P 品質
```

流程：

```text
t=0:
  send I_base
  RX decode I_base
  P-frame chain starts

t=500ms~2s:
  if bandwidth stable:
      send I_refine as new I
      RX decode I_refine
      clear DPB
      future P depends on I_refine
```

它不是同一張 I 的 enhancement，但工程上安全，因為每次 I 都會 clear DPB 並重新 anchor。官方 I-frame path 本來就是 `clear_dpb()` 再 `add_ref_frame()`。([GitHub](https://github.com/microsoft/DCVC/blob/main/test_video.py))

優點：

```text
不用改 neural model
不用 partial decode
不會造成 TX/RX DPB 不一致
```

缺點：

```text
會有一次畫質跳變
I_refine 仍然是 I，只是可選擇晚點送
```

---

## 5.2 Level 1：雙 stream / simulcast

做兩條 DCVC-RT stream：

```text
Stream A: low-res / low-rate / mandatory
Stream B: high-res / high-rate / optional
```

RX 行為：

```text
如果 B 還沒到：
    顯示 A upsample
如果 B 準時到：
    切到 B
```

這比較像 WebRTC simulcast，不是單一 bitstream scalability。

```text
Low-res DCVC:
I540 -> P540 -> P540 -> P540

High-res DCVC:
I1080 -> P1080 -> P1080
```

不要讓 1080p P 依賴 540p I。這兩條 DPB 是分開的。

---

## 5.3 Level 2：真正的 scalable neural I-frame，需要改 model / retrain

你可能會想：

```text
把 I-frame y_hat 分成 base channels + enhancement channels
base 先 decode
enhancement 晚點補
```

概念上可以，但 DCVC-RT 現成 `DMCI` 不是這樣訓練的。I-frame 的 y latent 即使分 channel / tile，也不代表「前半可以獨立重建可用畫面」。如果要真做，需要改成：

```text
Encoder:
  y_base, y_enh = split(y)

Decoder:
  x_base = dec_base(y_base)
  x_refined = dec_enh(y_base, y_enh)

Loss:
  L = R_base + R_enh
      + λ_base * distortion(x_base, x)
      + λ_enh * distortion(x_refined, x)
      + temporal_ref_loss
```

bitstream：

```text
I_base NAL:
  z_base + y_base
  deadline critical

I_enh NAL:
  z_enh + y_enh
  optional
```

最重要的是：**P-frame 只能依賴 RX 一定已經有的 reference version。**

錯誤設計：

```text
TX 用 enhanced I 當 reference encode P
RX 只有 base I
→ P decode ctx/ctx_t 不一致
→ drift / corrupt
```

正確設計：

```text
ref_version 0 = base I
P1/P2/P3 encode against base I

等 RX 確認 enhanced I 到了：
ref_version 1 = enhanced I
之後 P 才 encode against enhanced I
```

如果沒有 feedback / NACK，就不要讓 P 依賴 enhancement。

---

# 6. Intra / region refresh 取代頻繁 full I：怎麼做？

DCVC-RT 官方沒有傳統 codec 那種 slice-level intra refresh。`force_intra_period` 只會控制 full I-frame 週期；命中 intra period 時仍然是 full I，並且 clear DPB。([GitHub](https://github.com/microsoft/DCVC/blob/main/test_video.py))

但你可以做一個 **application-layer region refresh**。

## 6.1 最小可行設計：ROI tile intra refresh

假設畫面是 streamer sitting on seat，重要區域是臉 / 上半身。不要整張 full I，改成：

```text
Frame 0:
  full low-rate I

Frame 10:
  face ROI intra refresh

Frame 20:
  background ROI refresh

Frame 30:
  full low-rate re-anchor only if drift too large
```

做法：

```text
TX:
  1. 從原始 frame crop ROI
  2. 用 DMCI image model encode ROI as small I tile
  3. 發送 REFRESH_TILE NAL
  4. TX 自己 decode ROI tile
  5. composite 到 TX reference frame
  6. reset feature
  7. 後續 P 用更新後 reference encode

RX:
  1. 收到 REFRESH_TILE
  2. decode ROI tile
  3. composite 到 RX reference frame 同一位置
  4. reset feature
  5. 後續 P 用更新後 reference decode
```

示意：

```text
Current DPB ref:
+----------------------+
|                      |
|      old face        |
|                      |
+----------------------+

Refresh tile:
        +------+
        | face |
        +------+

After composite:
+----------------------+
|                      |
|      new face        |
|                      |
+----------------------+
```

pseudo-code：

```python
def apply_refresh_tile_to_dpb(p_frame_net, tile_x, tile_y, tile_xhat):
    ref = p_frame_net.dpb[0]

    if ref.frame is None:
        # 如果現在只有 feature，先用 recon_generation_net 轉回 frame
        p_frame_net.prepare_feature_adaptor_i(last_qp)

    ref.frame[:, :, tile_y:tile_y+h, tile_x:tile_x+w] = tile_xhat
    ref.feature = None  # force apply_feature_adaptor() from frame next time
```

這裡用到 DCVC-RT 既有機制：如果 DPB 裡 feature 是 `None`，`apply_feature_adaptor()` 會從 DPB frame 經 `pixel_unshuffle` 和 `feature_adaptor_i` 重新產生 feature。([GitHub](https://github.com/microsoft/DCVC/blob/main/src/models/video_model.py))

## 6.2 但是要加 ref_version

這個非常重要。你要在每個 P-frame header 裡放：

```text
depends_on_ref_version
```

例如：

```text
I0 creates ref_version = 0
RefreshTile face creates ref_version = 1
P11 depends_on_ref_version = 1
```

RX 如果還沒收到 refresh tile，就不能 decode 依賴 version 1 的 P-frame。

```python
if packet.nal_type == "P":
    if rx.ref_version < packet.depends_on_ref_version:
        hold(packet)
    else:
        decode(packet)
```

沒有這個版本管理，你會產生 TX/RX reference mismatch。

---

# 7. 針對你現在 6-thread / 6 GOP parallel 的問題

你現在做法是：

```text
一次開 6 threads
同時 encode 6 個 GOP
RX buffer 1–2 sec
等一批 GOP 到了再 decode
```

這會造成一個副作用：

```text
6 個 GOP 的 I-frame 幾乎同時產生
→ 6 個大 I-frame 同時進 network queue
→ burst 更嚴重
```

我會改成：

```text
不要同時送 6 個 GOP 的 I
可以同時 inference，但送出順序要 dependency-aware pacing
```

也就是 encode pipeline 和 transmit pipeline 分離：

```text
Encode workers:
  GOP0 I/P/P/P...
  GOP1 I/P/P/P...
  GOP2 I/P/P/P...

Network scheduler:
  先送 GOP0 bootstrap I
  再送 GOP0 early P
  GOP1 I 要 stagger，不要跟 GOP0 I 撞在一起
  non-reference P 低優先權
```

示意：

```text
Bad TX order:
GOP0-I GOP1-I GOP2-I GOP3-I GOP4-I GOP5-I P P P

Better TX order:
GOP0-Ibase GOP0-P1 GOP1-Ibase GOP0-P2 GOP1-P1 GOP2-Ibase ...
```

但更理想的是不要讓 6 個 GOP 互相獨立成 6 個 I burst。你可以改成：

```text
長 GOP / single initial I
+ rolling refresh
+ deadline QP
```

因為你是 10 秒以下影片，弱網時 full I 的數量越少越好。

---

# 8. 我建議你的實作順序

## Phase 1：不用改 model，最快能看到效果

做這四個：

```text
1. I-frame QP lookup table
2. P-frame ramp-up QP
3. token-bucket pacing
4. dependency-aware scheduler
```

你要改的主要是 `test_video.py` 外層 frame loop：

```python
# 原本
encoded = i_frame_net.compress(x_padded, args['qp_i'])

# 改成
curr_qp_i = rc.select_i_qp(...)
encoded = i_frame_net.compress(x_padded, curr_qp_i)
```

```python
# 原本
curr_qp = p_frame_net.shift_qp(args['qp_p'], fa_idx)

# 改成
base_qp_p = rc.select_p_qp(...)
curr_qp = p_frame_net.shift_qp(base_qp_p, fa_idx)
```

因為官方 bitstream 已經會把 `curr_qp` 寫進 frame，decode 端會讀 `qp` 後丟給 `i_frame_net.decompress()` 或 `p_frame_net.decompress()`，所以只要 bitstream header 正確，RX 可以跟上 per-frame QP。([GitHub](https://github.com/microsoft/DCVC/blob/main/test_video.py))

---

## Phase 2：改善 I burst

做：

```text
1. bootstrap I + delayed refine I
2. GOP I stagger
3. reference-critical packet priority
```

這個不用動 neural model，只改 streaming scheduler。

---

## Phase 3：真正 weak-network robust NVC

做：

```text
1. ROI refresh tile NAL
2. ref_version tracking
3. optional enhancement layer
4. ACK/feedback-assisted reference switching
```

如果沒有 ACK/NACK， enhancement 只能當 display enhancement，不能讓後續 P 依賴它。

---

# 9. 最推薦你的 baseline 設計

我會先做這個：

```text
Startup:
  Frame 0:
    low-rate I, must arrive before playback start

Early playback:
  Frame 1~5:
    low/medium P, no high QP burst

Stable:
  Frame 6+:
    deadline-based QP

Weak network:
  only send reference-critical frames
  drop/delay enhancement/non-ref visual details

Refresh:
  no periodic full I every 15 frames
  use low-rate re-anchor I every 1~2 sec only if needed
  later add ROI refresh tile
```

簡化 architecture：

```text
                 ┌────────────────────┐
Raw frames ─────▶│ DCVC-RT encoder     │
                 │ I / P compress      │
                 └─────────┬──────────┘
                           │ bitstream + qp + dependency
                           ▼
                 ┌────────────────────┐
                 │ Rate Controller     │
                 │ - BWE estimate      │
                 │ - deadline budget   │
                 │ - QP selection      │
                 └─────────┬──────────┘
                           ▼
                 ┌────────────────────┐
                 │ Dependency Scheduler│
                 │ - ref_version       │
                 │ - hold dependent P  │
                 │ - prioritize I/LTR  │
                 └─────────┬──────────┘
                           ▼
                 ┌────────────────────┐
                 │ Token Bucket Pacer  │
                 │ - no I burst        │
                 │ - packet priority   │
                 └─────────┬──────────┘
                           ▼
                         Network
                           ▼
                 ┌────────────────────┐
                 │ RX reorder buffer   │
                 │ - wait dependency   │
                 │ - decode deadline   │
                 └─────────┬──────────┘
                           ▼
                 ┌────────────────────┐
                 │ DCVC-RT decoder     │
                 │ - DPB update        │
                 │ - ctx/ctx_t rebuild │
                 └────────────────────┘
```

---

# 10. 一句話總結

你現在要先避免「I/LTR/reference 晚到」。最安全的工程路線是：

```text
low-rate bootstrap I
+ P-frame ramp-up
+ deadline-based QP
+ sender pacing
+ dependency-aware packet scheduler
```

等這個穩了，再做：

```text
delayed refine I
+ ROI refresh tile
+ ref_version 管理
```

不要一開始就改 DCVC-RT latent / 4-pass / scalable y_hat，因為那會牽涉 retraining，而且一不小心就會讓 TX/RX DPB reference 不一致。

---

**Sources:**

- [GitHub - microsoft/DCVC: Deep Contextual Video Compression · GitHub](https://github.com/microsoft/dcvc)



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)
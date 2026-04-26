# Bursty Traffic 5G Handling

**User:** Anonymous  
**Created:** 4/25/2026 14:58:48  
**Updated:** 4/25/2026 14:59:26  
**Exported:** 4/26/2026 22:54:19  
**Link:** [https://chatgpt.com/c/69ec65f6-3900-83e8-ba22-32a16d4c9bca](https://chatgpt.com/c/69ec65f6-3900-83e8-ba22-32a16d4c9bca)  

## Prompt:
2026/4/25 下午2:58:45

How to deal with Bursty traffic on 5G
Without stall latency

## Response:
2026/4/25 下午2:58:49

> Thought for 4s

我會把它當成「UE 上的 DCVC-RT / AI codec 送到 5G uplink 時，如何把 I/A frame burst 攤平，又不讓播放端 stall」來回答；重點會放在可落地的 pacing、deadline、buffer 與 5G QoS/L2 配合。

核心原則：

**不要讓 codec 產生的 burst 直接進 5G modem / PDCP / RLC buffer。**  
要在 application / RTP / sender side 先做 **deadline-aware pacing + priority scheduling**。

```text
DCVC-RT encoder
   │
   │ huge I / Anchor burst
   ▼
[Deadline-aware pacer]  ← 根據 5G uplink rate / BSR / RTT / loss 調速
   │
   ├─ critical: I / Anchor / base packets
   ├─ normal: P-frame important tiles
   └─ discardable: enhancement / late packets
   ▼
RTP / UDP / QUIC DATAGRAM
   ▼
5G PDCP/RLC/MAC
```

## 1. 先接受一個物理事實

沒有額外 buffer、沒有降碼率、沒有丟資料、沒有提前送，**burst traffic 不可能零 stall**。

如果某一瞬間要送：

```text
I-frame = 800 kbit
5G uplink available rate = 2 Mbps
```

那光送完 I-frame 就要：

```text
800 kbit / 2 Mbps = 400 ms
```

若你的 playout deadline 只有 100 ms，一定 stall 或 late。

所以解法只能是下面幾種組合：

```text
1. 提前送
2. 攤平送
3. 降低 burst size
4. 重要資料優先送
5. 太晚的資料直接丟
6. 用小 buffer 換穩定
```

---

## 2. Sender pacing：不要一次把 I/A frame 灌進 modem

錯誤做法：

```text
time →
I-frame burst: ████████████████████████
P-frame:                         ██ ██ ██
```

這會造成：

```text
App socket buffer 爆
PDCP / RLC buffer 排隊
HARQ / RLC retransmission 延遲
之後的 P-frame 也被卡住
```

正確做法：

```text
time →
I-frame paced: ███ ███ ███ ███ ███
P-frame:          ██   ██   ██
```

你需要一個 **leaky bucket / token bucket pacer**：

```text
send_budget += estimated_uplink_rate * Δt

while send_budget > packet_size:
    send highest-priority packet before deadline
    send_budget -= packet_size
```

重點是：  
**I-frame 不可以一次送完，而是切成多個 packet，在 deadline 內逐步送。**

---

## 3. Deadline-based packet scheduler

每個 packet 都要有：

```text
frame_id
frame_type: I / A / P
dependency_level
decode_deadline
importance_score
size
```

scheduler 每次選 packet 時，不是 FIFO，而是：

```text
priority = importance / remaining_time
```

簡化規則：

```text
I / Anchor packet > P reference packet > normal P packet > enhancement packet
```

如果 packet 已經來不及：

```text
now + estimated_tx_time > decode_deadline
```

就不要送了。  
晚到的 video packet 只會增加 queueing delay，對畫面沒有幫助。

---

## 4. 對 DCVC-RT：I / Anchor 要做「可預測大小」

你現在最大的問題是：

```text
I / A frame size unpredictable
→ bursty traffic
→ 5G uplink queue delay
→ stall
```

所以 I/A 不能只看 PSNR，要加上 **size cap**。

例如：

```text
I-frame budget: max 150 kbit
Anchor-frame budget: max 60 kbit
P-frame budget: max 20 kbit
```

encoder 端 QP control 不要只根據畫質，而是：

```text
target_bits = min(visual_target_bits, deadline_budget_bits)
```

也就是：

```text
available_bits_before_deadline
= estimated_uplink_rate × remaining_time
```

若 I-frame 超過 budget：

```text
提高 QP
降低解析度
降低 latent channels
只送低品質 bootstrap I
用 ROI / center-region 優先
```

---

## 5. Bootstrap I：低品質但準時

對弱網不要送「漂亮但晚到的 I-frame」。

應該送：

```text
small I-frame first
```

例如：

```text
I0-base:
  low resolution
  high QP
  only essential latent
  must arrive before playback starts

I0-enhancement:
  optional
  late arrival can drop
```

即使你說 RX 端必須完整收到 I/A 才能 decode，那也代表：

**I/A 本身必須設計成小而可準時，不應該依賴 enhancement。**

所以你的版本可以變成：

```text
I/A is complete but low-quality
P-frame gradually improves quality
```

不是：

```text
I/A base + enhancement
```

而是：

```text
complete low-bit I/A + later P recover detail
```

---

## 6. P-frame 不要立刻最高 QP / 最低品質

你提到：

```text
I frame QP42
下一張 P frame QP63
```

這會有副作用：

```text
I 很肥
P 太爛
motion/residual 補不起來
reference quality 突然斷層
後續 frame prediction unstable
畫質 pump / flicker
```

比較好的方式是 ramp：

```text
I:   QP 50
P1:  QP 55
P2:  QP 58
P3:  QP 60
P4:  QP 62
```

或反過來，在 I 後面幾張 P 稍微給多一點 bits，讓 reference 穩定：

```text
I:   small but acceptable
P1:  medium
P2:  medium
P3+: low
```

---

## 7. GOP / Anchor 設計：避免所有 UE 同時爆

你的結構：

```text
I A P P P A P P P A P P P ...
```

可以，但要注意 **I/A 不能同步爆發**。

如果你一次開 6 個 GOP thread，會變成：

```text
GOP1: I ---- A ---- A
GOP2: I ---- A ---- A
GOP3: I ---- A ---- A
GOP4: I ---- A ---- A
GOP5: I ---- A ---- A
GOP6: I ---- A ---- A
```

這會讓 TX 在同一時間拿到 6 個 I/A。

應改成 staggered GOP：

```text
GOP1: I ---- A ---- A
GOP2:   I ---- A ---- A
GOP3:     I ---- A ---- A
GOP4:       I ---- A ---- A
```

也就是：

```text
parallel inference 可以保留
但 network release time 要錯開
```

encoder 完成不等於立刻送出。

---

## 8. 5G uplink 側要避免 bufferbloat

如果 app 一直塞 UDP packet，5G modem 可能排隊：

```text
App queue
Socket queue
PDCP queue
RLC queue
MAC queue
```

queue 一深，latency 會爆。

所以 sender 要控制：

```text
bytes_in_flight < latency_budget × estimated_rate
```

例如：

```text
latency_budget = 100 ms
uplink_rate = 2 Mbps

max_inflight = 2 Mbps × 0.1s = 200 kbit = 25 KB
```

超過 25 KB 就不要繼續塞。

---

## 9. RLC mode 選擇

低延遲 video / AI codec 通常：

```text
RLC UM > RLC AM
```

因為 RLC AM retransmission 可能造成 head-of-line blocking。

建議：

```text
critical I/A:
  可以考慮更強保護 / duplication / lower MCS / small packet

normal P:
  RLC UM
  late packet drop

enhancement:
  best effort
```

如果所有資料都走 reliable retransmission，弱網時會變成：

```text
不掉包，但全部晚到
```

對 real-time video 反而更糟。

---

## 10. 具體可實作架構

```text
                 ┌────────────────────┐
                 │ DCVC-RT Encoder     │
                 │ I / A / P frames    │
                 └─────────┬──────────┘
                           │
                           ▼
                 ┌────────────────────┐
                 │ Packetizer          │
                 │ split into chunks   │
                 └─────────┬──────────┘
                           │
                           ▼
┌────────────────────────────────────────────────┐
│ Deadline-aware Pacer                            │
│                                                │
│ input:                                         │
│ - estimated uplink rate                         │
│ - frame deadline                                │
│ - packet importance                             │
│ - current queue depth                           │
│                                                │
│ actions:                                       │
│ - pace                                         │
│ - prioritize                                   │
│ - drop late packets                             │
│ - cap I/A burst                                 │
└──────────────────────┬─────────────────────────┘
                       │
                       ▼
              ┌─────────────────┐
              │ RTP / UDP        │
              └─────────────────┘
                       │
                       ▼
              ┌─────────────────┐
              │ 5G modem         │
              │ PDCP/RLC/MAC     │
              └─────────────────┘
```

---

## 11. 最推薦你的策略組合

針對你的 DCVC-RT + 5G + no ACK/NACK：

```text
1. I/A frame 設 hard bit budget
2. I/A 完整但低品質，不追求漂亮
3. P-frame 做 quality ramp，不要 I 後面立刻 QP63
4. 多 GOP inference 可以並行，但 network release 要 stagger
5. App side 做 token-bucket pacing
6. 依 deadline drop late packet
7. bytes_in_flight 控制在 latency_budget × estimated_rate
8. I/A packet 用最高 priority
9. P packet 可丟，避免拖累後續 frame
10. 避免 RLC AM 對 real-time stream 造成 HOL blocking
```

一句話：

**不要讓 5G 去消化 burst；要在 codec sender 端把 burst 變成 deadline-aware smooth flow。**



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)
# DCVC-RT on Android (MediaTek D9400 GPU): Implementation Plan for Claude Code

## Key Architecture Findings

### DCVC-RT Module Breakdown

Based on the DCVC-RT paper (CVPR 2025) and codebase analysis, the codec consists of these neural network modules (per-frame, for P-frames):

| Module | Role | Latency (A100 1080p) | TFLite Subgraph |
|--------|------|---------------------|-----------------|
| **Feature extractor** | Extracts temporal features from prev reconstructed frame + propagated features | ~1.2 ms | `feature_extractor.tflite` |
| **Contextual encoder** | Encodes current frame conditioned on temporal context → latent `y` at 1/8 scale | ~1.8 ms | `contextual_encoder.tflite` |
| **Entropy model** (hyperprior + two-step) | Estimates probability distributions for `z` (hyperprior) and `y` (latent) | ~2.1 ms | `entropy_model_hyper.tflite` + `entropy_model_prior.tflite` |
| **Contextual decoder** | Decodes quantized latent `ŷ` conditioned on temporal context | ~1.5 ms | `contextual_decoder.tflite` |
| **Reconstruction generation** | Produces reconstructed frame from decoded features | ~1.2 ms | `reconstruction_gen.tflite` |

Additionally, for the I-frame (intra) codec:
| Module | TFLite Subgraph |
|--------|-----------------|
| **Intra encoder** | `intra_encoder.tflite` |
| **Intra decoder** | `intra_decoder.tflite` |
| **Intra entropy model** | `intra_entropy_model.tflite` |

### You Are Correct: rANS Encoder/Decoder Is C++ Only

The entropy coding layer (rANS — range Asymmetric Numeral System) is **NOT a neural network** and **cannot be converted to TFLite**. It is a deterministic algorithm that:
- Takes probability distributions (from the entropy model NN) + quantized symbols
- Produces a compressed bitstream (encoder) or recovers symbols (decoder)

This MUST be implemented in C++ on the CPU. The DCVC family repos (DCVC-B, DCVC-DC) all include a `src/cpp/` directory with the entropy coding C++ implementation that gets compiled and called via Python bindings. For Android, you'll need to port or rewrite this as a native C++ library.

### TFLite GPU Delegate Compatibility

The Dimensity 9400's **Immortalis-G925 GPU** supports:
- OpenCL 3.0 ✓ (TFLite GPU delegate uses OpenCL on Android)
- OpenGL ES 3.2 ✓ (fallback for GPU delegate)
- Vulkan 1.3/1.4 ✓
- FP16 compute ✓ (~16 TFLOPS FP16)

The TFLite GPU delegate on Android works via **OpenCL** on Mali/Immortalis GPUs. This is well-supported. Java API and C++ API both work. **C++ is recommended** for this project because:
1. You need tight integration with rANS C++ code
2. You need zero-copy buffer passing between TFLite subgraphs
3. You need precise control over GPU delegate lifecycle and EGL context threading
4. WebRTC's native API is C++

---

## Stage 1: Single-Phone Reconstruction Verification App

**Goal**: Verify DCVC-RT TFLite inference correctness on D9400 GPU by running full encode → decode loop on one device.

### Phase 1A: Model Conversion (Python, on workstation)

**Task**: Convert DCVC-RT PyTorch modules to TFLite with GPU-compatible ops.

```
Claude Code tasks:
├── 1A.1: Clone microsoft/DCVC, analyze model architecture
│   ├── Map all nn.Module subclasses in the DCVC-RT video_net.py
│   ├── Identify input/output tensors for each subgraph
│   ├── Document tensor shapes at 360p (start small, NOT 1080p)
│   └── List all custom ops (WSiLU, int16 quantization, etc.)
│
├── 1A.2: Create PyTorch → ONNX export scripts for each subgraph
│   ├── feature_extractor: inputs=[prev_recon(1,3,H/1,W/1), prop_feat(1,C,H/8,W/8)]
│   │                      outputs=[temporal_context(1,C,H/8,W/8)]
│   ├── contextual_encoder: inputs=[frame(1,3,H,W), context(1,C,H/8,W/8)]
│   │                       outputs=[latent_y(1,C,H/8,W/8)]
│   ├── entropy_model_hyper: inputs=[latent_y] → outputs=[z_hat, hyper_params]
│   ├── entropy_model_prior: inputs=[hyper_params, y_hat_step1] → outputs=[prob_params]
│   ├── contextual_decoder: inputs=[y_hat(1,C,H/8,W/8), context(1,C,H/8,W/8)]
│   │                       outputs=[decoded_feat]
│   └── reconstruction_gen: inputs=[decoded_feat] → outputs=[recon_frame(1,3,H,W)]
│   
│   CRITICAL: Handle these conversion blockers:
│   - WSiLU activation: may need custom op or decomposition
│   - Module bank (rate control): export with fixed qp initially
│   - Two-step entropy coding: split into two separate subgraphs
│   - int16 mode: start with fp16, int16 later for cross-device consistency
│
├── 1A.3: ONNX → TFLite conversion
│   ├── Use tf.lite.TFLiteConverter via ONNX-TF bridge
│   ├── OR use ai.google.dev/edge onnx-to-tflite tool
│   ├── Set target_spec.supported_ops = [tf.lite.OpsSet.TFLITE_BUILTINS]
│   ├── Enable fp16 quantization: converter.optimizations = [tf.lite.Optimize.DEFAULT]
│   │                             converter.target_spec.supported_types = [tf.float16]
│   ├── Validate each .tflite with GPU delegate compatibility checker
│   └── If ops unsupported by GPU delegate, flag for CPU fallback partitioning
│
├── 1A.4: Numerical validation on workstation
│   ├── Run PyTorch model on test sequence (UVG dataset, first 10 frames)
│   ├── Run TFLite model (CPU delegate) on same input
│   ├── Compare PSNR: must be within 0.1 dB of PyTorch fp16
│   └── Save reference intermediate tensors for Android-side validation
│
└── 1A.5: Port rANS entropy coder to standalone C++ library
    ├── Extract entropy coding C++ from DCVC repo (src/cpp/)
    ├── Remove Python/PyTorch dependencies
    ├── Create clean C API: rans_encode(symbols, probs) → bitstream
    │                        rans_decode(bitstream, probs) → symbols
    ├── Cross-compile for Android arm64 with NDK
    └── Unit test against PyTorch reference bitstreams
```

### Phase 1B: Android App — Local Reconstruction

**Task**: Android app that reads video frames, runs full DCVC-RT encode+decode on-device, displays reconstructed output.

```
Claude Code tasks:
├── 1B.1: Android project setup (Kotlin + C++ NDK)
│   ├── Min SDK 26, target SDK 34
│   ├── CMakeLists.txt with TFLite C++ library + GPU delegate
│   ├── Dependencies:
│   │   ├── com.google.ai.edge.litert:litert (TFLite runtime)
│   │   ├── com.google.ai.edge.litert:litert-gpu (GPU delegate)
│   │   └── NDK r26+ for arm64-v8a
│   ├── Copy .tflite model files to assets/
│   └── Copy rANS .so library
│
├── 1B.2: TFLite inference pipeline (C++ / JNI)
│   ├── Create DcvcRtCodec class with:
│   │   ├── init(): load all TFLite models, create GPU delegates
│   │   │   CRITICAL: All GPU delegate interpreters must share ONE EGL context
│   │   │   and be called from the SAME thread
│   │   ├── encodeFrame(yuv_frame) → bitstream bytes
│   │   │   1. feature_extractor.Invoke() → temporal_context
│   │   │   2. contextual_encoder.Invoke() → latent_y
│   │   │   3. Quantize y → y_hat (round to nearest int, C++ op)
│   │   │   4. entropy_model_hyper.Invoke() → z_hat, hyper_params
│   │   │   5. entropy_model_prior.Invoke() → probability_params
│   │   │   6. rans_encode(y_hat, prob_params) → bitstream  [C++ CPU]
│   │   │   7. contextual_decoder.Invoke() → decoded_feat  (local recon)
│   │   │   8. reconstruction_gen.Invoke() → recon_frame
│   │   │   9. Update temporal state buffer with recon_frame + prop_feat
│   │   │   Return: bitstream
│   │   ├── decodeFrame(bitstream) → yuv_frame
│   │   │   1. rans_decode(bitstream, ...) → y_hat  [C++ CPU]
│   │   │   2. entropy_model (prob estimation for next decode)
│   │   │   3. feature_extractor.Invoke() → temporal_context
│   │   │   4. contextual_decoder.Invoke() → decoded_feat
│   │   │   5. reconstruction_gen.Invoke() → recon_frame
│   │   │   6. Update temporal state buffer
│   │   │   Return: recon_frame
│   │   └── encodeIntraFrame(yuv_frame) → bitstream (for first frame / scene change)
│   │
│   ├── Buffer management:
│   │   ├── Use TFLite's GPU delegate SSBO (Shader Storage Buffer Object) for
│   │   │   zero-copy between subgraphs when possible
│   │   ├── Temporal state (propagated features F_t) persists across frames
│   │   │   — allocate as GPU buffer, never copy to CPU between frames
│   │   └── YUV↔RGB conversion: do on GPU via compute shader or in first/last TFLite model
│   │
│   └── I-frame handling:
│       ├── First frame of sequence always uses intra codec
│       └── Scene change detection: simple SAD threshold → force I-frame
│
├── 1B.3: UI and validation display
│   ├── SurfaceView showing side-by-side: original | reconstructed
│   ├── Overlay: per-frame PSNR, SSIM, encode time, decode time
│   ├── Frame-by-frame stepping mode for debugging
│   ├── Export: save reconstructed YUV to file for offline PSNR computation
│   └── Compare against workstation reference (1A.4 saved tensors)
│
├── 1B.4: Test with video inputs
│   ├── Start with 360p, 8-bit YUV420
│   ├── Test sequences: static scene, high motion, scene change
│   ├── Verify: PSNR within 0.5 dB of workstation TFLite reference
│   ├── Log per-subgraph inference times
│   └── Log GPU delegate partition report (which ops on GPU vs CPU fallback)
│
└── 1B.5: Known issues to debug
    ├── WSiLU custom op: if not supported, implement as TFLite custom op
    │   (register via resolver.AddCustom())
    ├── Dynamic tensor shapes: GPU delegate requires static shapes
    │   → fix input resolution at init time (360p or 1080p)
    ├── Cross-subgraph state: TFLite interpreters are independent
    │   → manually copy output tensors of one to input of next
    │   → investigate GPU delegate buffer sharing (GL texture / SSBO)
    └── Numerical precision: fp16 on mobile GPU vs fp16 on A100
        → may differ slightly, especially accumulated over many frames
        → use int16 mode for determinism (slower but consistent)
```

### Phase 1 Deliverable
- Android APK that takes a video file, runs DCVC-RT encode+decode on D9400 GPU
- Side-by-side display of original vs reconstructed frames
- Per-frame metrics (PSNR, timing) logged
- Confirmed numerical match with workstation reference

---

## Stage 2: WebRTC Streaming App + Performance Optimization

**Goal**: Two-phone video call using DCVC-RT as the video codec over WebRTC.

### Phase 2A: WebRTC Integration Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  TX Phone (Encoder)                                         │
│                                                             │
│  Camera → YUV frame → DCVC-RT Encoder → bitstream           │
│                              ↓                              │
│                    WebRTC DataChannel.send(bitstream)        │
│                              ↓                              │
│                     ── network (WiFi/5G) ──                 │
│                              ↓                              │
│  RX Phone (Decoder)                                         │
│                                                             │
│  DataChannel.onMessage(bitstream) → DCVC-RT Decoder → frame │
│                                                    → render │
└─────────────────────────────────────────────────────────────┘

Key decision: use WebRTC DataChannel (NOT video track)
- WebRTC's video track expects standard codecs (H.264/VP8/VP9/AV1)
- DCVC-RT produces its own bitstream format
- DataChannel gives raw binary transport with:
  - ICE/STUN/TURN NAT traversal
  - DTLS encryption  
  - SCTP reliability options (ordered/unordered, reliable/unreliable)
  - For video: use UNRELIABLE + ORDERED for lowest latency
```

### Phase 2A Tasks

```
Claude Code tasks:
├── 2A.1: WebRTC signaling server (lightweight)
│   ├── Simple Node.js + WebSocket server for SDP exchange
│   ├── Deploy on public server or use a free TURN service
│   ├── Minimal: room-based, 2 peers per room
│   └── OR use Firebase Realtime DB for signaling (simpler)
│
├── 2A.2: Android WebRTC integration
│   ├── Use Google's WebRTC Android SDK (org.webrtc)
│   ├── Establish PeerConnection between two phones
│   ├── Create DataChannel with config:
│   │   ├── ordered: true (frames must arrive in order)
│   │   ├── maxRetransmits: 0 (no retransmission — real-time)
│   │   └── protocol: "dcvc-rt-v1"
│   ├── Frame packetization:
│   │   ├── DCVC-RT bitstream per frame may be 5-50 KB
│   │   ├── DataChannel max message size ~256KB (SCTP)
│   │   ├── Single frame fits in one message — no fragmentation needed
│   │   └── Header: [frame_id:4B | frame_type:1B | qp:1B | timestamp:8B | payload]
│   └── Jitter buffer on RX side:
│       ├── Simple: buffer 2-3 frames for smooth playback
│       ├── Adaptive: adjust buffer depth based on network jitter
│       └── Frame drop: skip decode if frame arrives too late
│
├── 2A.3: Camera capture pipeline (TX side)
│   ├── CameraX API → ImageAnalysis use case
│   ├── YUV_420_888 format → convert to model input format
│   ├── Target: 720p @ 30fps capture
│   ├── Frame rate control:
│   │   ├── If encode takes > 33ms, drop frames
│   │   ├── Adaptive: reduce to 15fps if GPU is overloaded
│   │   └── Rate control: adjust qp based on network bandwidth feedback
│   └── Threading:
│       ├── Camera thread → frame queue → Codec thread → DataChannel thread
│       └── Codec thread owns the GPU context (all TFLite calls here)
│
├── 2A.4: Render pipeline (RX side)
│   ├── DataChannel.onMessage → decode queue
│   ├── Decode thread (owns GPU context): bitstream → reconstructed frame
│   ├── Render thread: SurfaceView display
│   └── Audio: separate standard WebRTC audio track (Opus codec)
│       ├── Use WebRTC's built-in audio for simplicity
│       └── Audio uses normal addTrack(), only video uses DataChannel
│
└── 2A.5: Bidirectional call (advanced goal)
    ├── Each phone runs BOTH encoder and decoder
    ├── Two DataChannels: one for each direction
    ├── GPU sharing: encoder and decoder alternate on same GPU
    │   ├── Option A: time-slice (encode frame N, then decode received frame)
    │   ├── Option B: parallel (if GPU has enough compute units — G925 has 12 cores)
    │   └── CRITICAL: all TFLite GPU calls must be on same thread/EGL context
    └── Latency budget for 30fps bidirectional:
        ├── Capture: ~5ms
        ├── Encode: ~15-25ms (target)
        ├── Network: ~10-50ms (WiFi LAN) / ~20-100ms (5G)
        ├── Decode: ~10-20ms (target)
        ├── Render: ~3ms
        └── Total: ~43-103ms glass-to-glass (acceptable for video call)
```

### Phase 2B: Performance Optimization

```
Claude Code tasks:
├── 2B.1: GPU inference optimization
│   ├── GPU delegate options tuning:
│   │   ├── inference_preference = TFLITE_GPU_INFERENCE_PREFERENCE_SUSTAINED_SPEED
│   │   ├── inference_priority1 = TFLITE_GPU_INFERENCE_PRIORITY_MIN_LATENCY
│   │   ├── Allow fp16 precision loss: is_precision_loss_allowed = 1
│   │   └── max_delegated_partitions = 1 (avoid CPU-GPU bouncing)
│   ├── Investigate serialized GPU programs:
│   │   ├── TFLite GPU delegate can cache compiled OpenCL kernels
│   │   ├── First run: compile + serialize → save to app cache
│   │   ├── Subsequent runs: load from cache → skip compilation
│   │   └── Saves ~2-5 seconds on cold start
│   ├── Tensor buffer reuse:
│   │   ├── Pre-allocate all input/output tensors at init
│   │   ├── Avoid allocation during frame processing
│   │   └── Pin temporal state buffers in GPU memory
│   └── Profile with Android GPU Inspector:
│       ├── Identify bottleneck subgraph
│       ├── Check for CPU fallback ops
│       └── Measure actual GPU utilization %
│
├── 2B.2: rANS entropy coding optimization
│   ├── Current: single-threaded CPU rANS
│   ├── Optimization 1: NEON SIMD for probability table lookups
│   ├── Optimization 2: Parallel entropy coding
│   │   ├── DCVC-RT uses two-step coding: y1 then y2
│   │   ├── Decode y1 on CPU while GPU runs feature_extractor
│   │   │   (this is the parallelism from the paper)
│   │   └── Overlap CPU entropy coding with GPU inference
│   ├── Optimization 3: OpenCL-based rANS on mobile GPU
│   │   ├── The Immortalis G925 supports OpenCL 3.0
│   │   ├── Reference: Facebook's dietgpu (GPU rANS implementation)
│   │   ├── Port key rANS kernels to OpenCL compute shaders
│   │   └── RISK: mobile GPU compute dispatches have higher overhead than desktop
│   └── Target: entropy coding under 3ms per frame at 720p
│
├── 2B.3: Pipeline parallelism
│   ├── Overlap encode(frame N) with capture(frame N+1)
│   ├── Overlap decode(frame M) with render(frame M-1)
│   ├── On TX: overlap rans_encode on CPU with next frame's feature_extract on GPU
│   ├── On RX: overlap rans_decode on CPU with prev frame's reconstruction on GPU
│   └── Double-buffer temporal state: while GPU uses state[0], CPU prepares state[1]
│
├── 2B.4: Resolution and quality adaptation
│   ├── Network bandwidth estimation from DataChannel stats
│   ├── If bandwidth < threshold:
│   │   ├── Increase qp (lower bitrate, lower quality)
│   │   ├── Drop resolution from 720p → 540p → 360p
│   │   └── Drop framerate from 30 → 15 fps
│   ├── If GPU is overloaded (encode > 33ms):
│   │   ├── Drop framerate
│   │   ├── Use smaller model if available (DCVC-RT base vs large)
│   │   └── Reduce resolution
│   └── DCVC-RT's built-in rate control via qp adjustment is ideal here
│
├── 2B.5: Memory optimization
│   ├── D9400 has 12-16 GB LPDDR5X shared between CPU/GPU
│   ├── Model size estimate: ~20-40 MB total for all subgraphs
│   ├── Temporal state: ~2-4 MB per resolution at 720p
│   ├── Frame buffers: ~1.5 MB per 720p YUV frame × 4 buffers = 6 MB
│   ├── Total estimate: ~30-50 MB — well within budget
│   └── Monitor: use Android Profiler to track GPU memory
│
└── 2B.6: Thermal management
    ├── D9400 on sustained load WILL thermal throttle
    ├── Monitor thermal zones via /sys/class/thermal/
    ├── If GPU temp > 75°C:
    │   ├── Reduce framerate
    │   ├── Increase encode interval
    │   └── Lower resolution
    ├── Target: 720p @ 24fps sustained for 30+ minutes
    └── Test with long-duration calls (stress test)
```

### Phase 2 Deliverable
- Two Android APKs (or one APK with TX/RX mode toggle)
- TX app: camera capture → DCVC-RT encode → WebRTC DataChannel send
- RX app: DataChannel receive → DCVC-RT decode → display
- Advanced: bidirectional video call
- Performance overlay: latency, bitrate, PSNR, FPS, GPU temp

---

## Risk Assessment & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| TFLite GPU delegate doesn't support all DCVC-RT ops | **HIGH** | Blocks Stage 1 | Identify unsupported ops early. Options: (a) rewrite op as supported primitives, (b) register TFLite custom op, (c) accept CPU fallback for that partition |
| WSiLU activation not in TFLite | **MEDIUM** | Slows conversion | Decompose WSiLU into standard ops: `x * sigmoid(x) * weight_scale`. Can be expressed as TFLite built-in ops |
| fp16 numerical drift across frames | **MEDIUM** | Visual artifacts after ~30 frames | Use int16 mode (DCVC-RT supports it). Slower but deterministic. Start with fp16, switch to int16 if drift visible |
| Encode latency > 33ms at 720p on D9400 | **HIGH** | Can't hit 30fps | (a) Reduce to 540p, (b) drop to 15fps, (c) profile and optimize hotspot subgraph, (d) investigate Vulkan compute as alternative to OpenCL delegate |
| rANS entropy coding too slow on mobile CPU | **MEDIUM** | Adds 5-10ms per frame | (a) NEON optimization, (b) overlap with GPU inference, (c) GPU rANS via OpenCL |
| WebRTC DataChannel message size limit | **LOW** | Frame fragmentation needed | SCTP allows ~256KB per message; 720p DCVC-RT frame is ~5-50KB — fits easily |
| GPU thermal throttle during sustained use | **HIGH** | FPS drops during call | Adaptive quality: reduce resolution/framerate when GPU temp rises |

---

## Claude Code Execution Order

### Stage 1 (estimate: 2-3 weeks of Claude Code sessions)
```
Session 1:  Clone DCVC-RT, analyze architecture, map all modules and tensor I/O
Session 2:  Write PyTorch → ONNX export scripts for each subgraph
Session 3:  ONNX → TFLite conversion, handle unsupported ops
Session 4:  Numerical validation: TFLite vs PyTorch reference
Session 5:  Port rANS C++ to standalone Android-compatible library
Session 6:  Android project scaffolding, TFLite C++ integration
Session 7:  Implement DcvcRtCodec C++ class with full encode/decode pipeline
Session 8:  Android UI: video input, side-by-side display, metrics overlay
Session 9:  End-to-end testing on D9400 device, fix GPU delegate issues
Session 10: Validation against reference, fix numerical issues
```

### Stage 2 (estimate: 2-3 weeks of Claude Code sessions)
```
Session 11: WebRTC signaling server setup
Session 12: Android WebRTC DataChannel integration
Session 13: TX pipeline: camera → encode → send
Session 14: RX pipeline: receive → decode → display
Session 15: One-way streaming end-to-end test
Session 16: GPU optimization: delegate tuning, kernel caching
Session 17: Pipeline parallelism: overlap CPU entropy + GPU inference
Session 18: Rate adaptation: bandwidth estimation → qp/resolution control
Session 19: Bidirectional call implementation
Session 20: Stress testing: thermal, long-duration, network variation
```

---

## File Structure

```
dcvc-rt-android/
├── model-conversion/           # Python scripts (run on workstation)
│   ├── export_subgraphs.py     # PyTorch → ONNX per module
│   ├── convert_tflite.py       # ONNX → TFLite with fp16
│   ├── validate_numerics.py    # Compare PyTorch vs TFLite outputs
│   └── reference_outputs/      # Saved tensors for Android validation
│
├── rans-lib/                   # Standalone C++ entropy coding
│   ├── CMakeLists.txt
│   ├── rans_encoder.h/cpp
│   ├── rans_decoder.h/cpp
│   ├── bitstream.h/cpp
│   └── tests/
│
├── android-app/
│   ├── app/src/main/
│   │   ├── java/com/demo/dcvcrt/
│   │   │   ├── MainActivity.kt
│   │   │   ├── CodecActivity.kt         # Stage 1: local reconstruction
│   │   │   ├── StreamingActivity.kt     # Stage 2: WebRTC streaming
│   │   │   └── VideoCallActivity.kt     # Stage 2: bidirectional call
│   │   ├── cpp/
│   │   │   ├── CMakeLists.txt
│   │   │   ├── dcvc_rt_codec.h/cpp      # Main codec class
│   │   │   ├── tflite_pipeline.h/cpp    # TFLite subgraph orchestrator
│   │   │   ├── gpu_delegate_mgr.h/cpp   # GPU delegate + EGL context management
│   │   │   ├── frame_buffer.h/cpp       # YUV frame handling
│   │   │   ├── temporal_state.h/cpp     # Propagated feature buffers
│   │   │   └── jni_bridge.cpp           # JNI bindings
│   │   └── assets/
│   │       ├── feature_extractor.tflite
│   │       ├── contextual_encoder.tflite
│   │       ├── contextual_decoder.tflite
│   │       ├── entropy_model_hyper.tflite
│   │       ├── entropy_model_prior.tflite
│   │       ├── reconstruction_gen.tflite
│   │       ├── intra_encoder.tflite
│   │       ├── intra_decoder.tflite
│   │       └── intra_entropy_model.tflite
│   └── build.gradle.kts
│
└── signaling-server/           # Stage 2: WebRTC signaling
    ├── server.js
    └── package.json
```

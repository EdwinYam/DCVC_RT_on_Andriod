Based on your plan, you really have **two build environments** to prepare first: a **workstation** for model conversion / validation / native library work, and an **Android development environment** for the on-device app. WebRTC signaling is a later-stage dependency, not something you need on day 1. 

## Install first, in this order

### 1) Install Git

You need Git to clone the DCVC repo, manage your Android project, and track the conversion scripts. Git’s official install page provides the current installers for Windows, macOS, and Linux. ([Git][1])

### 2) Install Python

For the model-conversion side, install **Python 3.11.x**. Your plan’s Stage 1A is Python-heavy: PyTorch export, ONNX export, TFLite conversion experiments, and numeric validation. Python 3.11 is a safe practical choice for this toolchain. Python 3.11.15 is currently available from python.org.  ([Python.org][2])

### 3) Install Android Studio

Install the latest stable Android Studio. It is the official IDE for Android app development, and it already includes the command-line tools. Android Studio also ships with JetBrains Runtime, so in most cases you do **not** need to separately install a JDK just to get started. ([Android Developers][3])

### 4) From Android Studio, install these SDK components

Open **Tools > SDK Manager** and install:

* **Android SDK Platform** for your target API level
* **Android SDK Build-Tools**
* **Android SDK Platform-Tools** (`adb`)
* **Android SDK Command-line Tools**
* **NDK (Side by side)**
* **CMake**

Android’s official docs specifically call out installing **NDK (Side by side)** and **CMake** from SDK Manager, and `adb` comes from Platform-Tools. ([Android Developers][4])

### 5) Set up Android SDK environment variables

If you’ll build from terminal, set the SDK path and add SDK tools to `PATH`. Android documents `ANDROID_HOME` and adding the SDK tools / platform-tools directories to your shell path. ([Android Developers][5])

### 6) Install the Android phone-side basics

On your phone, enable:

* **Developer options**
* **USB debugging**

Then verify the device connection with `adb devices`. `adb` is the official Android Debug Bridge tool for install/debug/shell access. ([Android Developers][6])

---

## Now install the model-conversion stack

Your Stage 1A explicitly starts with PyTorch → ONNX export, then ONNX/TFLite validation, so this is the next thing to install. 

### 7) Create a Python virtual environment

In your project folder:

```bash
python -m venv .venv
```

Activate it:

**Windows**

```bash
.venv\Scripts\activate
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

### 8) Install the first wave of Python packages

Install these first:

```bash
pip install --upgrade pip
pip install torch torchvision
pip install onnx onnxruntime
pip install numpy opencv-python
```

Why these first:

* **PyTorch**: official ONNX export path starts from `torch.onnx`. ([PyTorch Documentation][7])
* **ONNX**: the open model format you will export into. ([onnx.ai][8])
* **ONNX Runtime**: useful to validate exported ONNX before chasing TFLite issues. ([ONNX Runtime][9])

I would **not** install every possible conversion bridge on day 1. Start with PyTorch + ONNX + ONNX Runtime first, because your first goal is to prove each subgraph exports cleanly. That matches the structure of your plan. 

### 9) Download the code you will work from

Clone your source repos:

```bash
git clone <dcvc-repo-url>
git clone <your-android-app-repo-or-new-project>
```

Also prepare a working directory like this:

```text
dcvc-rt-android/
  model-conversion/
  rans-lib/
  android-app/
  test-videos/
  reference_outputs/
```

That mirrors the structure already laid out in your implementation plan. 

---

## Install the Android inference stack

### 10) Create the Android project with native C++ enabled

Your plan uses **Kotlin + C++ NDK + JNI + GPU delegate**, so create the Android app with native code support and CMake enabled. Android’s official docs cover adding C/C++ to a project and configuring CMake.  ([Android Developers][10])

### 11) Add LiteRT / TFLite runtime support

Your plan relies on **LiteRT on Android** with GPU acceleration. Google’s current docs say LiteRT on Android exposes a newer **CompiledModel API** and keeps the **Interpreter API** for backward compatibility. Your uploaded plan is written around the Interpreter-style orchestration, so that is still a workable mental model for prototyping, but note that Google’s current direction is moving toward CompiledModel.  ([Google AI for Developers][11])

For GPU acceleration, Google’s LiteRT docs cover Android GPU acceleration and note special handling for GPU accelerators, especially for C++ users. ([Google AI for Developers][12])

### 12) Add camera support

Because Stage 2 capture uses CameraX, add CameraX only after your local reconstruction app is compiling. Android recommends CameraX for new apps. ([Android Developers][13])

---

## Install the native/C++ side

### 13) Prepare the C++ toolchain inside Android Studio

Because your plan includes a native **rANS encoder/decoder** library plus JNI bridge code, you need:

* NDK
* CMake
* Gradle/CMake integration

Android’s docs explicitly support this path for native libraries.  ([Android Developers][10])

### 14) Put off the entropy-coder port until after the first export test

Your plan is clear that rANS is native C++ work and not TFLite. But don’t port it first. First confirm:

1. the subgraphs export,
2. they run on desktop,
3. a tiny Android app can load one `.tflite` file.

That order matches the staged risk layout in your plan and reduces wasted effort. 

---

## Install only later, not now

### 15) Install Node.js only when you start Stage 2 signaling

You only need Node.js once you build the WebRTC signaling server. Node’s official site recommends using an **LTS** release for production use.  ([Node.js][14])

### 16) WebRTC libraries are Stage 2 dependencies

WebRTC is needed for peer communication and DataChannel transport in your second phase, not for the initial local reconstruction verification app.  ([WebRTC][15])

---

## Minimum download/install checklist

If you want the **smallest possible starting set**, install only this first:

1. **Git**
2. **Python 3.11.x**
3. **Android Studio**
4. In SDK Manager:

   * Platform-Tools
   * Command-line Tools
   * SDK Platform
   * Build-Tools
   * NDK (Side by side)
   * CMake
5. Python packages:

   * `torch`
   * `torchvision`
   * `onnx`
   * `onnxruntime`
   * `numpy`
   * `opencv-python`

That is enough to start:

* export experiments,
* `.tflite` loading experiments,
* Android native project setup,
* device deployment with `adb`.  ([Android Developers][4])

---

## What I would do first, concretely

### Day-1 order

1. Install Git.
2. Install Python 3.11.x.
3. Install Android Studio.
4. In SDK Manager, install NDK + CMake + Platform-Tools + Command-line Tools.
5. Confirm `adb devices` sees your phone.
6. Create Python venv.
7. Install `torch onnx onnxruntime numpy opencv-python`.
8. Clone DCVC code.
9. Export **one tiny subgraph first**.
10. Build **one tiny Android native app first** that loads a single `.tflite`.

That is the safest path for this project, because the biggest risk is still model conversion / GPU-compatibility, exactly as your plan flags. 

If you want, next I can turn this into a **copy-paste setup guide for Windows** with exact commands and folder paths.

[1]: https://git-scm.com/install/?utm_source=chatgpt.com "Git - Install"
[2]: https://www.python.org/downloads/release/python-31115/?utm_source=chatgpt.com "Python Release Python 3.11.15"
[3]: https://developer.android.com/studio?utm_source=chatgpt.com "Download Android Studio & App Tools - Android Developers"
[4]: https://developer.android.com/studio/projects/install-ndk "https://developer.android.com/studio/projects/install-ndk"
[5]: https://developer.android.com/tools/variables?utm_source=chatgpt.com "Environment variables | Android Studio"
[6]: https://developer.android.com/tools/adb?utm_source=chatgpt.com "Android Debug Bridge (adb) | Android Studio"
[7]: https://docs.pytorch.org/docs/stable/onnx.html?utm_source=chatgpt.com "torch.onnx"
[8]: https://onnx.ai/?utm_source=chatgpt.com "ONNX | Home"
[9]: https://onnxruntime.ai/docs/install/?utm_source=chatgpt.com "Install ONNX Runtime | onnxruntime"
[10]: https://developer.android.com/studio/projects/add-native-code "https://developer.android.com/studio/projects/add-native-code"
[11]: https://ai.google.dev/edge/litert/android?utm_source=chatgpt.com "LiteRT for Android | Google AI Edge"
[12]: https://ai.google.dev/edge/litert/android/gpu "https://ai.google.dev/edge/litert/android/gpu"
[13]: https://developer.android.com/media/camera/camerax?utm_source=chatgpt.com "CameraX overview | Android media"
[14]: https://nodejs.org/en/download?utm_source=chatgpt.com "Download Node.js"
[15]: https://webrtc.org/ "https://webrtc.org/"

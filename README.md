# PestSight

PestSight is an offline Android research prototype for identifying and counting visible insect pests and answering questions about them. The app uses a YOLO11n detector, an EfficientNet-B0 crop classifier, and Qwen3.5-0.8B with a local pest guide. It handles six IP102 pest groups and uses 11 classifier labels to distinguish life stages where supported.

The app processes photos and questions on the device. The Android manifest requests no internet permission. The first question loads the language model, and model initialization can take longer than later replies.

## How it works

1. Tap **Photo** to attach a local image, add an optional question, and tap **Send**. YOLO11n marks visible insects, and EfficientNet-B0 classifies selected insect crops. When the app finds no insect box, it asks for a clearer photo.
2. Review the photo findings in the chat. Tap a numbered box or **Inspect boxes** to focus on one insect. Use the composer for follow-up questions or choose a pest topic for a general question. **Details** accepts optional crop and plant-part information.
3. The app answers count and photo-evidence questions from the vision results. For other supported questions, it selects the pest profile and gives Qwen the full guide by default. Ranked retrieval can supply up to two passages using word matching. The app checks the returned source IDs and can show a guide excerpt when generation or validation fails.

Supported groups are wireworm and click beetle, black cutworm, corn borer, greenhouse whitefly, Oriental fruit fly, and tobacco caterpillar. The app displays `11+` for crowded photos and samples up to five boxes for a common pest label. Pest-specific responses are limited to the bundled profiles. The app refers questions about pesticide products and doses to local agricultural advice.

## Repository layout

| Location | Contents |
| --- | --- |
| [`app/src/main/java`](app/src/main/java/org/cropfield/pestagent) | Android interface, detection and classification, retrieval, and answer routing |
| [`app/src/main/cpp`](app/src/main/cpp) | Native llama.cpp interface |
| [`app/src/main/assets`](app/src/main/assets) | Pest profiles, model configuration, label mapping, and dependency notices |
| [`scripts`](scripts) | Windows build scripts and research asset export tools |

## Build on Windows

The complete build uses Python 3.11 or newer, JDK 17, and the Android SDK. Install Android SDK Platform 35, Build Tools 36.1.0, NDK 28.2.13676358, and CMake 3.22.1 through the Android SDK Manager. Set `ANDROID_HOME` to the SDK directory and `JAVA_HOME` to the JDK directory, or pass the locations to the scripts. The packaging script builds for `arm64-v8a` and `x86_64`. The app runs on Android 7.0 (API 24) or later.

### Prepare dependencies and model files

- Download the source archive for [llama.cpp b12780](https://github.com/ggml-org/llama.cpp/archive/refs/tags/b12780.zip) and extract it so its `CMakeLists.txt` is at `build/native-source/llama.cpp-b12780/CMakeLists.txt`.
- Download [`onnxruntime-android-1.24.3.aar`](https://repo.maven.apache.org/maven2/com/microsoft/onnxruntime/onnxruntime-android/1.24.3/onnxruntime-android-1.24.3.aar) and place it in `app/libs/`.
- Download the pinned [Qwen3.5-0.8B Q4_K_M GGUF](https://huggingface.co/bartowski/Qwen_Qwen3.5-0.8B-GGUF/resolve/f36b1ea49a332ede8fe5f389bbf5b3575ef71f48/Qwen_Qwen3.5-0.8B-Q4_K_M.gguf). The packaging script checks its SHA-256 digest against `fb044e93939a70469c905781334f5de1e6c8b608ced6cbc8c9249bd4127d9526`. The [upstream Qwen model card](https://huggingface.co/Qwen/Qwen3.5-0.8B) documents the original model and its license.
- Place the PestSight `detector.onnx` and `classifier.onnx` exports in `app/src/main/assets/`. The repository includes the model configuration and label order for the research exports. Use matching exports from the study to reproduce the reported vision behavior. With access to the original research workspace, make these assets using `python scripts/prepare_models.py --benchmark-root "C:\path\to\ip102_box_project"` and the experiment's pinned Python dependencies.

The source checkout contains the code and small runtime data files. Building an installable app requires the external dependencies and model files listed above. The bundled guide is ready to use. The optional `python scripts/export_mobile_knowledge.py --experiment PATH_TO_OFFLINE_RAG` command regenerates it from the research SQLite index and Markdown profiles.

### Build and install

From the repository root, run the following in PowerShell.

```powershell
python scripts/build_native.py --abi arm64-v8a
python scripts/build_native.py --abi x86_64
python scripts/build_apk.py --model 'C:\path\to\Qwen_Qwen3.5-0.8B-Q4_K_M.gguf' --output build/PestSight-debug.apk
adb install -r build/PestSight-debug.apk
```

The APK script creates a local debug signing key and verifies the APK signature and alignment of the embedded model. To try the offline workflow, enable airplane mode, turn off Wi-Fi and mobile data, select a photo, and ask a question. You can open the project in Android Studio to browse the code. Use the packaging script above to assemble the complete APK with the native runtime and aligned model.

## License and acknowledgments

Original PestSight source code is licensed under [GNU Affero General Public License v3.0](LICENSE), version 3 only. Upstream dependencies, model assets, and referenced material have their own terms. See [Third-party notices](THIRD_PARTY_NOTICES.md) for the component licenses and [IP102](https://github.com/xpwu95/IP102) for the research dataset.

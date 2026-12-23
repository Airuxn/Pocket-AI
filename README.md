<div align="center">

<h1 align="center">
Pocket-AI<br>

[![CI](https://github.com/Airuxn/Pocket-AI/actions/workflows/ci.yml/badge.svg)](https://github.com/Airuxn/Pocket-AI/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/Airuxn/Pocket-AI/graph/badge.svg)](https://codecov.io/gh/Airuxn/Pocket-AI)
![Android](https://img.shields.io/badge/Android-8%2B%20%7C%20arm64-blue)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)
[![Release](https://img.shields.io/github/v/release/Airuxn/Pocket-AI)](https://github.com/Airuxn/Pocket-AI/releases/latest)

</h1>

### On-device LLM chat for Android — private inference, optional web search

<table>
  <tr>
    <td align="center">
      <a href="docs/images/phone_demo.mp4">
        <img src="docs/images/phone_demo.webp" width="42%" alt="Pocket-AI v1.0.3 on a phone: home screen, model catalog, and an on-device Llama 3.2 3B reply">
      </a>
      <br />
      <sub><b>Phone walkthrough</b> — home screen, model catalog, and an on-device Llama 3.2 3B reply. Recorded on a Galaxy S25 Ultra from Pocket-AI v1.0.3.</sub>
    </td>
  </tr>
</table>

**[Install](#install)** · **[Documentation](#documentation)** · **[Models](#model-catalog)** · **[License](#license)**

Chat with quantized GGUF models on an **arm64** phone. Inference runs locally through llama.cpp.
Vision models accept a photo through native mmproj. Tool-capable models can call `web_search`
over DuckDuckGo when they emit a tool call. Chat history and weights stay in app-private storage.

<sub>By <a href="https://github.com/Airuxn">Airuxn</a> · In-app name: <b>Airux Pocket AI</b> · Package: <code>com.localllm.chat</code></sub>

| Highlight | Detail |
| --- | --- |
| Catalog | **9** downloadable models — 3 standard, 3 vision, 3 uncensored |
| Inference | llama.cpp JNI + mtmd, **arm64-v8a** only |
| Device | Android **8+** (minSdk 26), RAM tiers from 4 GB |
| Network | Hugging Face model downloads; DuckDuckGo only after a `web_search` tool call |
| Accounts | None — Room DB and models stay on the phone |

</div>

---

## Install

**Phone:** arm64, Android 8 or newer. Download the APK from
[Releases](https://github.com/Airuxn/Pocket-AI/releases/latest).

```bash
gh release download --repo Airuxn/Pocket-AI -p 'app-release.apk' --clobber
adb install -r app-release.apk
```

Open the APK, allow install from unknown sources if Android asks, then pick a model and
download it in the app. Models come from Hugging Face; sizes and RAM tiers are in the
[catalog](#model-catalog).

v1.0.2 and later are signed with a new release key. Uninstall v1.0.1 or earlier before
installing a current APK.

## How it fits together

```mermaid
flowchart LR
  UI[Compose UI] --> VM[ChatViewModel]
  VM --> CE[ChatEngine]
  CE --> RT[LlmRuntime]
  RT --> SDK[llama-bro-sdk]
  SDK --> GGUF[GGUF / mmproj]
  SDK --> Tools[web_search]
  Tools --> DDG[DuckDuckGo]
  CE --> Room[Room DB]
```

The Kotlin layer owns chat, downloads, settings, and memory. `llama-bro-sdk` owns the native
session, streaming lexer, XML tool-call parser, and vision (`mtmd`). Per-model prompts, tool
eligibility, and RAM tiers come from JSON and switch at runtime.

## Documentation

Full guides: **[docs/](docs/README.md)**

| Guide | Topics |
| --- | --- |
| [Architecture](docs/ARCHITECTURE.md) | Modules, chat pipeline, native stack |
| [On-device tool calling](docs/ON_DEVICE_TOOL_CALLING.md) | XML format, tool loop, DuckDuckGo |
| [Testing](docs/TESTING.md) | Unit, instrumented, and on-device layers |
| [Development](docs/development.md) | Build, CI, release, catalog sync |
| [Security](SECURITY.md) | Data handling, network, reporting |
| [Changelog](CHANGELOG.md) | Release history |

## Model catalog

Models download in-app from Hugging Face. The catalog source is [`models.json`](models.json).
Runtime flags live in [`app/src/main/assets/capabilities.json`](app/src/main/assets/capabilities.json).

| Model | Category | Size | Min RAM | Native tools | Photo |
| --- | --- | --- | --- | --- | --- |
| Llama 3.2 1B | Standard | ~810 MB | 4 GB | `web_search` | — |
| Qwen3 1.7B | Standard | ~1.2 GB | 6 GB | `web_search` | — |
| Llama 3.2 3B | Standard | ~1.9 GB | 8 GB | `web_search` | — |
| SmolVLM2 500M Video | Vision | ~545 MB total | 4 GB | — | yes |
| SmolVLM2 2.2B | Vision | ~1.6 GB total | 6 GB | — | yes |
| Gemma 3 4B Vision | Vision | ~3.3 GB total | 8 GB | — | yes |
| Dolphin 3.0 1B | Uncensored | ~810 MB | 4 GB | — | — |
| Dolphin 3.0 1.5B | Uncensored | ~940 MB | 6 GB | — | — |
| Dolphin 3.0 3B | Uncensored | ~1.9 GB | 8 GB | — | — |

Uncensored models sit behind an in-app password gate. Photo attach is available on vision
models only (GGUF + mmproj).

## Capabilities

- **Offline chat** with on-device GGUF models
- **Per-model personalities** — identity, coding, and uncensored prompts in `PromptProfile.kt`
- **Native `web_search`** on Llama 3.2 1B, Qwen3 1.7B, and Llama 3.2 3B
- **Photo attach** on the three vision models through llama.cpp mtmd
- **Memory and coding mode** — per-chat context and continue-code for long generations
- **No accounts** — chats, settings, and weights stay on the device

## Build and test

**JDK 17+**, Android SDK compile **37.2**, targetSdk **36**, NDK as pinned in CI.

```bash
./gradlew :app:assembleDebug
./gradlew test
./gradlew connectedAndroidTest          # emulator or device; see docs/TESTING.md
python3 scripts/prompt-benchmark/run_all.py --skip-download   # needs local GGUF weights
```

Release builds (maintainers): [docs/development.md](docs/development.md#release).

Coverage on the badge is scoped to unit-testable Kotlin. Compose UI, the JNI bridge, and
the on-device benchmark sit outside that number — [docs/TESTING.md](docs/TESTING.md).

## License

Licensed under **[Apache License 2.0](LICENSE)** — commercial use allowed. Redistribution
must include [LICENSE](LICENSE) and [NOTICE](NOTICE) (copyright and **Airuxn** attribution).
For academic work, cite via [CITATION.cff](CITATION.cff).

Downloaded GGUF models keep their upstream licenses (see each Hugging Face model card).
Optional web search sends queries to DuckDuckGo.

<details>
<summary><b>Third-party components</b></summary>

Inference uses [llama.cpp](https://github.com/ggerganov/llama.cpp) (including mtmd vision).
The Android UI uses Jetpack Compose and Room. Model files are hosted on
[Hugging Face](https://huggingface.co/). Optional search uses
[DuckDuckGo](https://duckduckgo.com/).

</details>

## Support

Questions and bugs: [open an issue](https://github.com/Airuxn/Pocket-AI/issues).
Security reports: [SECURITY.md](SECURITY.md).
Contributing: [CONTRIBUTING.md](CONTRIBUTING.md).

---

<div align="center">

⭐ **If this project has been useful, please star the repo.**

[![Star on GitHub](https://img.shields.io/github/stars/Airuxn/Pocket-AI?style=social&label=Star)](https://github.com/Airuxn/Pocket-AI)

</div>

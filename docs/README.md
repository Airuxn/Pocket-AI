# Documentation

Guides for **Pocket-AI** (in-app: **Airux Pocket AI**) — on-device LLM chat on Android.
Install and the model catalog are on the [project README](../README.md); everything below
goes into detail.

```bash
gh release download --repo Airuxn/Pocket-AI -p 'app-release.apk' --clobber
adb install -r app-release.apk
```

| Guide | What it covers |
| --- | --- |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Modules, chat pipeline, capabilities, native stack |
| [ON_DEVICE_TOOL_CALLING.md](ON_DEVICE_TOOL_CALLING.md) | XML tool format, SDK loop, DuckDuckGo, benchmarks |
| [TESTING.md](TESTING.md) | Unit tests, instrumented tests, on-device checks |
| [development.md](development.md) | Build requirements, CI, release, catalog sync |
| [../SECURITY.md](../SECURITY.md) | Threat model, network, reporting |
| [../CONTRIBUTING.md](../CONTRIBUTING.md) | Setup, pull requests, commit messages |
| [../CHANGELOG.md](../CHANGELOG.md) | Release history |

Suggested path: install the APK → [ARCHITECTURE.md](ARCHITECTURE.md) →
[ON_DEVICE_TOOL_CALLING.md](ON_DEVICE_TOOL_CALLING.md) if you care about `web_search`.

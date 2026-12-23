# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

README and documentation brought in line with the other public Airuxn repos: centered
project page, docs index, accurate nine-model catalog, and `web_search` listed for
Llama 3.2 1B, Qwen3 1.7B, and Llama 3.2 3B as in `capabilities.json`.

### Added

- README demo: `docs/images/phone_demo.webp` / `phone_demo.mp4`, a recording of
  Pocket-AI v1.0.3 on a Galaxy S25 Ultra (home screen, model catalog, on-device Llama 3.2 3B reply).

### Changed

- README hero order: demo video, then Install / Documentation / Models / License, then the
  intro paragraph, then the byline.

### Fixed

- CI dependency resolution: Gradle now reads Maven Central artifacts from the Google GCS
  mirror first, with Maven Central as fallback, so GitHub-hosted runners fetch junit,
  Robolectric, and MockWebServer from the mirror before `repo.maven.apache.org`.

## [1.0.3] - 2026-12-15

### Changed

- License: [Apache-2.0](LICENSE) with [NOTICE](NOTICE) and [CITATION.cff](CITATION.cff)
  (was PolyForm Noncommercial). Commercial use and forks allowed; keep attribution when
  redistributing.

## [1.0.2] - 2026-11-30

Signed with a new release key: uninstall v1.0.1 or earlier before installing.

### Fixed

- Crash reports being saved as empty files: the fsync step reopened the file and truncated it.
- Fatal crash reports written synchronously so they are complete before the default handler
  ends the process.
- Dolphin models identified as Microsoft Phi (`dolphin` contains `phi`).
- Orphan mmproj cleanup reporting when two model syncs run concurrently.

### Changed

- Toolchain update (AGP, Kotlin, KSP, Compose) and compile against Android API 37.2.
- Relicense under the PolyForm Noncommercial License 1.0.0 (superseded by Apache-2.0 in 1.0.3).

## [1.0.1] - 2026-08-08

This release bundles post-v1.0.0 work into a single production commit.

### Added

- On-device benchmark suite (identity, casual chat, tool use, math, vision count, no-image
  refusal) with diagnostics export and breadcrumb trail.
- Native VLM support via llama.cpp mtmd for Gemma 3 4B Vision, SmolVLM2 2.2B, and
  SmolVLM2 500M Video.
- Process-kill diagnostics export so mid-vision LMK/native kills are visible.
- Bench checkpoint before the heavy `with_image_count` vision turn.
- Live memory guard and session invalidation before the heavy VLM bench turn.

### Fixed

- Native `ggml_abort` during vision image decode by passing `microBatchSize` through the JNI
  bridge (it was hardcoded to 128, smaller than image tiles).
- `toolActive` reporting in `CompletionResult.Complete` so recovered truncated `web` stems
  count as real `web_search` calls.

### Changed

- `XmlToolFormats` on the Llama 3.2 SDK profile so small models receive explicit
  `<tool_call>` instructions in the system prompt.
- Gemma 3 4B vision image cap raised to 384 px (same as other VLMs) after the native abort fix.

## [1.0.0] - 2026-08-07

First public release of **Pocket AI** (Airux Pocket AI on device). First code landed
2026-07-06.

### Added

- On-device LLM chat via llama.cpp JNI (arm64, Android 8+)
- Nine-model catalog: Qwen3, Llama 3.2, Gemma, Dolphin (uncensored), SmolVLM vision
- Per-model prompt profiles, memory, and automatic coding detection
- Native `web_search` (DuckDuckGo, HTTPS only) on tool-capable catalog models
- Photo attach on vision models
- Unified chat flow with continue-code for truncated generations
- HTTPS-only network policy; backup disabled for chat data

[Unreleased]: https://github.com/Airuxn/Pocket-AI/compare/v1.0.3...HEAD
[1.0.3]: https://github.com/Airuxn/Pocket-AI/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/Airuxn/Pocket-AI/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/Airuxn/Pocket-AI/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/Airuxn/Pocket-AI/releases/tag/v1.0.0

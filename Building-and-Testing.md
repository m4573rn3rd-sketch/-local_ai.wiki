# Building & Testing

## Requirements

- macOS 14+ on Apple Silicon (Metal GPU)
- Xcode 16+ (Swift 6)
- At least one `.gguf` model in `~/Downloads/source/llm_modles/` (default: `Qwen3.5-4B-Q4_K_M.gguf`)

## Opening in Xcode

```sh
open ~/Code/local_ai/local_ai.xcodeproj
```

Choose a scheme:
- **`LocalAIGUI` + `⌘R`** — Build & launch **`LocalAI.app`** (SwiftUI GUI).
- **`local_ai` + `⌘R`** — Build **`local-ai`** CLI and launch it in a clean macOS Terminal window via `scripts/run-in-terminal.sh`.
- **`local_ai (LLDB)` + `⌘R`** — Debug the CLI directly inside Xcode with breakpoints.
- **`⌘U` (any scheme)** — Run all **50 XCTest** unit & regression tests.

## Building & Installing from Terminal

```sh
cd ~/Code/local_ai

# 1. Run all 50 unit tests
xcodebuild test -project local_ai.xcodeproj -scheme local_ai -destination 'platform=macOS,arch=arm64'

# 2. Build & install LocalAI.app
xcodebuild -project local_ai.xcodeproj -scheme LocalAIGUI -configuration Release -destination 'platform=macOS,arch=arm64' -derivedDataPath build build
rm -rf ~/Applications/LocalAI.app
cp -R build/Build/Products/Release/LocalAI.app ~/Applications/LocalAI.app

# 3. Build & install local-ai CLI
xcodebuild -project local_ai.xcodeproj -scheme local_ai -configuration Release -destination 'platform=macOS,arch=arm64' -derivedDataPath build build
mkdir -p ~/.local/bin ~/.local/lib
rm -rf ~/.local/lib/llama.framework
cp -R Frameworks/llama.xcframework/macos-arm64_x86_64/llama.framework ~/.local/lib/llama.framework
install -m 755 build/Build/Products/Release/local-ai ~/.local/bin/local-ai
rm -rf build
```

## Rebuilding `llama.xcframework` from Source

If you update `~/Downloads/source/llama.cpp`, rebuild the embedded framework with:

```sh
cd ~/Code/local_ai
./scripts/build-llama-xcframework.sh
```

## Packaging a Release (`.dmg` & `.tar.gz`)

```sh
cd ~/Code/local_ai
./scripts/package-release.sh
```

Outputs `LocalAI-<version>-macos-arm64.dmg`, `local-ai-<version>-macos-arm64.tar.gz`, and `SHA256SUMS.txt` into `dist/`.

## Test Suite Overview (50 Tests)

- **`CLIOptionsTests` (9 tests)** — Argument parsing, `--` passthrough, temperature/URL/context validation, version metadata.
- **`ToolsTests` (9 tests)** — `write_file`, `read_file` line ranges, `list_dir` sorting, `run_command` stdout/stderr/exit codes, previews, confirmation prompts.
- **`MemoryStoreTests` (13 tests)** — `MEMORY.md` & topic `.md` creation, path-traversal blocking (`../`), `forget_memory`, context truncation guard, full tool workflow, `ChatHistoryStore` session/tool-log persistence & `.md`/`.json` import/export, conversation folders/sorting/pinning & legacy decoding, `VoiceController` speech sanitizer & streaming sentence buffer, `ExternalAPISettingsStore` (`0600` key storage) & Gemini/OpenAI/Claude payload builders, `ChatAttachment` & multimodal payload encoding, `TokenUsageLedger`, `MCPSettingsStore` & JSON-RPC endpoint normalization, plus full Swift `.gguf` training → GGUF v3 export → `NativeLlamaActor` Metal load & inference round-trip.
- **`QwenChatFormatterTests` (7 tests)** — Multi-model chat template auto-detection & rendering (`Qwen/ChatML`, `Google Gemma`, `Microsoft Phi-4`, `Llama 3`), thinking mode, streaming `<think>` splitter, XML & JSON `<tool_call>` parsing.
- **`ChatClientTests` (4 tests)** — SSE streaming, chunked tool-call reassembly, HTTP & SSE error surfacing.
- **`AgentAndServerTests` (8 tests)** — `ModelStore`, `ConversationStore`, stats formatting, multi-round `TurnRunner` tool loops.

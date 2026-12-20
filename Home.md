# Welcome to the `local_ai` Wiki

**`local_ai`** is a native **Swift macOS GUI app (`LocalAI.app`)** and **Command Line Tool (`local-ai`)** powered directly in-process by `llama.cpp` (`Frameworks/llama.xcframework`) on Apple Silicon Metal — completely offline, with no external background server required.

## Highlights

- **100% Local on Apple Silicon Metal** — Runs `.gguf` models (such as `Qwen3.5-4B-Q4_K_M.gguf`) in-process using Flash Attention, `q8_0` KV cache quantization, and prefix-cache reuse.
- **Native macOS SwiftUI App (`LocalAI.app`)** — Model switcher, GGUF file picker, Thinking toggle, Tools toggle, streaming speed stats, and native approval dialogs.
- **Persistent Markdown (`.md`) Memory** — Saves dated human-readable notes in `~/Documents/LocalAI/memory/` (`MEMORY.md` + custom topic `.md` files) and automatically recalls them across chats.
- **Confirmation-Gated Local Tools** — Run shell commands, read/write files, list directories, and manage `.md` memory files safely.
- **40 XCTest Unit & Regression Tests** — Fast (<0.2s) automated verification across the engine, formatter, memory store, tools, and CLI.

---

## Screenshots

### Native macOS App (`LocalAI.app`)
![LocalAI.app Chat Window](images/localai-chat.png)

### Persistent Markdown (`.md`) Memory Manager (`⌘M`)
![LocalAI Markdown Memory Manager](images/localai-memory.png)

### Command Line Interface (`local-ai`)
![local-ai CLI](images/localai-cli.png)

---

## Wiki Pages

- **[[Markdown Memory System|Markdown-Memory-System]]** — How `MEMORY.md`, topic `.md` files, AI memory tools, and the `⌘M` Memory Manager work.
- **[[Tools and Safety|Tools-and-Safety]]** — Local tool schemas, approval prompts, and sandboxing rules.
- **[[CLI Reference|CLI-Reference]]** — Flags, piping, single-shot mode, and interactive slash commands.
- **[[Building and Testing|Building-and-Testing]]** — Xcode schemes, CLI/GUI installation, `llama.xcframework`, and running all 40 XCTests.

---

**Developer:** Brandon McClain (`m4573rn3rd@gmail.com`)

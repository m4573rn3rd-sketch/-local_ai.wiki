# Welcome to the `local_ai` Wiki

**`local_ai`** is a native **Swift macOS GUI app (`LocalAI.app`)** and **Command Line Tool (`local-ai`)** powered directly in-process by `llama.cpp` (`Frameworks/llama.xcframework`) on Apple Silicon Metal — completely offline, with no external background server required.

## Highlights

- **Local Metal + Cloud APIs + External MCP Servers** — Runs `.gguf` models (`Qwen3.5-4B`, `Google Gemma 3n E2B/E4B`, `Microsoft Phi-4-mini`, `Llama 3`) in-process on Apple Silicon Metal, switch to **Google Gemini**, **OpenAI ChatGPT**, or **Anthropic Claude**, OR connect to any **External MCP Server** (such as a Raspberry Pi host) to chat with the model it serves and run remote MCP tools.
- **Native macOS SwiftUI App (`LocalAI.app`)** — Collapsible left **Conversations & Folders Sidebar (`⌘\`)**, collapsible right **Model Controls & Token Usage Inspector (`⌥⌘\`)** tracking **Local vs. Cloud/MCP tokens**, **100% Swift `.gguf` Trainer (`Tools → LLM → Train`, `⇧⌘T`)**, **File Attachments (`⌘U` + drag-and-drop)**, **Light / Dark / System appearance (`⇧⌘D`)**, safe single-model Metal switching, built-in **Model Downloader (`⌘,`)**, and native **Voice Input & Spoken Responses (`⌘L`)**.
- **Persistent Markdown (`.md`) Memory** — Saves dated human-readable notes in `~/Documents/LocalAI/memory/` (`MEMORY.md` + custom topic `.md` files) and automatically recalls them across chats.
- **Confirmation-Gated Local Tools & History (`⌘Y`)** — Run shell commands, read/write files, list directories, and manage `.md` memory files safely with a full session & tool-execution history log.
- **50 XCTest Unit & Regression Tests** — Automated verification across the engine, multi-model formatter, External API & multimodal image payloads, External MCP client, 100% Swift `.gguf` training + Metal round-trip, file attachments, Local vs. Cloud token usage ledger, conversation folders/sorting/pinning, memory store, chat history & import/export, voice speech sanitizer, tools, and CLI.

---

## Screenshots

### Native macOS App (`LocalAI.app` — Dark Mode, 3-Pane Workspace)
![LocalAI.app Dark Mode 3-Pane Workspace](images/localai-chat.png)

### Native macOS App (`LocalAI.app` — Light Mode)
![LocalAI.app Light Mode](images/localai-chat-light.png)

### Settings — Appearance, Voice & Audio, External APIs & Model Downloader (`⌘,`)
![LocalAI Settings, Voice & External APIs](images/localai-settings.png)

### Persistent Markdown (`.md`) Memory Manager (`⌘M`)
![LocalAI Markdown Memory Manager](images/localai-memory.png)

### Command Line Interface (`local-ai`)
![local-ai CLI](images/localai-cli.png)

---

## Wiki Pages

- **[[GUI Menus, Models & History|GUI-Menus-Models-and-History]]** — External APIs (Gemini, ChatGPT, Claude), File Import/Export & Settings, built-in Model Downloader (`⌘,`), Voice & Audio (`⌘L`), Tools History (`⌘Y`), and Help Guide (`⌘?`).
- **[[Markdown Memory System|Markdown-Memory-System]]** — How `MEMORY.md`, topic `.md` files, AI memory tools, and the `⌘M` Memory Manager work.
- **[[Tools and Safety|Tools-and-Safety]]** — Local tool schemas, approval prompts, tool call history, and sandboxing rules.
- **[[CLI Reference|CLI-Reference]]** — Flags, piping, single-shot mode, and interactive slash commands.
- **[[Building and Testing|Building-and-Testing]]** — Xcode schemes, CLI/GUI installation, `llama.xcframework`, and running all 50 XCTests.

---

**Developer:** Brandon McClain (`m4573rn3rd@gmail.com`)

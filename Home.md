# Welcome to the `local_ai` Wiki

**`local_ai`** is a native **Swift macOS GUI app (`LocalAI.app`)** and **Command Line Tool (`local-ai`)** powered directly in-process by `llama.cpp` (`Frameworks/llama.xcframework`) on Apple Silicon Metal — completely offline, with no external background server required.

## Highlights

- **Local Metal + Cloud APIs + Built-in & External MCP Servers** — Runs `.gguf` models (`Qwen3.5-4B`, `Google Gemma 3n E2B/E4B`, `Microsoft Phi-4-mini`, `Llama 3`) in-process on Apple Silicon Metal (or Linux ARM64 CPU via SwiftPM), switches to **Google Gemini**, **OpenAI ChatGPT**, or **Anthropic Claude**, or hosts/connects to a **100% Swift MCP Server** (`--serve-mcp` or Settings `⌘,`) for remote chat, MCP tools, and remote image generation.
- **AI Image Generation, Toolbar Media Mode & Media Manager (`⇧⌘I`)** — Toggle the **Media** icon right next to the top model picker to swap the model dropdown and right-side panel into **Media Generation Mode**, or open **Tools → Media → Manager… (`⇧⌘I`)** to generate, search, copy, attach, and double-click images into a full-screen lightbox or macOS Preview. Supports **Nano Banana 3 / 2 / Pro**, **Local Metal Diffusion (`sd-cli`)**, and **Remote MCP Image Generation (`/v1/images/generations`)**.
- **Sub-Conversations, Cross-Model Context Handoff & Workspace Memory** — Double-click any assistant response to dive into a persistent threaded **Sub-Conversation** (with its own model picker and full agent tool loop); switch models mid-chat without losing attachments or tool outputs; and automatically restore your last conversation, open sub-chat, model, working directory, folder tab, panel layout, and draft across restarts.
- **Native macOS SwiftUI App (`LocalAI.app`)** — Collapsible left **Conversations & Folders Sidebar (`⌘\`)**, collapsible right **Model / Media Controls & Token Usage Inspector (`⌥⌘\`)**, **100% Swift `.gguf` Trainer (`Tools → LLM → Train`, `⇧⌘T`)**, **File Attachments (`⌘U` + drag-and-drop)**, **Light / Dark / System appearance (`⇧⌘D`)**, safe single-model Metal switching, built-in **Model Downloader (`⌘,`)**, and native **Voice Input & Spoken Responses (`⌘L`)**.
- **Persistent Markdown (`.md`) Memory** — Saves dated human-readable notes in `~/Documents/LocalAI/memory/` (`MEMORY.md` + custom topic `.md` files) and automatically recalls them across chats.
- **Confirmation-Gated Local Tools & History (`⌘Y`)** — Run shell commands, read/write files, list directories, generate images, and manage `.md` memory files safely with truncated-call recovery, anti-cycling protection, and a full session & tool-execution history log.
- **55+ Automated Unit & Regression Tests** — Automated verification across macOS XCTest (`local_aiTests`) and Linux SwiftPM (`LocalAILinuxTests`) covering the engine, multi-model formatter, truncated tool-call stripping, External API & multimodal image payloads, Built-in & External MCP server/client + image generation, Media Library & Media Mode, Sub-Conversations, Workspace State persistence, Cross-Model Handoff, 100% Swift `.gguf` training + Metal round-trip, file attachments, token ledger, folders/sorting, memory store, chat history, voice sanitizer, tools, and CLI.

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

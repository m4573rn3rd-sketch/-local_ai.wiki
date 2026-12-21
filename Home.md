# Welcome to the `local_ai` Wiki

**`local_ai`** is a native **Swift macOS GUI app (`LocalAI.app`)** and **cross-platform Swift CLI + MCP Server (`local-ai`)** powered directly in-process by `llama.cpp` (`Frameworks/llama.xcframework`) on Apple Silicon Metal — completely offline, with optional Cloud APIs, Antigravity (`agy`) CLI, AI image generation, and no external background server required.

## Animated Walkthrough

![LocalAI.app Animated Walkthrough — Dark & Light Modes, Media Mode, Media Manager, Settings & Memory](images/localai-walkthrough.gif)

---

## Highlights

- **Local Metal + Cloud APIs + Antigravity (`agy` CLI) + Built-in & External MCP Servers** — Runs `.gguf` models (`Qwen3.5-4B`, `Google Gemma 3n E2B/E4B`, `Microsoft Phi-4-mini`, `Llama 3`) in-process on Apple Silicon Metal (or Linux ARM64 CPU via SwiftPM), switches to **Google Gemini**, **OpenAI ChatGPT**, **Anthropic Claude**, or **Antigravity CLI (`agy`)**, or hosts/connects to a **100% Swift MCP Server** (`--serve-mcp` or Settings `⌘,`) for remote chat, MCP tools, and remote image generation.
- **AI Image Generation, Toolbar Media Mode & Media Manager (`⇧⌘I`)** — Toggle the **Media** icon right next to the top model picker to swap the model dropdown and right-side panel into **Media Generation Mode** (generating images directly inline in chat with live progress & ETA), or open **Tools → Media → Manager… (`⇧⌘I`)** to generate, search, copy, attach, reuse prompts, and double-click images into a full-screen lightbox or macOS Preview. Supports **Nano Banana 3 / 2 / Pro**, **Local Metal Diffusion (`sd-cli`)**, and **Remote MCP Image Generation (`/v1/images/generations` & `generate_image`)**.
- **True Multi-Window (`⌘N`), Native Sub-Conversation Windows & Workspace Memory** — Open simultaneous independent Local AI windows (chat with Cloud/`agy` while a Local Metal or MCP image generates uninterrupted in another; shared local `.gguf` windows safely reuse a single Metal engine); double-click any assistant response to launch a resizable, minimizable, maximizable **Sub-Conversation** window that continues running in the background if closed; switch models mid-chat without losing attachments or tool outputs; and automatically restore your last conversation, open sub-chat, model, working directory, folder tab, panel layout, and draft across restarts.
- **Nested Color-Coded Folders, `#tag` Grouping & Custom Storage Locations** — Organize threads inside collapsible color-coded folders (rename & pick custom colors via double-click or right-click), add `#tags` with the **`+` Tag** button in the sidebar or status bar to group/filter conversations, and configure custom save paths in **File → Settings & Models (`⌘,`)** for LLM Models, Image Models, Generated Media, Markdown Memory, Chat History, and Working Folder.
- **Native 3-Pane macOS SwiftUI App (`LocalAI.app`)** — Collapsible left **Conversations & Folders Sidebar (`⌘\`)**, collapsible right **Adaptive Model / Media Controls & Token Usage Inspector (`⌥⌘\`)**, **100% Swift `.gguf` Trainer (`Tools → LLM → Train`, `⇧⌘T`)**, **File Attachments (`⌘U` + drag-and-drop)**, **Light / Dark / System appearance (`⇧⌘D`)**, built-in **Model Downloader (`⌘,`)**, and native **Voice Input & Spoken Responses (`⌘L`)**.
- **Persistent Markdown (`.md`) Memory & Confirmation-Gated Local Tools (`⌘Y`)** — Saves dated human-readable notes in `MEMORY.md` + custom topic `.md` files (`⌘M`), runs shell/file/media/memory tools safely with previews, truncated-call recovery, anti-cycling protection, and a full session & tool-execution audit log.
- **60 Automated Unit & Regression Tests** — `56` macOS XCTests (`local_aiTests`) + `4` Linux ARM64 SwiftPM tests (`LocalAILinuxTests`) covering the engine, multi-model formatter, truncated tool-call stripping, External API & multimodal image payloads, Antigravity (`agy`) CLI streaming, Built-in & External MCP server/client + image generation, Media Library & Media Mode, Sub-Conversations, Workspace State persistence, Cross-Model Handoff, nested color-coded folders, `#tags`, custom storage locations, 100% Swift `.gguf` training + Metal round-trip, file attachments, token ledger, memory store, chat history, voice sanitizer, tools, and CLI.

---

## Screenshots & GIFs

### 3-Pane Workspace — Dark & Light Mode (`⇧⌘D`) (Animated GIF)
![LocalAI.app Dark and Light Mode 3-Pane Workspace](images/localai-themes.gif)

### Media Generation Mode & Media Manager Studio (`⇧⌘I`) (Animated GIF)
![LocalAI.app Media Generation Mode and Media Manager](images/localai-media-workflow.gif)

### Native macOS App (`LocalAI.app` — Dark Mode, 3-Pane Workspace)
![LocalAI.app Dark Mode 3-Pane Workspace](images/localai-chat.gif)

### Native macOS App (`LocalAI.app` — Light Mode)
![LocalAI.app Light Mode](images/localai-chat-light.gif)

### Media Generation Mode — Inline Artwork & Adaptive Media Controls
![LocalAI.app Media Generation Mode](images/localai-media-mode.gif)

### Media Manager Studio (`Tools → Media → Manager…` / `⇧⌘I`)
![LocalAI Media Manager Studio](images/localai-media-manager.gif)

### Settings — Appearance, Storage Locations, Voice & External APIs (`⌘,`)
![LocalAI Settings, Storage Locations, Voice & External APIs](images/localai-settings.gif)

### Persistent Markdown (`.md`) Memory Manager (`⌘M`)
![LocalAI Markdown Memory Manager](images/localai-memory.gif)

### Command Line Interface (`local-ai`)
![local-ai CLI](images/localai-cli.gif)

---

## Wiki Pages

- **[[GUI Controls, Menus, Models & History|GUI-Menus-Models-and-History]]** — Complete reference for **every control** in `LocalAI.app` (Top Toolbar, Left Sidebar Folders & `#tags`, Chat & Sub-Conversations, Right Adaptive Model/Media Inspector, Studio Windows, External APIs, Antigravity `agy` CLI, MCP Servers, Storage Locations, Voice, History, and Keyboard Shortcuts).
- **[[Markdown Memory System|Markdown-Memory-System]]** — How `MEMORY.md`, topic `.md` files, AI memory tools, and the `⌘M` Memory Manager work.
- **[[Tools and Safety|Tools-and-Safety]]** — Local tool schemas, approval prompts, tool call history, and sandboxing rules.
- **[[CLI Reference|CLI-Reference]]** — Flags, piping, single-shot mode, `--serve-mcp`, and interactive slash commands.
- **[[Building and Testing|Building-and-Testing]]** — Xcode schemes, CLI/GUI installation, Linux ARM64 SwiftPM builds, `llama.xcframework`, and running all 60 automated tests.

---

**Developer:** Brandon McClain (`m4573rn3rd@gmail.com`)

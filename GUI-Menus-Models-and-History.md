# GUI Menus, Models & History (`LocalAI.app`)

`LocalAI.app` is a native macOS SwiftUI desktop app with a collapsible 3-pane layout, full menu bar integration, an in-app GGUF model downloader, External Cloud APIs, conversation import/export, persistent chat & tool history, voice input/spoken responses, and a built-in Help guide.

![LocalAI.app 3-Pane Workspace](images/localai-chat.png)

![LocalAI Settings, Voice & External APIs](images/localai-settings.png)

---

## Left Conversations & Folders Sidebar (`⌘\`)

`LocalAI.app` includes a resizable, collapsible left panel for organizing all your saved conversations like browser/folder tabs:

- **Folder Tabs Strip:** Switch instantly between **All**, **Unfiled**, and any custom folders you create (`+ Folder` or `⇧⌘N`) with customizable SF Symbol icons and live chat counts.
- **Drag & Drop Grouping:** Drag any conversation row straight onto a folder tab (or **Unfiled**) to move it, or right-click a conversation → **Move to Folder**.
- **Search & Sort:** Filter chats by title, model name, or message content, and sort by **Newest First**, **Oldest First**, **Title A–Z**, **Title Z–A**, or **Most Messages**.
- **Pin, Rename, Export & Delete:** Right-click any chat to **Pin to Top** (pinned chats stay above others in their folder tab), **Rename…**, **Export…**, or **Delete**. Deleting a folder preserves all of its conversations by moving them back to **Unfiled**.
- **Context-Aware New Chat (`⌘K`):** Starting a new chat while inside a folder tab automatically assigns it to that folder.

---

## Right Model Controls Panel (`⌥⌘\`) & File Attachments (`⌘U`)

Both the **left Conversations sidebar (`⌘\`)** and the **right Model Controls inspector (`⌥⌘\`)** can be resized or collapsed independently from the toolbar (`sidebar.left` / `sidebar.right`) or **View** menu.

### Model-Adaptive Right Controls Panel
- **Cloud Model Picker:** When **Google Gemini**, **OpenAI ChatGPT**, or **Anthropic Claude** is active, pick any model preset directly from the right panel (or from the top toolbar's Cloud submenus) or enter a custom model ID on the fly.
- **Live Capabilities Badges:** Automatically shows what the active model supports (`Metal GPU` vs `Cloud Streaming`, `Text & PDF Files`, `Image Vision`, `Reasoning`, `Local Tools`).
- **Local vs. Cloud Token Usage Tracker:** Tracks exact prompt/input and completion/output token counts separately for **Local AI (Metal)** and **Cloud APIs** (with per-provider breakdown for **Gemini**, **ChatGPT**, and **Claude**), switchable between **All-Time** (persisted across launches) and **This Session**, plus a live readout in the status bar and a 1-click Reset button.
- **Sampling & Context Controls:** Adjust **Temperature**, **Top-P**, **Top-K** (Local Metal sampler), **Max Output Tokens**, **Context Window (`Auto` / `2048` / `4096` / `8192`)**, and **Thinking / Reasoning** (where supported by the selected model — e.g. Qwen3.5 or Gemini 2.5 Flash; automatically hides unsupported params on OpenAI `o4-mini`).
- **Custom System Prompt:** Edit or reset the live system prompt per conversation right in the inspector.

### File Attachments (All Local & Cloud Models)
- Click the **paperclip** button in the chat bar, press **`⌘U`**, or **drag and drop files directly onto the chat window**.
- **Text, Code & PDFs:** Plain text, Markdown, source code, JSON, CSV, logs, and `.pdf` documents (text extracted natively via `PDFKit`) work on **all Local Metal and Cloud models**.
- **Images (`.png`, `.jpg`, `.webp`, `.heic`, `.gif`):** Automatically sent natively as multimodal vision inputs to **Google Gemini** (`inlineData`), **OpenAI ChatGPT** (`image_url`), and **Anthropic Claude** (`base64` image blocks), with graceful metadata fallback on local text-only GGUFs.

---

## Menu Bar Reference

### File Menu
- **New Conversation (`⌘K`)** — Automatically archives the active conversation to History and starts a fresh chat inside the selected folder tab.
- **New Conversation Folder… (`⇧⌘N`)** — Creates a new folder tab with a custom name and icon.
- **Attach Files… (`⌘U`)** — Attaches one or more text, code, PDF, or image files to your next message.
- **Import Conversation… (`⌘I`)** — Opens a native file panel to import previously exported `.json` sessions or Markdown (`.md`) transcripts (`## User` / `## Assistant` / `## Tool`).
- **Export Conversation… (`⌘E`)** — Saves the current conversation to disk as Markdown (`.md`, including collapsible `<details>` thinking blocks) or structured `.json`.
- **Open GGUF Model… (`⌘O`)** — Load any `.gguf` file from anywhere on your Mac.
- **Settings & Models… (`⌘,`)** — Opens the Settings & Model Downloader sheet.

### View Menu
- **Hide / Show Conversations Sidebar (`⌘\`)** — Collapses or expands the left Conversations & Folders panel.
- **Hide / Show Model Controls Panel (`⌥⌘\`)** — Collapses or expands the right Model Controls & Token Usage panel.
- **Appearance (`System` / `Light` / `Dark`)** — Switches window, sidebar, sheet, and chat appearance natively.
- **Toggle Light / Dark Mode (`⇧⌘D`)** — Quickly flips between Light and Dark mode.

### Tools Menu
- **History… (`⌘Y`)** — Opens the **History Manager** with two tabs:
  - **Conversations** — Browse auto-saved chat sessions (`~/Documents/LocalAI/history/history.json`), **Resume** any past session, **Export**, **Import**, or **Delete** entries.
  - **Tool Calls** — Chronological audit log of every local tool execution (`Allowed`, `Auto-approved`, `Denied`, `Cancelled`) with preview, timestamp, and **Clear Tool Log**.
- **LLM → Train… (`⇧⌘T`)** — Opens the dedicated **Swift `.gguf` Model Trainer** window to train your own custom Llama-architecture `.gguf` model 100% natively in Swift + Apple Accelerate BLAS (from pasted text, `.txt`/`.md`/`.jsonl`, Markdown Memory, or Chat History), view a live cross-entropy loss chart & generation preview, export a valid GGUF v3 file via `llama.xcframework`, and load it straight into `LocalAI.app` on Metal.
- **Memory Files (`.md`)… (`⌘M`)** — Opens the persistent Markdown memory editor (`~/Documents/LocalAI/memory/`).
- **Open Memory Folder in Finder** — Reveals your `.md` memory directory.
- **Enable Local Tool-Calling / Enable Thinking / Auto-Approve Memory Tools** — Live checkboxes synced with the active session.
- **Spoken Responses (Text-to-Speech) / Voice Input (Microphone)** — Quick menu toggles, plus **Toggle Microphone Listening (`⌘L`)** and **Stop Speaking**.
- **Reset Session Tool Approvals** — Clears all "Always Allow" approvals granted during the current session.
- **Stop Generating (`⌘.`)** — Immediately cancels active Metal token generation.

### Help Menu
- **Local AI Help (`⌘?`)** — Opens the native in-app Help Guide covering Local & Cloud Models, Right Model Controls & Token Usage, File Attachments, Light/Dark Appearance, Markdown Memory, Folders, Voice Input & Spoken Responses, Tools/History/Import/Export, and Keyboard Shortcuts.
- **Open GitHub Wiki** — Opens this wiki in your default browser.
- **Open LocalAI Memory Folder** — Opens `~/Documents/LocalAI/memory/` in Finder.

---

## External MCP Servers (Model Context Protocol)

Connect `LocalAI.app` to any external **Streamable-HTTP MCP (JSON-RPC 2.0)** server serving an LLM and remote tools:

- Open **Settings (`⌘,`) → External MCP Servers** to add a server's Name, MCP URL (e.g. `http://host:8090/mcp`), optional Bearer API key, and model name, then click **Test** (runs MCP `initialize`, `tools/list`, and `/v1/models` discovery).
- Select any configured MCP server from the top **Model** dropdown (**External MCP Servers**) to stream chat directly with the model it is serving, switch models served by that host, track MCP token usage, and invoke remote MCP tools from the right **Model Controls** panel (`⌥⌘\`).
- Server configurations are stored privately (`0600`) in `~/Library/Application Support/LocalAI/mcp_servers.json`.

---

## External APIs (Google Gemini, OpenAI ChatGPT & Anthropic Claude)

In addition to local Apple Silicon Metal `.gguf` models, `LocalAI.app` supports optional cloud APIs directly from the top **Model** dropdown:

- Open **Settings (`⌘,`) → External APIs** to add your API key and choose a model ID (or quick preset) for:
  - **Google Gemini** (`gemini-2.5-flash`, `gemini-2.5-pro`, `gemini-2.0-flash`)
  - **OpenAI ChatGPT** (`gpt-4o-mini`, `gpt-4o`, `o4-mini`)
  - **Anthropic Claude** (`claude-sonnet-4-20250514`, `claude-3-7-sonnet-latest`, `claude-3-5-haiku-latest`)
- **Private Storage:** API keys are stored only on your Mac with owner-only (`0600`) permissions at `~/Library/Application Support/LocalAI/api_keys.json` — never inside the git repository.
- **Full Feature Compatibility:** Switching to Gemini, ChatGPT, or Claude from the top **Model** dropdown automatically frees local Metal GPU RAM while keeping **live streaming**, **Markdown Memory (`MEMORY.md`)**, **History (`⌘Y`)**, **Import/Export**, **Voice Input & Spoken Responses**, and **confirmation-gated local tool-calling** working seamlessly.

---

## Settings & Built-In Model Downloader (`⌘,`)

Open **LocalAI → Settings…** (`⌘,`) or **File → Settings & Models…** to manage your local GGUF models directly inside the app:

- **Storage & Save Locations:** Choose custom folders directly in **File → Settings & Models (`⌘,`)** for **LLM Models**, **Image Models**, **Generated Media**, **Markdown Memory**, **Chat & Tool History**, and **Working Folder**, with instant **Choose…**, **Reveal in Finder**, and **Reset to Default** buttons.
- **One-Click Downloads** — Download curated Apple Silicon-friendly models from Hugging Face straight into your configured LLM Models folder (default `~/Downloads/source/llm_modles/`) with live progress bars, speed/MB readouts, **Cancel**, **Use** (instant load), and **Delete**.
- **Custom GGUF URL** — Paste any direct `.gguf` download link to download and use it locally.
- **Automatic Chat Template Detection** — `local_ai` automatically inspects the loaded GGUF filename/metadata and formats prompts using the right template family:
  - **Qwen / ChatML** (`Qwen3.5-4B-Q4_K_M.gguf`)
  - **Google Gemma** (`gemma-3n-E2B-it-Q4_K_M.gguf`, `gemma-3n-E4B-it-Q4_K_M.gguf`)
  - **Microsoft Phi-4** (`Phi-4-mini-instruct-Q4_K_M.gguf`)
  - **Llama 3** (any Llama-3-Instruct GGUF)
- **Apple Silicon 8 GB Memory Optimization & Safe Model Switching** — Automatically sizes the Metal KV context window (`ctx=2048` for large >3.6 GiB models on 8 GB Macs, `ctx=4096` otherwise), immediately stops and unloads the running model before loading a new one (so two models never compete for unified memory), and safely releases Metal GPU buffers before termination (`applicationWillTerminate`).
- **Light Mode, Dark Mode & System Appearance (`⇧⌘D`)** — Choose **System**, **Light**, or **Dark** in **Settings (`⌘,`)**, the **View** menu, or click the toolbar sun/moon toggle (`⇧⌘D`).

### Recommended Models (8 GB Apple Silicon)
| Model | Quant | Size | Notes |
| :--- | :---: | :---: | :--- |
| **Qwen3.5-4B** | `Q4_K_M` | ~2.6 GB | Default; supports `<think>` reasoning & XML tool-calling |
| **Microsoft Phi-4-mini-instruct** | `Q4_K_M` | ~2.3 GB | Fast coding, math, and logic |
| **Google Gemma 3n E2B-it** | `Q4_K_M` | ~2.8 GB | Very fast everyday chat |
| **Google Gemma 3n E4B-it** | `Q4_K_M` | ~4.2 GB | Higher quality; auto-tuned `ctx=2048` on 8 GB Macs |

---

## Voice & Audio (Spoken Responses & Microphone)

Open **Settings (`⌘,`) → Voice & Audio** to talk with Local AI using 100% native macOS Swift frameworks (`AVSpeechSynthesizer` + `SFSpeechRecognizer` + `AVAudioEngine`):

- **Spoken Responses (Text-to-Speech):** Toggle on/off, select any installed macOS voice (including Enhanced/Premium voices), adjust speech speed, and click **Test Voice**. Replies stream sentence-by-sentence while stripping `<think>` blocks and code fences, and each reply bubble includes a replay speaker button.
- **Voice Input (Microphone):** Toggle on/off to show the live microphone button in the chat bar (or press `⌘L`). Includes **Prefer On-Device Speech Recognition** (private/offline on Apple Silicon), a live audio level meter, and optional **Auto-Send After Speaking Pause** for hands-free voice chat.

---

## AI Image Generation, Toolbar Media Mode & Media Manager (`⇧⌘I`)

`LocalAI.app` supports AI image generation across three backends — all saved automatically into `~/Documents/LocalAI/media/`:

1. **Google Nano Banana 3 / 2 / Pro (Cloud)** — Uses your Gemini API key (`gemini-nano-banana-3`, `gemini-3.1-flash-image`, `gemini-3-pro-image`) with selectable aspect ratios (`1:1`, `16:9`, `9:16`, `4:3`, `3:2`).
2. **Local Metal Diffusion (Offline)** — Runs `stable-diffusion.cpp` (`sd-cli`) natively on Apple Silicon Metal with downloadable `.gguf`/`.safetensors` models (such as `stable-diffusion-v1-5-Q4_0.gguf` and `SD-Turbo`).
3. **External MCP Server (Remote)** — Generates images remotely on any MCP server that hosts `sd-cli` via OpenAI-compatible `/v1/images/generations` or MCP JSON-RPC `tools/call` (`generate_image`), returning base64 PNGs straight into your local Media Library.

### Toolbar Media Mode Toggle
- Click the **Media** icon right next to the top **Model** dropdown to switch into **Media Generation Mode**:
  - The **Model dropdown** immediately switches from Chat LLMs to **Image Generation Models** (Nano Banana 3/2/Pro, installed Local Metal models, and External MCP Servers).
  - The right-hand **Model Controls** panel switches to **Media Controls** (Aspect Ratio, Sampling Steps, MCP Resolution, Negative Prompt, and quick Media Manager access).
  - Sending a prompt from the chat bar generates the image directly into the conversation with an inline preview (double-click to open).

### Dedicated Media Manager (`Tools → Media → Manager…` / `⇧⌘I`)
- Browse, search, filter, copy, attach to chat, reveal in Finder, reuse prompts, or **double-click** any thumbnail to open it full-screen in the lightbox or macOS Preview.
- Both main chat and sub-conversation agents can invoke the `generate_image` tool (`backend: "auto"`, `"nano_banana_3"`, `"local"`, or `"mcp"`).

---

## Sub-Conversations, Multi-Window, Cross-Model Handoff & Workspace Memory

- **Independent Multi-Window (`File → New Window` / `⌘N`):** Open multiple independent simultaneous Local AI windows (UUID-keyed) — chat with Cloud APIs, `agy` CLI, or another model in one window while a Local Metal or remote MCP Server image generation runs uninterrupted in another. Windows sharing the same local `.gguf` safely reuse a single Metal engine (`SharedLocalMetalPool`) with zero duplicate RAM.
- **Native Sub-Conversation Windows:** Double-click any assistant response bubble to open a resizable, minimizable, maximizable macOS **Sub-Conversation** window seeded with the full surrounding chat context. Closing the window returns focus to the main chat while allowing any active sub-chat generation or tool run to continue in the background.
- **Nested Color-Coded Folders & Thread Tags (`+ Tag`):** Organize chats into collapsible color-coded folders (rename & pick custom colors via double-click or right-click), and click the **`+` Tag** button in the sidebar or status bar (or right-click → **Edit Tags…**) to tag threads and group/filter conversations by `#tag`.
- **Antigravity CLI (`agy`) Support:** Select **Antigravity CLI (`agy`)** from the top Model dropdown to chat directly with your locally installed `agy` agent inside `LocalAI.app` with live NDJSON streaming, model/effort/mode pickers, and optional `agy` Conversation ID resumption in Model Controls.
- **Cross-Model Context Handoff:** Switching between Local Metal, Gemini, ChatGPT, Claude, or External MCP models mid-conversation preserves all prior turns, file attachment content, and tool execution outputs automatically.
- **Workspace State Persistence:** `WorkspaceStateStore` (`~/Documents/LocalAI/history/workspace_state.json`) automatically remembers your last active conversation, open sub-chat, selected model/backend, working directory (used as default `cwd` for tools), sidebar folder tab, panel visibility, and unsent input draft across app restarts.
- **Built-in 100% Swift MCP Server:** Enable it under **Settings (`⌘,`) → Built-in MCP Server** (or run `local-ai --serve-mcp` on macOS or Linux/ARM64) to expose `/mcp`, `/v1/models`, `/v1/chat/completions`, `/v1/images/generations`, and `/health`.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `⌘ N` | Open New Independent Local AI Window (`File → New Window`) |
| `⌘ \` | Show / Hide Conversations & Folders Sidebar |
| `⌥ ⌘ \` | Show / Hide Right Model / Media Controls Panel |
| `⇧ ⌘ I` | Open Media Manager Window (`Tools → Media → Manager`) |
| `⇧ ⌘ T` | Open Swift `.gguf` Trainer Window (`Tools → LLM → Train`) |
| `⌘ U` | Attach Files (Text, Code, PDF, Images) |
| `⇧ ⌘ N` | Create New Conversation Folder |
| `⇧ ⌘ D` | Toggle Light / Dark Mode |
| `⌘K` | New Conversation (auto-saves current session) |
| `⌘I` | Import Conversation (`.md` / `.json`) |
| `⌘E` | Export Conversation (`.md` / `.json`) |
| `⌘O` | Open GGUF Model |
| `⌘,` | Settings, Voice & Model Downloader |
| `⌘L` | Start / Stop Microphone Voice Input |
| `⌘Y` | Tools & Conversation History |
| `⌘M` | Persistent Markdown Memory Manager |
| `⌘.` | Stop Generating / Stop Speaking |
| `⌘?` | Local AI Help Guide |

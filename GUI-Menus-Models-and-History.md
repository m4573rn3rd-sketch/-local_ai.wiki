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

Connect `LocalAI.app` to any external **Streamable-HTTP MCP (JSON-RPC 2.0)** server (for example a Raspberry Pi or LAN host serving an LLM):

- Open **Settings (`⌘,`) → External MCP Servers** to add a server's Name, MCP URL (e.g. `http://192.168.1.205:8090/mcp`), optional Bearer API key, and model name, then click **Test** (runs MCP `initialize`, `tools/list`, and `/v1/models` discovery).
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

- **One-Click Downloads** — Download curated Apple Silicon-friendly models from Hugging Face straight into `~/Downloads/source/llm_modles/` with live progress bars, speed/MB readouts, **Cancel**, **Use** (instant load), and **Delete**.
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

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `⌘ \` | Show / Hide Conversations & Folders Sidebar |
| `⌥ ⌘ \` | Show / Hide Right Model Controls Panel |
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

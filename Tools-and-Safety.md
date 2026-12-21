# Tools & Safety

`local_ai` supports native tool-calling across both **Local Metal models** (Qwen3.5 XML & JSON tool-call formats) and **Cloud APIs** (Google Gemini with `thoughtSignature` pass-through, OpenAI ChatGPT `tool_calls`, and Anthropic Claude `tool_use`/`tool_result`) in **`LocalAI.app`** and **`local-ai` CLI**.

![LocalAI.app Chat with Tool Execution](images/localai-chat.gif)

## Available Tools

### System & File Tools (Require Explicit Approval)
| Tool | Parameters | Description |
| :--- | :--- | :--- |
| `run_command` | `command`, `cwd?` | Executes a `zsh` command on macOS (120s timeout) and returns exit code, stdout, and stderr. |
| `read_file` | `path`, `start_line?`, `end_line?` | Reads a local text file with optional 1-based line range. |
| `write_file` | `path`, `content` | Creates or overwrites a local text file (shows byte/line preview before approval). |
| `list_dir` | `path?` | Lists directory contents (sorted with directories first, capped at 200 entries). |

### Sandboxed Markdown Memory Tools
| Tool | Parameters | Description |
| :--- | :--- | :--- |
| `save_memory` | `entry`, `topic?` | Appends a dated Markdown bullet to `MEMORY.md` or `<topic>.md`. |
| `read_memory` | `topic?` | Reads `MEMORY.md` or `<topic>.md`. |
| `list_memories` | *(none)* | Lists all `.md` memory files in `~/Documents/LocalAI/memory/`. |
| `forget_memory` | `query`, `topic?` | Removes lines matching `query` from `MEMORY.md` or `<topic>.md`. |

## Confirmation, History & Approval Controls

- **In `LocalAI.app`:** Any non-approved tool pops up a native approval sheet displaying the exact command or file preview with **Allow Once**, **Always Allow `<tool>`** (for the current session), and **Deny**. Sandboxed memory tools can be toggled via **Tools → Auto-Approve Memory Tools** or inside **Memory (`⌘M`)**. You can reset session approvals anytime via **Tools → Reset Session Tool Approvals**.
- **Tool Execution History (`⌘Y`):** Every tool call (`Allowed`, `Auto-approved`, `Denied`, `Cancelled`) is logged persistently to `~/Documents/LocalAI/history/history.json` and can be inspected or cleared under **Tools → History… (`⌘Y`) → Tool Calls**.
- **In `local-ai` CLI:** Prompts `Allow <tool>? [y/N/a(lways)/q(uit)]` before running each tool. Pass `--yes` to auto-approve in non-interactive scripts, or `--no-tools` / `/tools off` to disable tools completely.
- **Anti-Loop & Placeholder Guards:** `LocalAI.app` automatically breaks out of repeated identical tool calls or runaway auto-approved memory tool loops in a single turn, and `save_memory` rejects placeholder entries so small local models cannot pollute `MEMORY.md`.
- **Output Truncation:** Tool output is truncated at `8,000` characters (`LocalTools.maxOutputChars`) to prevent blowing up the LLM context window.

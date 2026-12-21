<div align="center">

<img src="assets/maqamai_code_wallpaper.jpg" alt="Maqamai Code Banner" width="100%" style="border-radius: 12px; max-height: 360px; object-fit: cover;" />

# 🚀 Maqamai Code v8.2.0

**Autonomous Software Engineering & Systems Agent Built Entirely in Rust**  
*Heavy Tasks • 13-Provider Pool • 100+ Keys • Native Function Calling*

> **Developer / Creator:** Telegram [@ixi_s]

[![Rust](https://img.shields.io/badge/Built%20With-Rust-orange?style=for-the-badge&logo=rust)](https://www.rust-lang.org/)
[![Version](https://img.shields.io/badge/Version-8.2.0-blue?style=for-the-badge)](https://github.com/almtwrsalahahmedyn/maqamai-code-v8.2-open-source)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](#-license)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen.svg?style=for-the-badge)](CONTRIBUTING.md)

[Overview](#-overview) • [Key Features](#-key-features) • [Built-in Tools](#-built-in-tools-tools) • [Installation](#-building--installation) • [Configuration](#-configuration) • [Usage](#-usage) • [Contributing](#-contributing) • [License](#-license)

</div>

---

## 💡 Overview

**Maqamai Code** is an autonomous software engineering and systems agent operating directly from the command line (CLI). It is engineered specifically to handle complex and heavy programming tasks with high speed and absolute security via **Native Function Calling**.

---

## ✨ Key Features

- **Heavy Tasks Support (`--heavy`, `--auto-continue`):** Execute up to **150 automatic steps** (extendable to 300), command timeouts of up to **900 seconds**, automatic logging to `~/.maqamai/logs/`, and state resumption via `save_checkpoint` in `PROJECT_STATE.md`.
- **Smart Concurrency & Sub-agents:** Parallel execution of reading groups and multi-sub-agents (`JoinSet`) up to 20 steps with sub-agent context compression.
- **13-Provider Pool & 100+ Keys Vault:** Instant key import via `maqamai-code --import-keys auto keys.txt` and vault inspection via `/keys` (stored locally in `~/.maqamai/free_providers.json` or custom `MAQAM_VAULT_PATH`).
- **Maximum Security & Hygiene:** Isolated credentials outside the codebase (`~/.maqamai/config.json`), automatic secret redaction in logs, project boundary protection with centralized backups (`~/.maqamai/backups/`), and rollback support via `/undo` and `/diff`.
- **Advanced CLI Experience:** Built on `rustyline` (history, arrow navigation, multi-line paste), safe interrupt handling via `Ctrl+C`, and non-interactive scripted execution via `-p`.

---

## 🛠️ Built-in Tools (Tools)

### ⚡ New Accuracy & Speed Tools in v8.2.0 (`src/tools_ext.rs`)

| Tool Name | Description & Usage | Mode |
| :--- | :--- | :---: |
| **`read_many`** | Read multiple files and line ranges in a single call (`src/main.rs:10-80` or `src/x.rs#L10-L80`) | Read Only ✔ |
| **`search_code`** | Advanced regex code search with line numbers, context, and glob filtering (auto-skips `target/`, `node_modules/`, `.git/`) | Read Only ✔ |
| **`outline`** | Extract symbol outlines (functions, types, classes) for Rust, Python, JS/TS, Go, Java, Kotlin, C/C++, PHP, Ruby, Swift | Read Only ✔ |
| **`apply_patch`** | Apply atomic `unified diff` patches (all changes succeed or none), with automatic backup, dry-run, and reverse support | Modify ✘ |
| **`fetch_url`** | Perform HTTP requests (headers/JSON/form) with HTML cleaning, offset/limit pagination, and `save_to` support | Read Only ✔ |
| **`json_query`** | Precise JSON path querying such as: `data.items[0].name` or `results[*].id` | Read Only ✔ |
| **`diff_files`** | Compare unified diffs between two files or between a file and its `HEAD~1` revision | Read Only ✔ |

### 🧰 Core Tools (`src/tools.rs`)
- **File Management:** `read_file`, `write_file`, `edit_file`, `multi_edit`, `delete_file`, `move_file`, `list_dir`, `search_files`.
- **System & Network:** `execute` (with live output and up to 900s timeout), `run_background`, `manage_background`, `http_check`, `browser_open`, `browser_interact`.
- **Planning & Memory:** `update_steps`, `ask_user`, `save_checkpoint`, `invoke_subagent`, `memory_save`, `memory_search`, `project_brain_update`.

---

## 📦 Building & Installation

### Prerequisites:
- **Rust & Cargo** (Latest stable version).

### Build steps:
```bash
git clone https://github.com/almtwrsalahahmedyn/maqamai-code-v8.2-open-source.git
cd maqamai-code-v8.2-open-source
cargo build --release
sudo cp target/release/maqamai-code /usr/local/bin/maqamai-code
```
*(In Termux environment: `cp target/release/maqamai-code $PREFIX/bin/maqamai-code`)*

---

## ⚙️ Configuration

The codebase contains no hardcoded gateway URLs or API keys. Before running, configure your credentials using one of the following methods:

1. **Environment Variables:**
```bash
export MAQAM_CLI_URL="https://your-gateway.example.com/api/cli-agent"
export MAQAM_CLI_TOKEN="YOUR_GATEWAY_TOKEN"
```

2. **Command Line (saved automatically to `~/.maqamai/config.json`):**
```bash
maqamai-code --url "https://your-gateway.example.com/api/cli-agent" --token "YOUR_GATEWAY_TOKEN"
```

3. **Directly in `~/.maqamai/config.json`:**
```json
{
  "api_url": "https://your-gateway.example.com/api/cli-agent",
  "server_token": "YOUR_GATEWAY_TOKEN"
}
```

---

## 💻 Usage

- `maqamai-code` — Run and automatically resume the current directory session.
- `maqamai-code -p "Task description"` — Execute a single task and exit (supports stdin pipe).
- `maqamai-code --new` — Start a fresh session for the current directory.
- `maqamai-code --supervised` / `--auto-approve` — Control permission modes.
- `maqamai-code -m <model>` / `--max-steps <N>` / `-C <dir>` — Customize model, maximum steps, and working directory.

**Interactive Session Commands:**
`/status` · `/new` · `/mode` · `/model` · `/memory` · `/skills` · `/diff` · `/undo` · `/bg` · `/compact` · `/evolve` · `/debug` · `/help` · `exit`

---

## 🔒 Security Update in v8.2.0 (`src/prompt.rs`)
The security section in the system prompt has been reinforced and refined to prevent jailbreaks or CAPTCHA bypasses, strictly prevent secret leaks or printing, and ensure absolute data privacy.

---

## 🤝 Contributing

We warmly welcome contributions from the community! Whether it's bug fixes, feature enhancements, documentation improvements, or new tools:

1. Fork the repository.
2. Create your feature branch (`git checkout -b feature/amazing-feature`).
3. Commit your changes (`git commit -m 'Add some amazing feature'`).
4. Push to the branch (`git origin push feature/amazing-feature`).
5. Open a Pull Request.

Please make sure your code passes formatting and testing before submitting.

---

## 📄 License

This project is open-source software released under the **MIT License**. Feel free to use, modify, and distribute it.

---
*Developed with ❤️ by [@ixi_s] (Telegram)*

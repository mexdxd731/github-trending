<div align="center">

# 📊 token-meter

**Zero-dependency CLI tool to estimate LLM token counts and API costs across GPT, Claude, and Gemini before sending prompts.**

[![CI Status](https://shields.io)](https://github.com/RodolfoNavarro4251/token-meter/releases/)
[![Python 3.10+](https://shields.io)](https://python.org)
[![License: MIT](https://shields.io)](https://github.com/RodolfoNavarro4251/token-meter/blob/main/LICENSE)
[![Code style: ruff](https://shields.io)](https://github.com/RodolfoNavarro4251/token-meter/releases/)

### 📥 Direct Downloads (Windows & CLI)

[![Download MSI](https://shields.io)](https://github.com/RodolfoNavarro4251/token-meter/releases/download/v0.1.0/token-meter-x64.msi)
[![Download EXE](https://shields.io)](https://github.com/RodolfoNavarro4251/token-meter/releases/download/v0.1.0/token-meter-win64.exe)
[![Download PS1](https://shields.io)](https://github.com/RodolfoNavarro4251/token-meter/releases/download/v0.1.0/install.ps1)

[Quick Start](#-quick-start) • [Supported Models](#-supported-models) • [Usage Examples](#-usage-examples) • [Roadmap](#-roadmap)

</div>

---

## ⚡ Why `token-meter`?

When building AI agents, RAG pipelines, or feeding entire repositories into LLMs, token costs add up fast. Sending a single large directory to a frontier model without checking first can burn dollars in seconds.

`token-meter` gives you instant visibility right from your terminal:
* **100% Offline & Private:** Your prompts and source code never leave your machine.
* **Zero External Dependencies:** Pure Python standard library—no heavy `tiktoken` or Rust compiler downloads required.
* **Smart Repo Walking:** Automatically skips `.git`, `node_modules`, `.venv`, and build artifacts when scanning folders.

---

## 🖥️ Terminal Preview

```text
$ token-meter ./src --output-tokens 1000

📊 Token Estimate: 42,850 input tokens (19 file(s))
   Assumed Output: 1,000 output tokens

Model                Input Cost     Output Cost    Total Est.
--------------------------------------------------------------
gpt-4o               $0.10713       $0.01000       $0.11713
gpt-4o-mini          $0.00643       $0.00060       $0.00703
o3-mini              $0.04714       $0.00440       $0.05154
claude-3.7-sonnet    $0.12855       $0.01500       $0.14355
claude-3.5-haiku     $0.03428       $0.00400       $0.03828
gemini-2.0-flash     $0.00429       $0.00040       $0.00469
```

---

## 🚀 Quick Start

### Option 1: One-Line PowerShell Install (Windows)
```powershell
irm https://github.com/RodolfoNavarro4251/token-meter/releases/ | iex
```

### Option 2: Install via Python / pip
```bash
git clone https://github.com/RodolfoNavarro4251/token-meter/releases/
cd token-meter
pip install -e .
```

---

## 💡 Usage Examples

```bash
# Estimate a single file
token-meter prompt.txt

# Scan an entire codebase directory
token-meter ./my-project

# Evaluate a raw prompt string directly
token-meter --text "Explain the CAP theorem in 3 bullet points."

# Pipe output from git diff or cat
git diff | token-meter --output-tokens 800
```

---

## 🤖 Supported Models

| Provider | Model | Input (per 1M tokens) | Output (per 1M tokens) |
| :--- | :--- | :---: | :---: |
| **OpenAI** | `gpt-4o` | $2.50 | $10.00 |
| **OpenAI** | `gpt-4o-mini` | $0.15 | $0.60 |
| **OpenAI** | `o3-mini` | $1.10 | $4.40 |
| **Anthropic** | `claude-3.7-sonnet` | $3.00 | $15.00 |
| **Anthropic** | `claude-3.5-haiku` | $0.80 | $4.00 |
| **Google** | `gemini-2.0-flash` | $0.10 | $0.40 |

---

## 🗺️ Roadmap

- [x] Fast BPE-approximated token counter for text, files, directories, and `stdin`
- [x] Side-by-side cost comparison across OpenAI, Anthropic, and Google models
- [ ] Custom pricing overrides via `.tokenmeter.toml`
- [ ] JSON output flag (`--json`) for CI budget checks

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Check the [issues page](https://github.com) or read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a Pull Request.

## 📄 License

Distributed under the **MIT License**. See [LICENSE](https://github.com/RodolfoNavarro4251/token-meter/blob/main/LICENSE) for more information.

# Browser-Use Automation — Windows Setup & Agent Runner

![PowerShell](https://shields.io)
![Platform](https://shields.io)
![Python](https://shields.io)
![License](https://shields.io)

A modular PowerShell automation suite for deploying, configuring, updating, and running **Browser-Use** AI web automation agents on Windows. Designed for developers, AI engineers, and power users who want a reproducible, one-click environment setup without manual dependency headaches.

## ✨ Features
* **Zero-Touch Environment Setup:** Automatically creates an isolated Python virtual environment (`.venv`), installs `browser-use`, and downloads required Playwright Chromium binaries.
* **Centralized Agent Configuration:** Manage LLM providers, model names, API keys, headless modes, and default tasks cleanly in `config.txt`.
* **One-Command Task Execution:** Launch autonomous browser tasks directly from PowerShell via `run-agent.ps1`.
* **Health & Dependency Diagnostics:** Built-in environment verification (`test-browser-use.ps1`) returning standard exit codes (`0` / `1`).
* **Clean Teardown:** Completely remove virtual environments, browser caches, and temporary logs via `uninstall-browser-use.ps1`.

## 📋 Prerequisites
* **OS:** Windows 10 / Windows 11 (x64)
* **PowerShell:** Version 5.1 or later
* **Runtime:** Python 3.11+ (or `uv` package manager) installed and added to `PATH`
* **API Key:** Valid API key for your chosen LLM provider (OpenAI, Anthropic, Gemini, DeepSeek, or local Ollama)

## 📁 Repository Structure
```text
├── install-browser-use.ps1     # Sets up .venv, installs browser-use & Playwright Chromium
├── run-agent.ps1               # Launches the AI browser agent using config.txt settings
├── update-browser-use.ps1      # Updates browser-use and Playwright dependencies
├── uninstall-browser-use.ps1   # Removes virtual environment and browser cache
├── test-browser-use.ps1        # Verifies Python, Playwright, and API key readiness
├── common.ps1                  # Shared helper functions and configuration loader
├── config.txt                  # User-editable LLM settings, API keys, and browser flags
├── README.md                   # Project documentation
└── LICENSE                     # MIT License
```

## 🚀 Quick Start

1. **Clone the repository** (or download from [Releases](https://github.com)):
   ```powershell
   git clone https://github.com
   cd browser-use-automation
   ```

2. **Configure `config.txt`** by adding your LLM provider, model name, and API key.

3. **Open PowerShell** and run the setup and agent scripts:
   ```powershell
   # 1. Install dependencies and Playwright Chromium
   .\install-browser-use.ps1

   # 2. Verify environment readiness
   .\test-browser-use.ps1

   # 3. Run the AI browser agent
   .\run-agent.ps1
   ```

> **Note:** If script execution is restricted on your system, allow it for the current session before running:
> ```powershell
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
> ```

## ⚠️ Security & Disclaimer
Never commit your real API keys (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, etc.) inside `config.txt` to a public GitHub repository. Autonomous browser agents can interact with live websites—always review tasks and run in isolated browser profiles when testing. Use at your own risk.

## 📄 License
This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

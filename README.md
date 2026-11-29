# HANDY AI

A desktop assistant for **Windows 11** that operates your computer for you. Speak or type a request; HANDY plans the steps, drives real apps and files, and **checks the real result of every action** before reporting success.

- Talk to it ("Hey Handy" or push-to-talk) or type
- Works with files, processes, Excel, web search, apps, screen reading, clicking and typing
- **Destructive actions pause until you approve them**
- Reasoning runs on **Claude** (your own Anthropic API key) or fully **locally with [Ollama](https://ollama.com)**, free with no key, where nothing leaves your PC
- Speech, screen reading and automation always run locally

## Download

Get the latest installer from the **[Releases page](../../releases/latest)**:

| File | Use |
|---|---|
| `HANDY.AI_0.1.0_x64-setup.exe` | Recommended installer |
| `HANDY.AI_0.1.0_x64_en-US.msi` | Same app, MSI format (for IT deployment) |

It installs for your user account only, so no admin rights are needed. Voice models are included, so voice works offline right away.

### "Windows protected your PC"

The installer is not code-signed yet, so Windows SmartScreen will warn you. Click **More info → Run anyway**.

## Getting started

1. Install and start HANDY AI.
2. Choose your AI model in **Settings → AI model**:
   - **Claude**: paste an Anthropic API key from [console.anthropic.com](https://console.anthropic.com). It is stored encrypted on your PC.
   - **Local Ollama**: install [Ollama](https://ollama.com/download), then use **Start Local Ollama** and **Download Model** in Settings. Models with tool calling (e.g. `qwen3`, `llama3.1`) work best.
3. Say "Hey Handy" or type a request.

## Safety

HANDY AI controls your real PC. Recommended:

- Keep **Ask before destructive actions** turned on.
- Use an API key dedicated to HANDY, with a spending limit set in the Anthropic console, or use Local Ollama.
- If something unexpected happened, review `%LOCALAPPDATA%\HandyAI\data\audit.jsonl`.

## Requirements

- Windows 11 (64-bit)
- WebView2 runtime (preinstalled on Windows 11)
- An Anthropic API key **or** Ollama

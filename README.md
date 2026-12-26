# PromptStorm CLI

> **Early prototype (June 2026).** PromptStorm was an early experiment in having AI models work with and challenge each other. It is kept here as a record of that idea and is not actively maintained.
>
> **早期原型（2026 年 6 月）**：這是讓 AI 互相討論、互相檢驗的早期實驗，保留作為紀錄，目前沒有持續維護。

PromptStorm lets you steer terminal sessions between two AI participants through Vercel AI Gateway. It supports debates, collaborative discussions, and character dialogue.

## Features

- Run `debate`, `discussion`, or `dialogue` sessions from the terminal.
- Configure two participant models and one conclusion model.
- Add human input between model turns.

## Requirements

- Python 3.11+
- A Vercel AI Gateway API key
- Gateway credits or billing enabled

## Install

### macOS

```bash
brew install pipx
pipx ensurepath
pipx install git+https://github.com/jryzhe/PromptStorm.git
```

### Linux

Install `pipx` with your package manager, then install PromptStorm:

```bash
python3 -m pipx ensurepath
python3 -m pipx install git+https://github.com/jryzhe/PromptStorm.git
```

### Windows PowerShell

```powershell
py -m pip install --user pipx
py -m pipx ensurepath
py -m pipx install git+https://github.com/jryzhe/PromptStorm.git
```

Restart your terminal if `promptstorm` is not found after installation.

## Setup

```bash
promptstorm setup
```

`setup` stores your API key and default models in the user config directory:

- macOS / Linux: `~/.config/promptstorm/.env`
- Windows: `%APPDATA%\promptstorm\.env`

After entering your API key, `setup` prompts for the Player A, Player B, and report models.
Use models available in your Vercel AI Gateway account:

```text
https://vercel.com/ -> ai-gateway -> models
```

Environment variables override config values. A `.env` file in the current directory can also override the global config for that folder.

Supported config keys:

```text
AI_GATEWAY_API_KEY
PLAYER_A_MODEL
PLAYER_B_MODEL
REPORT_MODEL
```

## Usage

```bash
promptstorm debate
promptstorm discussion
promptstorm dialogue
```

For local development from a cloned repo:

```bash
python3 -m pip install -e .
python3 main.py debate
python3 -m promptstorm --help
python3 -m unittest discover -s tests
```

Each session asks for:

```text
Player A persona >
Player B persona >
Topic >
```

Personas are optional. Topic is required.

After the initial turns, the control panel lets you choose whether A, B, or neither currently has the stronger direction, add your own input, continue for more rounds, or output the final conclusion.

## Notes

- `.env` parsing is implemented in `src/promptstorm/config.py`; `python-dotenv` is not required.
- If a live model is rate-limited, PromptStorm retries before stopping the remaining model turns and letting you finish with the available transcript.
- If the conclusion model fails, PromptStorm prints a local fallback summary instead of losing the session.

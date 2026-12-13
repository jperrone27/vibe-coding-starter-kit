# macOS Setup Guide

**Purpose:** Give your AI coding agent (or you) a clean, verified reference for installing and checking the core starter kit tools on macOS.

This guide follows the **Agent Tasks** model in `README.md`. Once you finish the manual steps in [Agent Harnesses and Claude Code Setup](agent-harnesses.md), you can ask your agent to check which tools are already installed and run the **Agent-assisted** commands below—while you review and approve each command and complete the few **Manual** clicks macOS requires.

On macOS, commands run in the **Terminal** app (`Command + Space`, type `Terminal`), which uses the `zsh` shell. Replace placeholders in `<angle-brackets>` with your own values.

## 1. uv and Python (Required)

**What they do:** **Python** runs `.py` scripts for automation, data cleanup, and small apps. **`uv`** (by Astral) manages Python versions, packages, and **virtual environments**—isolated project folders (`.venv`) so one project's packages never break another's.  
**Why you need them:** Installing `uv` first lets your agent manage Python cleanly with one workflow (use `uv` as your main workflow, or `python3 -m pip` inside an active virtual environment as an alternative—never mix both in the same environment).

1. **Agent-assisted (Terminal):** Install `uv` using the [official uv installation guide](https://docs.astral.sh/uv/getting-started/installation/):
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```
   *(Alternative with Homebrew: `brew install uv`.)*
2. **Agent-assisted (Terminal):** Open a fresh shell (or run `source $HOME/.local/bin/env`), verify `uv`, and install a current stable Python release (or install via the [official Python downloads page](https://www.python.org/downloads/)):
   ```bash
   uv --version
   uv python install
   python3 --version
   ```
   Expected output: `uv 0.x.x` and `Python 3.x.x`.

**Common problem:** Terminal prints `zsh: command not found: uv` or `python: command not found`.  
**Fix:** Open a new Terminal window so `PATH` refreshes, and use `python3` (or `uv run python`) on macOS.

## 2. Git and GitHub CLI (`gh`) (Required)

**What they do:** **Git** tracks project snapshots locally; **`gh`** is GitHub's official command-line tool for creating repos and authenticating cleanly.  
**Why you need them:** Save working checkpoints before agent edits and sync with your GitHub account.

1. **Agent-assisted (Terminal):** Check Git:
   ```bash
   git --version
   ```
2. **Manual:** If macOS prompts to install **Xcode Command Line Tools**, click **Install**. (See [official Git macOS docs](https://git-scm.com/downloads/mac).)
3. **Agent-assisted (Terminal):** Configure your Git identity:
   ```bash
   git config --global user.name "<Your Name>"
   git config --global user.email "<your-email@example.com>"
   ```
4. **Manual + Agent-assisted:** Make sure you created your [GitHub account](https://github.com/signup). Your agent can optionally install `gh` (`brew install gh` via the [GitHub CLI docs](https://cli.github.com/)), and you complete `gh auth login` manually in your browser.

**Common problem:** `xcrun: error: invalid active developer path`.  
**Fix:** Run `xcode-select --install` and approve the macOS dialog.

## 3. Visual Studio Code (`code`) (Recommended)

**What it does:** VS Code is an editor that combines your project files, terminal, diffs, and coding-agent extension in one window.  
**Why you need it:** Reviewing agent edits visually is much easier than reading raw terminal output.

1. **Manual (or Agent-assisted with Homebrew `brew install --cask visual-studio-code`):** Download from the [official VS Code page](https://code.visualstudio.com/download) and drag **Visual Studio Code** into **Applications**.
2. **Manual:** In VS Code, press `Command + Shift + P`, run `Shell Command: Install 'code' command in PATH`, and install your coding-agent extension from the Extensions panel.
3. **Terminal:** Verify:
   ```bash
   code --version
   ```
   Expected output: three lines starting with a version number.

**Common problem:** `zsh: command not found: code`.  
**Fix:** Confirm VS Code is in `/Applications`, rerun **Install 'code' command in PATH**, and reopen Terminal.

## 4. Node.js (`node` / `nvm`) and Containers (Optional)

**What they do:** **Node.js** runs JavaScript outside a browser (for web apps, static site generators, and JavaScript CLIs). It is **not** required for Python scripts or native coding-agent installers. **Podman** or **Docker** runs containers when you reach advanced projects (see [Docker Basics](advanced/docker.md)).

1. **Manual (simplest) or Agent-assisted:** Install the **LTS** (Long-Term Support) `.pkg` from the [official Node.js download page](https://nodejs.org/en/download), or ask your agent to install Node LTS via `nvm` if you need multiple Node versions.
2. **Terminal:** Confirm in a fresh Terminal:
   ```bash
   node --version
   ```
   Expected output: `v26.x.x` (or another active LTS release).

**Common problem:** `node: command not found` right after installation.  
**Fix:** Quit and reopen Terminal and VS Code so your updated `PATH` loads.

## Practical Example: Handing Setup to Your Agent

Paste this prompt into your signed-in coding agent inside the starter kit folder:

```text
Read docs/setup-macos.md and check which of uv, python3, git, code, gh, and node are already installed on my Mac. Show me a short status table first, then walk me through installing only what is missing one command at a time. Ask before running any install command and tell me whenever a step requires a manual click.
```

## Next Step

Run and customize your first script in the [First Project Walkthrough](first-project.md).

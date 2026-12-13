# Windows Setup Guide

**Purpose:** Give your AI coding agent (or you) a clean, verified reference for installing and checking the core starter kit tools on Windows.

This guide follows the **Agent Tasks** model in `README.md`. After completing the manual setup in [Agent Harnesses and Claude Code Setup](agent-harnesses.md), you can ask your coding agent to check what is missing and run the **Agent-assisted** commands below in **PowerShell**—while you approve each command and handle the few **Manual** installer prompts Windows requires.

To open **PowerShell**, press the Windows key, type `PowerShell`, and open **Windows PowerShell** (or **Terminal** on Windows 11). Whenever a tool updates `PATH` (Windows's command search list), close and reopen PowerShell. Replace placeholders in `<angle-brackets>` with your own values.

*(Planning to go beyond basic scripts or websites? Consider installing [WSL on Windows](advanced/wsl.md) first as a manual administrator step.)*

## 1. uv and Python (Required)

**What they do:** **Python** runs `.py` scripts for automation, data cleanup, and small apps. **`uv`** (by Astral) manages Python versions, packages, and **virtual environments**—isolated `.venv` folders inside each project so packages never clash across projects.  
**Why you need them:** Use `uv` as your primary Python workflow (or `python -m pip` inside an active virtual environment as an alternative—do not mix both in the same environment).

1. **Agent-assisted (PowerShell):** Install `uv` using the [official uv installation guide](https://docs.astral.sh/uv/getting-started/installation/):
   ```powershell
   powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
   ```
   *(Alternative: `winget install --id=astral-sh.uv -e`.)*
2. **Manual + Agent-assisted:** Reopen PowerShell, verify `uv`, and install a current stable Python release via `uv` (or the [official Python Windows installer](https://www.python.org/downloads/) with **Add python.exe to PATH** checked):
   ```powershell
   uv --version
   uv python install
   python --version
   ```
   Expected output: `uv 0.x.x` and `Python 3.x.x`.

**Common problem:** Typing `python` opens the Microsoft Store instead of printing a version.  
**Fix:** Open Windows Settings > **App execution aliases**, turn off `python.exe` and `python3.exe`, and reopen PowerShell.

## 2. Git and GitHub CLI (`gh`) (Required)

**What they do:** **Git** tracks project snapshots locally; **`gh`** is GitHub's official CLI for managing repositories and authentication.  
**Why you need them:** Save working checkpoints before agent edits and push safely to GitHub.

1. **Agent-assisted (PowerShell) or Manual:** Install Git via `winget install --id Git.Git -e --source winget` or the [official Git Windows installer](https://git-scm.com/downloads) (keep default options).
2. **Agent-assisted (PowerShell):** Reopen PowerShell, verify Git, and set your identity:
   ```powershell
   git --version
   git config --global user.name "<Your Name>"
   git config --global user.email "<your-email@example.com>"
   ```
   Expected output: `git version 2.x.x.windows.1`.
3. **Manual + Agent-assisted:** Create your free [GitHub account](https://github.com/signup). Your agent can optionally install `gh` (`winget install --id GitHub.cli -e` via the [GitHub CLI docs](https://cli.github.com/)), and you complete `gh auth login` manually in your browser.

**Common problem:** `git` is not recognized in PowerShell after installing.  
**Fix:** Close and reopen PowerShell (and VS Code) so Windows reloads `PATH`.

## 3. Visual Studio Code (`code`) (Recommended)

**What it does:** VS Code is an editor that brings your project folders, integrated PowerShell terminal, diffs, and coding agent into one window.  
**Why you need it:** Reviewing highlighted file diffs in VS Code makes checking agent edits fast and clear.

1. **Agent-assisted (PowerShell) or Manual:** Run `winget install --id Microsoft.VisualStudioCode -e` or download the Windows User Installer from the [official VS Code page](https://code.visualstudio.com/download) (make sure **Add to PATH** is checked).
2. **Manual:** Open VS Code and install your coding-agent extension from the Extensions sidebar (`Ctrl + Shift + X`).
3. **Terminal (new PowerShell):** Verify:
   ```powershell
   code --version
   ```
   Expected output: three lines starting with a version number.

**Common problem:** `code is not recognized`.  
**Fix:** Restart PowerShell, or rerun the VS Code installer with **Add to PATH** checked.

## 4. Node.js (`node`) and Containers (Optional)

**What they do:** **Node.js** runs JavaScript outside a browser (for web apps, static site generators, and JavaScript CLIs). It is **not** required for Python scripts or every coding-agent installer. **Podman** or **Docker** runs containers for advanced projects (see [Docker Basics](advanced/docker.md)).

1. **Manual (simplest) or Agent-assisted:** Install the **LTS** (Long-Term Support) release from the [official Node.js download page](https://nodejs.org/en/download), or run `winget install --id OpenJS.NodeJS.LTS -e`.
2. **Terminal (new PowerShell):** Confirm:
   ```powershell
   node --version
   ```
   Expected output: `v26.x.x` (or another active LTS release).

**Common problem:** `node` is not recognized right after installing.  
**Fix:** Close and reopen PowerShell and VS Code completely.

## Practical Example: Handing Setup to Your Agent

Paste this prompt into your signed-in coding agent inside the starter kit folder:

```text
Read docs/setup-windows.md and check which of uv, python, git, code, gh, and node are already installed on my Windows machine. Show me a short status table first, then walk me through installing only what is missing one command at a time. Ask before running any install command and tell me whenever a step needs a manual click.
```

## Next Step

Run and customize your first script in the [First Project Walkthrough](first-project.md).

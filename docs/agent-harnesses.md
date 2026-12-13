# Agent Harnesses and Claude Code Setup

**Purpose:** Complete the first manual user task—install and authenticate your AI coding agent—so it can assist with installing the rest of your tools and building projects.

An AI model by itself only reads text and replies with text. An **agent harness** is the application wrapped around the model that lets it read files in your project folder, propose edits, run terminal commands (with your approval), and show you the results.

This guide uses **Claude Code** (Anthropic's official coding agent) as the primary example, though similar sign-in and permission concepts apply to tools like Google Antigravity or OpenAI Codex. Always check the [official Claude Code documentation](https://code.claude.com/docs) for the latest supported platforms and commands.

## Accounts and Billing: Know Before You Sign In

AI coding agents are usually not free for ongoing use. Before authenticating, understand how billing options differ:

- **Paid consumer or team subscription (such as Claude Pro, Max, or Team):** You sign in with your normal Claude account in your browser. Usage draws from your subscription allowance rather than a separate per-request bill.
- **API account and API key:** An **API** (Application Programming Interface) lets software talk directly to an AI provider on a pay-as-you-go basis. An **API key** is a secret password for that billing account.
- **Separate arrangements:** A chat subscription does **not** automatically include unlimited API credits, and an API account is billed separately from a chat subscription.

> **Important:** If you set an `ANTHROPIC_API_KEY` environment variable on your computer, Claude Code uses pay-as-you-go API billing instead of your Claude subscription. Only set an API key if you intend to pay via the API Console.

## Option A: Install the Claude Code Terminal CLI First (Fastest Agent-First Path)

Because your agent can help install VS Code and other developer tools later, installing the standalone terminal CLI first takes one step and does **not** require Node.js:

1. **Terminal (macOS — open Terminal via `Command + Space`, type `Terminal`):**
   ```bash
   curl -fsSL https://claude.ai/install.sh | bash
   ```
2. **Terminal (Windows — open PowerShell from the Start menu):**
   ```powershell
   irm https://claude.ai/install.ps1 | iex
   ```
3. **Terminal (Both OSes — open a new terminal window to verify):**
   ```bash
   claude --version
   ```
   Expected output: a Claude Code version string.
4. **Manual:** Move into this starter kit folder (`cd /path/to/vibe-coding-starter-kit`), run `claude`, and complete sign-in in your browser.

## Option B: Use the Official VS Code Extension

If you prefer a visual side panel with inline diffs inside VS Code:

1. **Manual:** Install [Visual Studio Code](https://code.visualstudio.com/download) (or have your terminal agent install it for you) and open your starter kit folder via **File > Open Folder**. Always open a specific project folder—never your entire home directory.
2. **Manual:** Open the **Extensions** panel on the left sidebar (`Ctrl + Shift + X` on Windows, `Cmd + Shift + X` on macOS).
3. **Manual:** Search for **Claude Code** by **Anthropic** (extension ID `anthropic.claude-code`) and click **Install**.
4. **Manual:** Click the Claude Code icon and complete the browser sign-in flow.

**Common problem:** The extension opens, but refuses to edit files or cannot find your project.  
**Fix:** Open a specific project folder via **File > Open Folder** instead of an empty VS Code window.

## What Runs Locally vs. What Goes to the Provider

- **Runs locally on your machine:** Reading files, editing files, and executing terminal commands happen on your computer under your user account.
- **Sent to the AI provider:** Your prompt, file snippets the agent reads, and command output it inspects are sent over the internet so the model can generate a response.

Keep configuration minimal at first. Leave default **permission prompts** turned on so the agent asks before editing files or running commands. This repository also includes `AGENTS.md` and `CLAUDE.md` (which imports `AGENTS.md`) so Claude Code follows project safety rules automatically.

## Practical Example: A Harmless First Task

Once signed in inside the starter kit folder, try this read-only **Agent-assisted** prompt:

```text
Please read README.md and examples/python/inspect_csv.py, then explain in five bullet points what the script does. Do not edit any files or run any commands yet.
```

Confirm the agent responds clearly in plain English without modifying anything.

## Next Step

Hand off the **Agent Tasks** in `README.md` using the [macOS Setup Guide](setup-macos.md) or [Windows Setup Guide](setup-windows.md), then try the [First Project Walkthrough](first-project.md).

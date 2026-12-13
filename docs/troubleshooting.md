# Troubleshooting

**Purpose:** Diagnose and fix the most common beginner problems with terminals, Python, virtual environments, Git, AI coding agents, and CSV paths.

Every developer hits setup and path errors. Look up the symptom closest to what you see on screen and follow the fix step by step.

## Symptom 1: "Command not found" or "is not recognized"

**What you see:** `zsh: command not found: uv` (macOS) or `'python' is not recognized as an internal or external command` (Windows PowerShell).

**Likely cause:** Either the tool is not installed yet, or your terminal has not reloaded its **`PATH`** (the list of folders your computer searches for commands).

**Fixes:**
1. Close the terminal completely (and quit/reopen VS Code) so the updated `PATH` loads.
2. On macOS, use `python3` instead of `python`.
3. On Windows, if you installed Python or VS Code without checking **Add to PATH**, rerun the installer and check that option.
4. For `uv` on macOS, run `source $HOME/.local/bin/env` or restart Terminal.

## Symptom 2: Commands Fail Because You Are in the Wrong Terminal or Folder

**What you see:** PowerShell rejects a macOS command like `curl ... | sh`, or running `python3 my_script.py` says `No such file or directory`.

**Likely cause:** You copied a command meant for the other operating system, or your terminal is open in your home folder instead of your project folder.

**Fixes:**
1. Check which folder your terminal is currently in:
   - **macOS:** `pwd`
   - **Windows PowerShell:** `Get-Location`
2. Move into your project root folder:
   ```bash
   cd /path/to/your-project
   ```
3. Confirm you can see `README.md` and your project files by running `ls`.

## Symptom 3: Wrong Python Version or VS Code Interpreter

**What you see:** A script works in your terminal, but VS Code underlines imports in red or runs an older Python version.

**Likely cause:** Your computer has more than one Python installation (or a `.venv` virtual environment) and VS Code picked a different one.

**Fixes:**
1. In VS Code, press `Ctrl + Shift + P` (Windows) or `Cmd + Shift + P` (macOS).
2. Type `Python: Select Interpreter` and choose your newly installed Python 3 or the project's `.venv` interpreter.

## Symptom 4: "ModuleNotFoundError" in a Virtual Environment

**What you see:** Python says `ModuleNotFoundError: No module named '...'` right after you installed a package.

**Likely cause:** The package was installed into a different Python environment than the one running your script, or you mixed `uv` and global `pip`.

**Fixes:**
1. Stick to one workflow per project. With `uv`, run scripts through `uv run python your_script.py` so `uv` uses the project's `.venv` automatically.
2. If you use `python -m pip` instead, activate the `.venv` first (`source .venv/bin/activate` on macOS, `.venv\Scripts\Activate.ps1` in PowerShell) before both installing and running.

## Symptom 5: Git Push Asks for a Password or Fails Authentication

**What you see:** `Authentication failed` or `Permission denied` when running `git push`.

**Likely cause:** GitHub no longer accepts your account password in the terminal, or you are pushing to someone else's repository instead of your own.

**Fixes:**
1. Check where `origin` points with `git remote -v`. Make sure it is your own GitHub repository URL.
2. Complete browser sign-in through Git Credential Manager, or use the official GitHub CLI (`gh auth login`).

## Symptom 6: Coding Agent Sign-In or Unexpected Billing

**What you see:** Claude Code says you are not authenticated, uses API billing instead of your subscription, or cannot see your project files.

**Fixes:**
1. Confirm you opened a specific project folder in VS Code (**File > Open Folder**).
2. If you want to use your Claude subscription rather than pay-as-you-go API billing, check whether `ANTHROPIC_API_KEY` is set in your shell and unset it, then sign in again via `/login` or the VS Code extension panel.

## Symptom 7: CSV Path or Decoding Errors

**What you see:** `Error: File not found: datasets/my file.csv` or `Error: Could not decode '...' using utf-8-sig`.

**Fixes:**
1. If a filename contains spaces, wrap the path in quotes: `"datasets/my file.csv"`.
2. Double-check the spelling and capitalization of the filename inside `datasets/`.
3. If you see a decoding error, open the spreadsheet in Excel or Google Sheets and export it as **CSV UTF-8**, or pass `--encoding latin-1` if you know the file's encoding.

## Practical Example: Sharing a Clean Bug Report with Your Agent

When a problem still puzzles you, paste the exact command you ran and the full error message (with any secrets removed) into your coding agent, using the debugging prompt pattern in [Agentic Development Skills](agentic-development-skills.md), and ask it to explain the cause before changing any files.

## Next Step

Return to the [Documentation Index](README.md) or review [First Project Walkthrough](first-project.md) to try the workflow again.

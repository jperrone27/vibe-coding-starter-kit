# WSL on Windows

**Purpose:** Set up Windows Subsystem for Linux (WSL 2) on Windows, connect it to VS Code, and store project files in the right place for fast performance.

**Who this is for:** Windows users moving beyond beginner scripts who want a native Linux terminal, better compatibility with developer tools, or Docker Desktop's recommended backend. (macOS users already have a Unix-based terminal and do not need WSL.)

## Prerequisites

According to the [official Microsoft WSL installation documentation](https://learn.microsoft.com/en-us/windows/wsl/install), you need:

- **Windows 10** (version 2004 or higher, Build 19041+) or **Windows 11** (64-bit).
- **Hardware virtualization** enabled in your computer's BIOS/UEFI settings (enabled by default on most modern PCs).
- **Administrator access** on Windows to install the WSL feature.

## Step 1: Install WSL (Manual Administrator Action)

Installing WSL modifies Windows system features, so perform this step yourself—never let an AI agent run administrator system installers on your behalf.

1. **Manual:** Press the Windows key, type `PowerShell`, right-click **Windows PowerShell**, and select **Run as administrator**.
2. **Manual:** Accept the Windows User Account Control (UAC) prompt.
3. **Terminal (Admin PowerShell):** Run Microsoft's single install command:
   ```powershell
   wsl --install
   ```
   This enables WSL 2 and installs Ubuntu (the default Linux distribution).
4. **Manual:** Restart your computer when prompted.
5. **Manual:** After rebooting, an Ubuntu window opens automatically. Create a lowercase Linux username and a password (you will not see dots or stars while typing the password—that is normal in Linux).

Confirm your WSL version in a normal PowerShell window:
```powershell
wsl --version
```

## Step 2: Where Your Project Files Should Live

This is the most important WSL performance rule:

- **Store WSL projects inside the Linux filesystem**—for example, `/home/<your-linux-user>/projects/` (abbreviated `~/projects/`).
- **Avoid running Linux tools against files stored in `/mnt/c/Users/...`** (your Windows `C:` drive). Crossing the Windows/Linux boundary makes Git, Python virtual environments, and Node.js builds noticeably slower and can cause file-permission headaches.

Inside Ubuntu, create a workspace folder:
```bash
mkdir -p ~/projects
cd ~/projects
```

You can still browse those Linux files from Windows File Explorer by typing `\\wsl$` in the address bar.

## Step 3: Connect VS Code to WSL

VS Code runs its user interface on Windows while running your terminal, Python interpreter, and coding agent seamlessly inside Linux.

1. **Manual:** Open **VS Code** on Windows.
2. **Manual:** Open the **Extensions** panel (`Ctrl + Shift + X`), search for **WSL** by **Microsoft** (`ms-vscode-remote.remote-wsl`), and click **Install**.
3. **Terminal (inside Ubuntu):** Navigate to a project folder inside `~/projects/` and launch VS Code connected to WSL:
   ```bash
   code .
   ```
4. **Manual:** Look at the bottom-left corner of VS Code. A blue badge reading **WSL: Ubuntu** confirms VS Code is working inside Linux.

When you open VS Code's integrated terminal now, it opens a Linux `bash` prompt instead of PowerShell.

## Step 4: Installing Tools Inside WSL

WSL has its own separate software environment from Windows. Inside your Ubuntu terminal, install Linux versions of tools you use there (such as `git`, `python3`, and `uv` via `curl -LsSf https://astral.sh/uv/install.sh | sh`), and keep your Git identity configured inside WSL as well.

## Practical Example: Running This Starter Kit in WSL

1. **Terminal (Ubuntu):** Clone the starter kit into your Linux home folder:
   ```bash
   cd ~/projects
   git clone <repository-url>
   cd vibe-coding-starter-kit
   ```
2. **Terminal (Ubuntu):** Run the example and tests using Linux Python:
   ```bash
   python3 examples/python/inspect_csv.py --help
   python3 -m unittest discover -s tests
   ```
3. **Terminal (Ubuntu):** Open the project in VS Code with `code .` and verify the bottom-left badge says **WSL: Ubuntu**.

## Next Step

Continue to [Docker Basics](docker.md) to learn how containers package applications consistently across machines.

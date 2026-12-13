# Developer Tools Explained

**Purpose:** Understand what each core developer tool does and how they work together on one simple project.

When you follow a setup guide for the first time, it can feel like you are installing a random pile of programs. Every tool in this starter kit has one clear job.

## The Core Tools

### 1. Code Editor (VS Code)
A **code editor** is like a word processor built specifically for code. Visual Studio Code (VS Code) shows your project's folder tree on the left, opens files with color-coded syntax in the middle, includes a built-in terminal at the bottom, and hosts extensions such as Claude Code.

### 2. Terminal
A **terminal** (PowerShell on Windows, Terminal on macOS, or the built-in terminal inside VS Code) lets you run programs by typing short commands. Coding agents and scripts rely on the terminal because commands are fast, repeatable, and produce exact error messages you can copy and share.

### 3. Interpreter and Runtime
Computers cannot directly understand human-readable code like Python or JavaScript; they need a program to execute it:

- An **interpreter** (such as `python` / `python3`) reads your Python script and runs it step by step.
- A **runtime** (such as **Node.js** for JavaScript) provides the engine and system access needed to run JavaScript outside a web browser.

### 4. Package Manager
A **package** is reusable code someone else wrote and published (for example, a tool for reading Excel spreadsheets). A **package manager** downloads and tracks those packages for you:

- For Python, this starter kit recommends **`uv`** (with `python -m pip` as the built-in alternative).
- For JavaScript, Node.js includes **`npm`**.

### 5. Virtual Environment
A **virtual environment** is a private, project-specific folder (usually named `.venv`) that holds a Python project's installed packages. Without one, installing a newer package for Project B could accidentally break Project A. With `uv`, creating an isolated environment takes one command (`uv venv`), and `.gitignore` keeps `.venv/` out of Git so you do not upload gigabytes of third-party files.

### 6. Git
**Git** is a local version-control tool that lives on your computer. Whenever your project reaches a working checkpoint, you record a **commit** (a labeled snapshot). If a later edit breaks something, Git lets you see exactly what changed or roll back safely.

### 7. GitHub
**GitHub** is a website that hosts Git repositories online. Git works on your laptop even without internet; GitHub gives you an online backup, a place to share projects with friends, and tools like pull requests and automated checks.

## Practical Example: How All Seven Tools Work Together

Follow the life of one small change to this starter kit's Python CSV inspector (`examples/python/inspect_csv.py`):

1. **GitHub → Git:** You clone (copy) the repository from GitHub onto your computer with Git so you have a local project folder.
2. **Code Editor (VS Code):** You open the `vibe-coding-starter-kit` folder in VS Code to browse `examples/python/inspect_csv.py` and `tests/test_inspect_csv.py`.
3. **Terminal + Interpreter:** In VS Code's built-in terminal, you run `python3 examples/python/inspect_csv.py --help` (or `python` on Windows). Python's interpreter reads the script and prints the usage instructions.
4. **Package Manager + Virtual Environment:** This starter kit's examples use Python's standard library, so no packages are needed yet. If you later expand the project to read `.xlsx` spreadsheets, you use `uv` to create a `.venv` virtual environment and install that package only for this project.
5. **AI Coding Agent + Editor:** Inside VS Code, you ask your agent to make one small improvement and review the highlighted diff before accepting it.
6. **Terminal + Tests:** You run `python3 -m unittest discover -s tests` in the terminal to verify the updated script passes every check.
7. **Git → GitHub:** Once verified, you commit the working change with Git and optionally push it to your GitHub backup.

Every tool handles one small responsibility so you stay organized and in control.

## Next Step

Read [Agentic Development Skills](agentic-development-skills.md) to learn how to give clear instructions, ask for plans, and verify an agent's work.

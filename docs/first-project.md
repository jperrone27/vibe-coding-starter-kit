# First Project Walkthrough

**Purpose:** Go from an empty folder to your first working, tested, Git-saved project using your AI coding agent.

This walkthrough does not assume any pre-written code in this repository. Instead, you create a clean project folder, let your agent build a small starter script (or follow one of the ideas in [`example-prompts/`](../example-prompts/)), verify it works, make one small improvement, and save your work with Git.

**Before you begin:** Finish the **User Tasks** in `README.md` (coding agent installed and authenticated via [Agent Harnesses and Claude Code Setup](agent-harnesses.md)) and let your agent verify Python and Git are installed (via [macOS Setup](setup-macos.md) or [Windows Setup](setup-windows.md)).

## Step 1: Create a Clean Project Folder

Keep every coding project in its own dedicated folder—ideally inside a `software_dev/` folder in your home directory (never inside iCloud, Dropbox, OneDrive, or a folder holding private documents).

1. **Manual (or Agent-assisted):** Create a new folder with no spaces in its name—for example, `software_dev/csv-inspector/` (or pick another project name from [`example-prompts/`](../example-prompts/)).
2. **Manual:** Open that project folder in **VS Code** (**File > Open Folder**) or start your coding agent inside that folder.

## Step 2: Ask Your Agent for a Plan Before Writing Code

For your first project, start small—for example, a Python script that reads a CSV file and reports its column names and row count without printing the cell contents.

Send this **Agent-assisted** planning prompt:

```text
Goal: Build a small Python script (inspect_csv.py) that takes a CSV file path on the command line, provides --help, and prints the column names and number of data rows without printing any row values.
Constraints:
- Do not write any code yet; share a short step-by-step plan first.
- Use only Python's standard library (no external packages).
- Read the file row by row instead of loading everything into memory.
- Handle missing files and bad encodings with clear error messages.
- Include basic unit tests using Python's built-in unittest module.
```

**Manual:** Read the short plan. If anything sounds overly complicated, ask the agent to simplify it before approving it to build.

## Step 3: Build and Verify Before Adding Real Data

Once you approve the plan, ask the agent to create the script and its unit tests, then verify both before adding any dataset:

1. **Agent-assisted (Terminal):** Check the script's built-in help command:
   - **macOS:** `python3 inspect_csv.py --help`
   - **Windows PowerShell:** `python inspect_csv.py --help`
2. **Agent-assisted (Terminal):** Run the automated tests the agent created:
   - **macOS:** `python3 -m unittest`
   - **Windows PowerShell:** `python -m unittest`

**Success criteria for Step 3:**
- `--help` prints clear usage instructions without needing a CSV file.
- The unit tests finish with `OK` and zero failures.

## Step 4: Test on a Small Sample Dataset (Manual)

1. **Manual:** Drop a small, non-sensitive `.csv` file (with no personal, financial, or private data—see [datasets/README.md](../datasets/README.md)) into a local `datasets/` folder, or create a tiny two-column test file (`item,category` with two sample rows).
2. **Agent-assisted (Terminal):** Run your script on the file (for example, `python3 inspect_csv.py datasets/sample.csv`) and confirm it prints the column names and row count without printing cell values.

## Step 5: Ask for One Small Improvement

Now practice iterating in small steps. Send a focused **Agent-assisted** prompt:

```text
Goal: Update inspect_csv.py so it also prints the file size in bytes (for example: "File size: 128 bytes").
Constraints:
- Keep using only Python's standard library and do not print row values.
- Update the unit tests to check the new line of output and rerun them.
```

**Manual:** Review the highlighted diff line by line in VS Code. Ask the agent to explain any unfamiliar line, then verify the updated tests and script output pass.

## Step 6: Save Your Working Project with Git

Ask your agent to initialize Git (if not already initialized), show `git status`, and commit your verified code files (skip any temporary or private CSVs):

```bash
git init
git add inspect_csv.py test_inspect_csv.py
git commit -m "Build initial CSV inspector with tests"
```

**Success criteria for Step 6:** `git status` shows a clean working tree for your code files, and you have a safe checkpoint before building your next feature.

## Next Step

Read [Privacy and Security](privacy-and-security.md) before working with real data, `.env` files, or API keys, or explore starter ideas in [`example-prompts/`](../example-prompts/).

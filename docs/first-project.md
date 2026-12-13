# First Project Walkthrough

**Purpose:** Let your AI coding agent help you verify the starter kit's Python CSV inspector, make one small improvement, check the results, and save the change with Git.

This walkthrough uses `examples/python/inspect_csv.py`. It relies only on Python's built-in standard library, so no extra packages or advanced tools are required.

**Before you begin:** Finish the **User Tasks** in `README.md` (coding agent installed and authenticated via [Agent Harnesses and Claude Code Setup](agent-harnesses.md)) and make sure Python and Git are available (via [macOS Setup](setup-macos.md) or [Windows Setup](setup-windows.md)).

## Step 1: Open the Starter Kit Folder

1. **Manual (or Agent-assisted):** If you have not already downloaded this repository, clone it in your terminal (`git clone <repository-url>` then `cd vibe-coding-starter-kit`) or unzip it into a folder such as `Documents`.
2. **Manual:** Open that `vibe-coding-starter-kit` folder in **VS Code** (**File > Open Folder**) or start your coding agent inside that directory. Never open your entire home folder.

## Step 2: Verify the Script Works Before Adding Any Dataset

You do not need any dataset file in `datasets/` to confirm the script and test suite work.

Ask your agent to run these verification commands (or run them yourself in VS Code's terminal):

1. **Agent-assisted (Terminal):** Check the script's built-in help command:
   - **macOS:** `python3 examples/python/inspect_csv.py --help`
   - **Windows PowerShell:** `python examples/python/inspect_csv.py --help`
2. **Agent-assisted (Terminal):** Run the included automated tests:
   - **macOS:** `python3 -m unittest discover -s tests`
   - **Windows PowerShell:** `python -m unittest discover -s tests`

**Success criteria for Step 2:**
- The `--help` command prints a short description and lists `csv_path` and `--encoding`.
- The test runner finishes with `OK` and zero failures.

*(Optional Node.js check: `node examples/javascript/hello.js` prints a quick greeting.)*

## Step 3: Add a Suitable CSV Dataset (Manual)

To run the inspector on real data, you need a small, non-sensitive `.csv` file in `datasets/`. Never add passwords, financial statements, or private personal data—see [datasets/README.md](../datasets/README.md).

1. **Manual:** Copy a small public or sample `.csv` file into `datasets/` (for example, `datasets/sample.csv`), or create a tiny two-column test file (`item,category` with two sample rows).
2. **Agent-assisted (Terminal):** Run the inspector on your file (replace `sample.csv` with your filename):
   - **macOS:** `python3 examples/python/inspect_csv.py datasets/sample.csv`
   - **Windows PowerShell:** `python examples/python/inspect_csv.py datasets/sample.csv`

**Success criteria for Step 3:** The output shows the file path, numbered column names, and data row count—without printing any of the row values.

## Step 4: Ask Your Coding Agent for One Small Improvement

Send this bounded **Agent-assisted** prompt to your coding agent:

```text
Goal: Update examples/python/inspect_csv.py so it also prints the file size in bytes (for example: "File size: 128 bytes").
Relevant files: examples/python/inspect_csv.py and tests/test_inspect_csv.py.
Constraints:
- Use only Python's standard library.
- Keep reading the CSV incrementally without printing row values.
- Update the unit tests to verify the new line of output.
Acceptance criteria:
- Running the script on a CSV prints the file size line.
- All tests in tests/test_inspect_csv.py pass.
```

**Manual:** Review the proposed diff line by line before accepting. Ask your agent to explain any line you do not recognize.

## Step 5: Check the Result

Have your agent run (or run yourself):

1. **Agent-assisted (Terminal):** `python3 -m unittest discover -s tests` (`python` on Windows) — confirm all tests pass.
2. **Agent-assisted (Terminal):** Rerun `inspect_csv.py` on your CSV file in `datasets/` and verify the new `File size:` line appears.
3. **Agent-assisted (Terminal):** Test a failure case with a missing path (`datasets/missing.csv`) and confirm the script prints a clean, plain-English error message instead of crashing.

## Step 6: Save Your Working Change with Git

Ask your agent to show `git status` and `git diff`, then approve staging and committing only the edited code files (not temporary or private CSVs):

```bash
git add examples/python/inspect_csv.py tests/test_inspect_csv.py
git commit -m "Show file size in CSV inspector output"
```

**Success criteria for Step 6:** `git status` shows no uncommitted changes to the code files, and your first agent-assisted improvement is saved safely in Git history.

## Next Step

Read [Privacy and Security](privacy-and-security.md) to build safe habits before working with real files or API keys.

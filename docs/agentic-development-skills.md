# Agentic Development Skills

**Purpose:** Learn practical habits for guiding an AI coding agent so it builds small, accurate changes you can understand and verify.

Working well with a coding agent is less about memorizing magic phrases and more about giving clear direction, checking results, and working in small steps.

## Nine Core Habits

1. **Describe a concrete goal:** State the exact outcome you want in one or two sentences instead of saying "make this better."
2. **Provide useful context:** Name the specific files or folders involved (for example, `examples/python/inspect_csv.py` and `tests/test_inspect_csv.py`) so the agent does not guess.
3. **Define acceptance criteria:** **Acceptance criteria** are the concrete checks that prove the task is finished (for example, "the script prints the file size in bytes and all unit tests pass").
4. **Ask for a plan on larger tasks:** Before the agent edits multiple files, ask it to outline its steps and list which files it will touch. Reviewing a five-line plan saves minutes of cleanup later.
5. **Build in small steps:** Ask for one focused change at a time. Small edits are easier to read, test, and undo if something goes wrong.
6. **Review every change:** Look at the diff (red lines removed, green lines added) in VS Code. If a line confuses you, ask the agent to explain it before accepting.
7. **Run meaningful checks:** Do not rely on the agent saying "it should work." Run the script with `--help`, test a normal input, test a bad input, and run the automated test suite.
8. **Share exact error messages:** When something breaks, copy and paste the exact command you ran and the full error output (after removing any secrets or private data). "It failed" forces the agent to guess; the real error points straight to the cause.
9. **Save working versions with Git:** Make a Git commit whenever a step works. That gives you a clean safety net before you ask for the next feature.

## Agent Instruction Files and Reusable Skills

You will see two common ways projects give an agent standing guidance:

- **Agent instruction files (`AGENTS.md`, `CLAUDE.md`):** Plain Markdown files at the root of a repository that state project rules—such as "keep changes small," "never print secrets," and "run tests after edits." Many agents read these automatically at the start of every session. In this repo, `CLAUDE.md` imports `AGENTS.md` so the rules stay in one place.
- **Reusable skills:** A **skill** is a small bundle of written instructions, checklists, and helper files for a recurring workflow (like writing tests or reviewing a pull request). A skill is **not** a model upgrade—it simply gives the same AI model a reliable recipe to follow so you do not have to retype the same instructions every time.

## Practical Prompts You Can Reuse

Ready-to-copy templates live in the `prompts/` folder ([plan](../prompts/plan-a-project.md), [build](../prompts/build-a-small-change.md), [debug](../prompts/debug-a-problem.md)). Here are four quick examples:

### Planning
```text
Goal: Add an option to examples/python/inspect_csv.py to report the number of blank rows.
Constraints: Do not edit any files yet. Use only Python's standard library.
Please share a short step-by-step plan and list the files you will change.
```

### Building
```text
Goal: Add a --delimiter option to examples/python/inspect_csv.py (default: ",").
Relevant files: examples/python/inspect_csv.py, tests/test_inspect_csv.py.
Acceptance criteria: Default behavior stays identical, --delimiter ";" works on semicolon CSVs, and python3 -m unittest discover -s tests passes.
```

### Debugging
```text
Command I ran: python3 examples/python/inspect_csv.py datasets/sales.csv
Error: Error: Could not decode 'datasets/sales.csv' using utf-8-sig.
Explain the cause in plain English before editing any files, and suggest the simplest safe fix.
```

### Reviewing
```text
Review my current Git diff in examples/python/inspect_csv.py.
Check for edge cases, unclear error messages, or unnecessary complexity. Do not edit files yet—just list findings.
```

## Practical Example: Turning a Vague Request into a Great Prompt

- **Vague:** "Fix the CSV script so it's nicer."
- **Clear:** "Update `examples/python/inspect_csv.py` so it also prints the file size in kilobytes. Keep using only the standard library, do not print any CSV cell values, update `tests/test_inspect_csv.py`, and run the tests."

The second prompt gives a clear target, firm boundaries, and an objective way to check the result.

## Next Step

Learn how to save checkpoints and publish safely in [Git and GitHub](git-and-github.md).

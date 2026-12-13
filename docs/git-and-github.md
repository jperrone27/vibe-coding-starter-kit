# Git and GitHub

**Purpose:** Learn how Git saves safe checkpoints on your computer, which GitHub steps you must do manually, and which day-to-day Git commands your coding agent can run for you.

When you experiment with an AI coding agent, things occasionally break. **Git** lets you save working snapshots so you can inspect every change or roll back to a clean state.

## Four Terms You Actually Need

- **Repository (repo):** A project folder tracked by Git, including its full history of saved snapshots.
  - A **local repository** lives on your computer's hard drive.
  - A **remote repository** is an online copy stored on **GitHub**.
- **Commit:** A saved snapshot of selected changes in your local repository, paired with a short message describing why you made the change.
- **Branch:** A separate line of work inside the same repository. Your main timeline is usually called `main`. Creating a new branch (for example, `add-column-count`) lets you test an idea without risking `main`.
- **Pull request (PR):** A GitHub page where you compare a branch against `main`, review every line that changed, and merge the branch once verified.

## Manual User Tasks vs. Agent Tasks

- **Manual (you do these):** Creating your GitHub account, deciding whether each repository is **Private** or **Public**, completing browser sign-in, and approving any `git push` before code leaves your laptop.
- **Agent-assisted (your agent can run with your approval):** Checking `git status` and `git diff`, creating branches, staging files, and writing clear commit messages.

## Checking Status and Saving a Local Change

Inside your project folder, you can ask your coding agent to run these commands (or run them in VS Code's terminal):

1. **Agent-assisted (Terminal):** Check which files changed:
   ```bash
   git status
   ```
2. **Agent-assisted (Terminal):** Inspect the exact line-by-line changes:
   ```bash
   git diff
   ```
3. **Agent-assisted (Terminal):** Stage the file you want to include in your snapshot:
   ```bash
   git add examples/python/inspect_csv.py
   ```
4. **Agent-assisted (Terminal):** Record the commit with a plain-English message:
   ```bash
   git commit -m "Improve CSV header output"
   ```

Expected output: Git prints a short commit ID and a summary such as `1 file changed, 3 insertions(+), 1 deletion(-)`. Your checkpoint is now safely stored locally.

## Publishing a Repository to GitHub

1. **Manual:** Sign into [GitHub](https://github.com/) in your browser (create a free account first if you have not already).
2. **Manual:** Click **+** (top right) > **New repository**. Choose a short name, select **Private** if you want to keep your work private, leave the "Initialize" boxes unchecked, and click **Create repository**.
3. **Agent-assisted (Terminal):** Give your agent the HTTPS URL GitHub displays (or run these commands yourself, replacing `<username>` and `<repo-name>`):
   ```bash
   git remote add origin https://github.com/<username>/<repo-name>.git
   git branch -M main
   git push -u origin main
   ```
4. **Manual:** Complete the GitHub sign-in prompt in your browser (via Git Credential Manager or `gh auth login`). See the [official GitHub authentication docs](https://docs.github.com/en/get-started/git-basics/set-up-git) if prompted for credentials.

After that first push, uploading future commits takes one command: `git push`.

## Practical Example: Using a Branch for an Agent Experiment

Suppose you want your coding agent to add a new flag to `examples/python/inspect_csv.py` without touching your working `main` branch:

1. **Agent-assisted (Terminal):** Ask the agent to create a new branch:
   ```bash
   git checkout -b add-delimiter-option
   ```
2. **Agent-assisted:** Have the agent implement the change, update `tests/test_inspect_csv.py`, and run `python3 -m unittest discover -s tests`.
3. **Manual + Agent-assisted:** Review `git diff`, then approve committing and pushing the branch:
   ```bash
   git add examples/python/inspect_csv.py tests/test_inspect_csv.py
   git commit -m "Add custom delimiter option to CSV inspector"
   git push -u origin add-delimiter-option
   ```
4. **Manual:** On GitHub, click **Compare & pull request**, review the diff, and merge when satisfied.

If an experiment does not work out, switch back with `git checkout main` and your working code remains untouched.

## Next Step

Read [Privacy and Security](privacy-and-security.md) before putting real files or API keys anywhere near a repository or AI agent.

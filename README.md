# Vibe Coding Starter Kit

This is a starter kit designed to help my semi-technical friends and family get started building their first useful scripts and small apps—no prior coding experience required.

## Intro 
- **I know no one reads anything anymore, but I strongly suggest you read this up until the "Agent Tasks" section below.**
- The workflow is designed to be mostly agent driven and assumes you have some basic knowledge of what an LLM and an agent are (if not, read [Generative AI Models and Products](docs/genai-models-and-products.md) first). 
- Naturally, it is highly recommended that you ask your preferred AI agent to explain any steps that are unfamiliar or unclear.
- AI agent "harnesses" (Claude Code or similar) provide guardrails to prevent agents from running certain scripts and accessing certain folders. **IF YOU HAVE ANY SENSITIVE DOCS ON YOUR PC, DO NOT INITIALIZE THE AGENT IN THAT FOLDER AND BE MINDFUL OF WHEN YOU CLICK "ALLOW ACCESS" TO SENSITIVE FOLDERS.**
- If you have questions that you do not wish to share with an AI agent, or you just want to talk to a human instead, feel free to ask me.

## Getting Started

Complete the **User Tasks** below, then ask your agent to complete the **Agent Tasks** and walk you through what it did and what else you need to do manually.

### Example Projects

For either starter project below: create a new folder under `software_dev/`, open your coding agent inside it, paste the prompt, and preview the result on `localhost`:

1. **Resume Website:** Drop your resume in `software_dev/my-resume-website/` and use [example-prompts/resume-website.md](example-prompts/resume-website.md) (you can host it publicly for free on GitHub Pages or Cloudflare Pages later).
2. **Car Data Plotter:** Use [example-prompts/car-data-plotter.md](example-prompts/car-data-plotter.md) in `software_dev/car-data-plotter/` and upload the 2001 Mazda Miata datalog from [`datasets/DataLog-Aug_19_2025_8-55-06-PM.csv`](datasets/DataLog-Aug_19_2025_8-55-06-PM.csv).

## User Tasks

Only do the steps below yourself—everything else can be handed off to your coding agent once it is signed in:

- Install an agentic development tool (Claude Code, Codex, Antigravity, etc.) and authenticate. 
    - See [Agent Harnesses and Claude Code Setup](docs/agent-harnesses.md) for installation, sign-in, and billing details.
- Create a GitHub account (or equivalent). 
    I suggest keeping your repositories private if you care about your content. (See [Git and GitHub](docs/git-and-github.md) for account and auth tips.)
- If using VS Code (see in the agent section below), I suggest installing your coding agent extension via the marketplace on the left side nav bar.

### Operating System Specifics

- macOS/Unix is goated so things should be pretty straightforward if you're on Mac.
- If you're on Linux there's no way you need this starter kit.
- If you're on Windows, I suggest installing [WSL (Windows Subsystem for Linux)](docs/advanced/wsl.md) if you're planning on doing anything more than build basic websites or Python scripts. You can discuss the pros, cons, and details around WSL with your agent if interested.


## Basic Rules & Patterns

Read these to avoid getting laughed at:

- `.py` are Python files, `.md` are Markdown (human-readable notes), `.js` are JavaScript files, `.ts` are TypeScript files.
- Folder names generally use hyphens or underscores between words. AVOID spaces in file and folder names.
- I like to create a `software_dev` folder in my home folder, with one subfolder per project (which you may or may not publish as a GitHub repository).
  - DO NOT develop code in a folder that is backed up by a service like Dropbox, iCloud, OneDrive, etc. Git and GitHub handle version history and cloud storage of code files.
- **Credentials, `.env`, and `.gitignore`:** Never hardcode passwords, API keys, or tokens in code or commit them to Git. Put secrets in a `.env` file and list `.env` in `.gitignore` so Git never tracks or uploads it (note: `.gitignore` only prevents *future* commits—see [Privacy and Security](docs/privacy-and-security.md)).

## Agent Tasks

Designed to be completed mostly or entirely by your coding agent—review commands before approving them, and point your agent at the guides below as needed:

- Install and verify key packages (reference guides: [macOS Setup](docs/setup-macos.md) | [Windows Setup](docs/setup-windows.md))
  - `uv` — dependency manager
  - `python` — programming language (version and packages managed via `uv`)
  - `git` — version control
  - `code` — VS Code (or equivalent IDE)
  - `gh` — GitHub CLI
  - `podman` — containerization tool (`docker` or other alternatives acceptable; see [Docker Basics](docs/advanced/docker.md))
  - `nvm` — node version manager (automatically installs `node` and `npm`, web development tools)
- Create a global `AGENTS.md` (or your tool's global instructions file, such as `~/.claude/CLAUDE.md` or `~/.codex/AGENTS.md`) containing baseline rules—such as never committing secrets, always using `.env` + `.gitignore`, keeping changes small, and verifying edits—using this repo's [`AGENTS.md`](AGENTS.md) as a starting template
- Walk through your first custom project with the [First Project Walkthrough](docs/first-project.md) and diagnose errors with [Troubleshooting](docs/troubleshooting.md)

## Docs, Datasets & Skills

- **Full documentation:** Browse all guides in the [Documentation Index](docs/README.md) (including [Privacy and Security](docs/privacy-and-security.md) and [Agentic Development Skills](docs/agentic-development-skills.md)).
- **Already comfortable coding?** Jump to the [Intermediate Learning Path](docs/intermediate.md).
- **Datasets (`datasets/`):** Drop small, non-sensitive starter CSV or JSON files in [`datasets/`](datasets/README.md) to practice with data projects.
- **Reusable skills:** https://github.com/mattpocock/skills
  - You can have your agents install these for you. 

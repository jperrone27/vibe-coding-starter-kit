# Intermediate Learning Path

**Purpose:** Give readers who already know basic coding—or beginners who have finished their first few scripts—a clear roadmap of next-level tools and when each one is worth adopting.

You do not need any of these tools to complete the beginner walkthroughs in this starter kit. Adopt them one at a time when a real project actually benefits from them.

## 1. Windows Subsystem for Linux (WSL)

**What it is:** A real Linux environment built directly into Windows.  
**When it becomes useful:** If you use Windows and start building web backends, working with Docker, or following tutorials that assume Linux/macOS terminal commands, WSL removes most Windows-specific friction.  
**Go deeper:** [WSL on Windows](advanced/wsl.md).

## 2. Dependency Management and Reproducible Environments

**What it is:** Pinning the exact third-party packages and versions a project needs using files like `pyproject.toml` and `uv.lock` (Python) or `package.json` and `package-lock.json` (JavaScript).  
**When it becomes useful:** As soon as your project moves beyond the standard library and installs external packages, or when someone else needs to run your code on a different laptop and get the same result.

With `uv`, initialize a project and add a package cleanly:
```bash
uv init
uv add <package-name>
uv run python your_script.py
```

## 3. Automated Tests

**What it is:** Small scripts that automatically run your code against known inputs and check that the outputs and error messages match expectations (such as a `test_*.py` file run with `python3 -m unittest`).  
**When it becomes useful:** Whenever a script grows past a one-off experiment. Automated tests are especially powerful with AI coding agents because the agent can run the test suite immediately after an edit to catch regressions.

As your Python tests grow, you can stay with built-in `unittest` or adopt `pytest` inside a virtual environment.

## 4. Configuration and Secrets Separation

**What it is:** Reading environment-specific values (API URLs, feature flags, API keys) from environment variables instead of hardcoding them in source files.  
**When it becomes useful:** As soon as your code connects to an external service or runs on more than one machine. Keep local secrets in an ignored `.env` file and commit a placeholder `.env.example` showing the variable names without real values.

## 5. Containers with Docker (or Podman)

**What it is:** Packaging your app together with its exact language version and system libraries inside an isolated container.  
**When it becomes useful:** When a project needs a database (like PostgreSQL), depends on Linux-only system libraries, or behaves differently on your laptop than on a teammate's machine or cloud server.  
**Go deeper:** [Docker Basics](advanced/docker.md).

## 6. Continuous Integration and Delivery (CI/CD)

**What it is:** Automated workflows (such as GitHub Actions) that run your tests and checks on a clean cloud runner every time you push a commit or open a pull request.  
**When it becomes useful:** Once you want an automatic safety net that catches broken tests before code merges into `main`.  
**Go deeper:** [CI/CD with GitHub Actions](advanced/ci-cd.md).

## 7. Deployment Basics

**What it is:** Putting a finished script, static site, or web app onto a hosted server so other people (or scheduled jobs) can use it without your laptop running.  
**When it becomes useful:** Only after your project works reliably locally and has tests. Start simple:

- **Static HTML/CSS/JS sites:** Static hosts like GitHub Pages require minimal setup.
- **Small Python/Node web apps:** Managed hosts handle servers and HTTPS certificates for you—just configure secrets in the host's dashboard, never in Git.

## Practical Example: Upgrading a Solo Script Step by Step

Suppose your CSV inspector grows into a weekly reporting tool for a small team:

1. **First:** Add a `pyproject.toml` with `uv init` only when you need a third-party library (for example, Excel export).
2. **Second:** Add unit tests covering edge cases and run them before every commit.
3. **Third:** Turn on a minimal GitHub Actions CI workflow so every pull request runs those tests automatically.
4. **Fourth:** Add Docker only if teammates hit OS-specific issues or you need to deploy the tool to a server.

Adding tools only when a concrete problem appears keeps your projects fast and easy to understand.

## Next Step

Pick whichever advanced guide matches your current bottleneck: [WSL on Windows](advanced/wsl.md), [Docker Basics](advanced/docker.md), or [CI/CD with GitHub Actions](advanced/ci-cd.md).

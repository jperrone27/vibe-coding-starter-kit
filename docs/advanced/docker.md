# Docker Basics

**Purpose:** Understand what containers do, when Docker is worth using, what licensing rules apply, and how to run a small container example.

You do not need Docker for beginner Python or JavaScript scripts. Containers shine later when a project needs a database, relies on specific Linux libraries, or must behave identically on your laptop and a cloud server.

## Four Core Docker Concepts

- **Image:** A read-only blueprint containing an operating system layer, a runtime (like Python), and your project code. Think of an image like a recipe or template.
- **Container:** A running instance created from an image. You can start, stop, or delete a container without changing your host computer's installed tools.
- **Volume:** A bridge between a folder on your computer and a folder inside a container so data (such as CSV files or database storage) survives after a container stops.
- **Port:** A numbered network doorway (such as `8000` or `3000`). Mapping a port (for example, `-p 8000:8000`) lets your browser on your laptop reach a web server running inside a container.

## Platform and Licensing Considerations

Before installing **Docker Desktop**, review the [official Docker Desktop licensing terms](https://docs.docker.com/subscription/desktop-license/):

- **Free use:** Docker Desktop is free for personal use, students and educators, non-commercial open-source projects, and **small businesses** with **fewer than 250 employees AND less than $10 million in annual revenue**.
- **Paid subscription required:** Larger companies (250+ employees or $10 million+ in annual revenue) and government entities require a paid Docker subscription (Pro, Team, or Business).
- **Open-source alternative:** If you want a free, daemonless open-source tool with nearly identical commands (`podman run`, `podman build`), consider [Podman](https://podman.io/).

## Installation Prerequisites

Check the [official Docker Desktop installation docs](https://docs.docker.com/desktop/) for your OS:

- **Windows:** 64-bit Windows 10/11 with **WSL 2** enabled (see [WSL on Windows](wsl.md)) and hardware virtualization turned on.
- **macOS:** A supported version of macOS on Apple Silicon or Intel; choose the installer matching your chip.

Installing Docker Desktop is a **Manual** download and installer step. After starting Docker Desktop, verify it in your terminal:

```bash
docker --version
```

Expected output: `Docker version 2x.x.x, build ...`.

## Practical Example: Running This Starter Kit's Tests in a Container

Suppose you want to verify `examples/python/inspect_csv.py` on a clean Linux Python environment without changing anything installed on your laptop. You do not even need to write a `Dockerfile` to try this!

1. **Manual:** Make sure **Docker Desktop** is running.
2. **Terminal (from the `vibe-coding-starter-kit` root folder):** Mount your current folder into an official Python image as a read-only **volume** and run the unit tests:
   - **macOS / Linux / WSL:**
     ```bash
     docker run --rm -v "$(pwd):/app:ro" -w /app python:3.13-slim python -m unittest discover -s tests
     ```
   - **Windows PowerShell:**
     ```powershell
     docker run --rm -v "${PWD}:/app:ro" -w /app python:3.13-slim python -m unittest discover -s tests
     ```

What each piece means:
- `--rm` deletes the temporary container automatically when the command finishes.
- `-v "...:/app:ro"` shares your repo folder into `/app` inside the container in read-only (`ro`) mode.
- `-w /app` sets the container's working directory to `/app`.
- `python:3.13-slim` is the official slim Python image pulled from Docker Hub.

When you later package your own web app, you add a small `Dockerfile` describing how to build a custom image, and pass `-p 8000:8000` to view it in your browser.

## Next Step

Learn how to run automated checks automatically on every push in [CI/CD with GitHub Actions](ci-cd.md).

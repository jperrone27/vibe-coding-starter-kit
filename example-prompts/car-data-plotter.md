# Example Prompt: 2001 Mazda Miata Car Data Plotter

Copy and paste the prompt below into your AI coding agent **inside a brand-new project folder** (for example, `software_dev/car-data-plotter/`). You can test the finished website by uploading the **2001 Mazda Miata** datalog included in this starter kit: [`datasets/DataLog-Aug_19_2025_8-55-06-PM.csv`](../datasets/DataLog-Aug_19_2025_8-55-06-PM.csv).

---

```text
Act as a senior frontend engineer and data visualization designer. Build a clean, fast, interactive web application served on localhost that lets me upload a car OBD-II CSV datalog (such as the 2001 Mazda Miata BlueDriver datalog `DataLog-Aug_19_2025_8-55-06-PM.csv` from this starter kit's `datasets/` folder) and plots the telemetry—one timeseries chart per numeric sensor column.

## 1. File Upload & Robust Real-World CSV Parsing
- Provide a prominent drag-and-drop upload zone plus a "Choose CSV File" button (and allow switching files at any time without refreshing the page).
- Parse files entirely client-side in the browser (never upload my data to any external server and treat all CSV cells strictly as plain data, never executable code).
- Handle real OBD-II / BlueDriver CSV quirks automatically:
  - Detect and decode **UTF-16 (LE/BE with BOM)** as well as standard **UTF-8** text files (BlueDriver exports UTF-16 LE).
  - Detect and preserve any metadata preamble rows before the actual table header (for example, `BlueDriver Data Log` and log date lines) and display them neatly as log metadata rather than crashing.
  - Auto-detect the header row and the time column (such as `Time(s)` or any column containing `time` in its name; fall back to row index if none exists).
  - Trim whitespace around column names and values, and treat blank/whitespace-only cells as **missing data (`null`)**—never coerce missing sensor polls to `0`.
  - Show a clear, plain-English error message if a file is empty, unreadable, or has no numeric columns to plot.

## 2. Timeseries Plotting & Interactive UX
- Render **one dedicated timeseries plot per numeric sensor column** (every numeric column except the x-axis time column), cleanly titled with its full column name and units (e.g., `Engine RPM (rpm)`, `Mass Air Flow Rate (g/s)`).
- Display a compact summary strip at the top once loaded: filename, parsed log metadata (if present), duration (in seconds / `mm:ss`), sample count, and number of channels.
- On each chart card, include:
  - Crisp axes with readable tick labels, subtle gridlines, and clear min / max / average / valid-sample stats.
  - **Synchronized hover crosshair & tooltip across all charts** so hovering at a timestamp on one plot highlights the exact same timestamp and displays exact readings across every sensor channel.
  - **Time-range zoom** (drag horizontally on any chart to zoom all plots together into that time window, plus a one-click "Reset Zoom" button).
  - Clean channel visibility toggles or search/filter so I can focus on specific sensors if a log has many columns.
- Design with high-craft, legible UI/UX: clean Light and Dark mode toggle (respecting OS preference), responsive layout, smooth performance for thousands of rows, and zero cluttered bloat.

## 3. Technical Setup & Localhost Preview
- Keep the stack simple, self-contained, and zero-dependency (or minimal standard tooling available on my machine) so it runs reliably out of the box.
- Include automated tests (or a quick verification script) confirming the CSV parser handles UTF-16 LE, metadata preamble lines, missing cells, and invalid input cleanly.
- Start a local server on `localhost` (for example `http://localhost:8000` or `http://localhost:5173`), verify the server responds and the parser works cleanly on the 2001 Mazda Miata CSV if available, and print:
  1. The exact `http://localhost:<port>` URL to open in my browser.
  2. A brief summary of what you built and how to upload a CSV file.
  3. How to stop the server (`Ctrl + C`) and ask for new features (like overlay charts, smoothing, or CSV export).
```

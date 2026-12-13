# Datasets Folder

This folder is reserved for small, non-sensitive datasets that you add manually to practice building scripts or small data apps with your coding agent.

## Where to Put Files

Place your dataset files directly in this folder (for example, `datasets/sample.csv` or `datasets/books.json`), or organize larger collections into short, lowercase subfolders such as `datasets/weather/`.

Avoid spaces in filenames so terminal commands stay simple (use `monthly-expenses.csv` instead of `monthly expenses.csv`).

## How to Reference a Dataset from a Script

Run your script from the project root folder and pass the relative path to your file (for example, with a script named `inspect_csv.py`):

- **macOS:** `python3 inspect_csv.py datasets/your-file.csv`
- **Windows PowerShell:** `python inspect_csv.py datasets/your-file.csv`

*(Ask your agent to include a `--help` flag in any command-line script it writes so you can test the script before adding a dataset.)*

## Good Starter Formats

- **CSV (Comma-Separated Values):** Plain-text tables where the first row lists column names and each following line is a record. Easy to export from Excel or Google Sheets (choose **CSV UTF-8**) and easy to read with Python's built-in `csv` module.
- **JSON (JavaScript Object Notation):** Plain-text structured data made of key-value pairs and lists. Ideal for nested data and readable with Python's built-in `json` module or Node.js.

## Documenting Datasets You Add

Whenever you add a dataset you plan to reuse or commit, note four quick details (either in a short companion `<dataset-name>.md` note or a section below):

- **Source:** Where the file came from (URL or origin).
- **License / permission:** Whether it is public domain, Creative Commons, or personal sample data you are allowed to share.
- **Columns / fields:** What each column or JSON key represents and its units (for example, USD, kilometers, UTC dates).
- **Limitations:** Missing values, date range, or known quirks.

## Privacy and Sensitive Data

Never commit—and never paste into an AI coding agent—datasets that contain private or sensitive information, including:

- Passwords, API keys, or authentication tokens.
- Bank statements, tax records, medical files, or government IDs.
- Private customer lists, personal emails, or confidential workplace data.

If you want to practice with the shape of a private spreadsheet, create a small fake CSV with the same column names and invented sample rows instead. See [Privacy and Security](../docs/privacy-and-security.md) for more details.

## Large Files

Git is built for source code and small text files, not multi-hundred-megabyte datasets. Committing very large files slows down cloning and bloats repository history permanently.

- Keep committed starter datasets small (ideally a few kilobytes to a few megabytes).
- For large datasets (tens of megabytes or more), store them outside Git (cloud storage, object storage, or a local ignored folder) and document how to download them instead.

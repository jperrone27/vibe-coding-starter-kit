# Programming Languages

**Purpose:** Learn what the most common programming and web languages do so you can pick the right one for your first project.

You do not need to learn six languages to build useful tools with an AI coding agent. Knowing what each language is good at helps you ask your agent for the simplest tool that fits your goal.

## Python

**What it is:** A general-purpose programming language known for clean, readable code.  
**Familiar examples:** Automating spreadsheet cleanup, inspecting CSV files, renaming folders of photos, analyzing data, and building simple utilities or web backends.

Python is the best starting point for most beginners in this starter kit. Its code reads almost like plain English, and its built-in **standard library** (a collection of ready-made tools included with Python) handles files, folders, CSV spreadsheets, JSON data, dates, and simple tests without installing extra packages.

## JavaScript

**What it is:** The programming language built into every web browser, which also runs on your computer via Node.js.  
**Familiar examples:** Interactive buttons on websites, calculators in a browser, browser extensions, and web applications.

Whenever something moves, filters, or updates on a webpage without reloading the whole page, JavaScript is usually doing the work. Using **Node.js**, JavaScript can also run command-line scripts on your computer—just like `examples/javascript/hello.js` in this starter kit.

## TypeScript

**What it is:** JavaScript with **type annotations**—extra labels that state whether a value is a piece of text, a number, or a list.  
**Familiar examples:** Medium and large web apps where teams want the editor to catch typos and mismatched data before the code runs.

Because TypeScript adds a translation step (called **compilation**, which turns TypeScript into plain JavaScript for browsers to run), beginners are usually better off starting with plain Python or plain JavaScript and adopting TypeScript once a web project grows larger.

## HTML and CSS (Structure and Appearance)

HTML and CSS are essential web languages, though they are not general-purpose programming languages like Python or JavaScript:

- **HTML (HyperText Markup Language)** describes the **structure** of a webpage—headings, paragraphs, links, forms, images, and tables. Think of HTML as the skeleton of a document.
- **CSS (Cascading Style Sheets)** describes the **appearance** of that page—colors, fonts, spacing, and layout on phones versus laptops. Think of CSS as the styling and paint.

If you want a simple personal website, HTML and CSS alone can take you surprisingly far before you add any JavaScript.

## SQL (Structured Query Language)

**What it is:** A specialized language for asking questions of structured tables in a **database** (an organized system for storing and searching large sets of records).  
**Familiar examples:** Filtering customer orders by date, counting totals by category, or joining two tables together.

If your data fits comfortably in a small CSV file, Python is usually simpler. Once you have tens of thousands of related rows that change often, SQL becomes the right tool.

## How to Choose a Language for Your Goal

| What you want to build | Best starting choice | Why |
| --- | --- | --- |
| Clean, summarize, or convert CSV/JSON files | **Python** | Readable syntax and strong built-in file tools. |
| Automate repetitive folder or text tasks | **Python** | Runs easily from your terminal with minimal setup. |
| A simple static webpage or portfolio | **HTML + CSS** | Opens directly in any browser with zero setup. |
| An interactive webpage or browser tool | **HTML + CSS + JavaScript** | Browsers run JavaScript natively. |
| A larger interactive web application | **TypeScript** | Extra safety checks catch bugs early as code grows. |
| Querying structured tables in a database | **SQL** | Purpose-built for filtering and aggregating tables. |

## Practical Example: Matching a Real Task to a Language

Suppose you download a monthly bank or budget CSV and want a script that prints how many rows it has and checks column names without exposing private amounts.

- **Best pick:** **Python**, because the script runs locally on your machine, needs zero external packages, and can process rows one at a time.
- **What you tell your agent:** "Write a small Python script using only the standard library that reads a CSV path from the command line and prints the column names and row count."

Choosing the right language up front keeps your agent from building an overly complicated web app when a 50-line script will do.

## Next Step

Read [Generative AI Models and Products](genai-models-and-products.md) to understand how AI models, chat apps, APIs, and coding agents differ.

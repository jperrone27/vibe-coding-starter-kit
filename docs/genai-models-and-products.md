# Generative AI Models and Products

**Purpose:** Clarify the difference between AI models, chat websites, APIs, and coding agents—and explain why you still need to check AI-written code.

News and social media often mash AI terms together. Separating a few core concepts makes choosing and paying for tools much less confusing.

## Key Terms in Plain English

- **Generative AI:** Software trained on large amounts of text, code, or media so it can generate new responses to your instructions.
- **Prompt:** The text instruction, question, or context you give to an AI system.
- **Model:** The underlying AI engine that actually reads your prompt and produces an output (for example, a Claude model, a GPT model, or a Gemini model).
- **Provider:** The company that trains and hosts the models (such as Anthropic, OpenAI, or Google).
- **Chat product:** A consumer website or app (like Claude.ai, ChatGPT, or Gemini) where you type prompts in a chat box. You copy and paste code manually between the chat window and your files.
- **API (Application Programming Interface):** A developer interface that lets software send prompts directly to a provider's models over the internet, usually billed per unit of text processed rather than a flat monthly chat plan.
- **Coding agent:** An AI workflow that breaks a coding task into steps, inspects files, edits code, and runs checks.
- **Agent harness:** The software surrounding the model (like Claude Code or Google Antigravity) that connects the model to your workspace files, terminal commands, and approval prompts.

## How Models, Chat Products, and Coding Agents Differ

It helps to separate the **engine** (model), the **chat app**, and the **developer tool**:

| Provider | Underlying Models | Chat Product | Developer / Agent Tools |
| --- | --- | --- | --- |
| **Anthropic** | Claude models | Claude (web/desktop/mobile chat) | **Claude Code** (agent harness in VS Code or terminal) and Anthropic API |
| **OpenAI** | GPT models | ChatGPT | **OpenAI API** and coding agent tools (such as Codex) |
| **Google** | Gemini models | Gemini (chat app) | **Google Antigravity** (agentic development platform across desktop, IDE, and CLI) and Gemini API |

Notice that one provider can offer all three layers, and some agent harnesses can even connect to models from different providers. Models evolve quickly, so focus on understanding the roles of these tools rather than memorizing rankings or prices.

## Important Limits Every Beginner Should Know

### Context Limits

A model can only hold a limited amount of text in its working memory at one time. This limit is called the **context window**. As a conversation gets very long, or if you paste huge files, earlier details can get pushed out or summarized. Starting a fresh conversation for each distinct task keeps responses sharper.

### Mistakes and Hallucinations

AI models predict plausible text and code; they do not truly "verify" facts unless a tool checks them. A model can invent a file path, cite an outdated flag, or write code that looks neat but fails on real input.

### Tool Access

A chat app usually cannot see files on your hard drive unless you upload them. A coding agent running inside a harness *can* read your workspace and run commands—which is powerful, but means you must review permissions and check what it changes.

### Why Generated Code Always Needs Checking

Treat AI-generated code like a fast first draft from a helpful assistant:

1. Read the diff (the highlighted lines added or removed).
2. Run the script yourself with real or test inputs.
3. Run automated tests when available so you catch broken edge cases.

## Practical Example: Chat App vs. Coding Agent

Imagine you want to add a `--version` option to `examples/python/inspect_csv.py`:

- **In a chat product:** You open your browser, copy `inspect_csv.py`, paste it into chat, ask for the edit, copy the reply back into VS Code, save the file, and run tests yourself.
- **In a coding agent (such as Claude Code):** Inside VS Code, you ask the agent to update `examples/python/inspect_csv.py` and `tests/test_inspect_csv.py`. The agent reads both files, proposes a small edit for you to review, and asks permission to run the test suite so you can see the passing output immediately.

## Next Step

Read [Developer Tools Explained](developer-tools.md) to see how your editor, terminal, runtime, package manager, and Git work together on a real project.

# CodeFix AI Agent

An agentic CLI coding assistant built on the Gemini API. Give it a plain-English task against a codebase and it works out what to do through a function-calling loop: it lists files, reads them, writes fixes, and runs the code to check its own work.

Built to understand tool-using agents from first principles, before frameworks: the dispatch loop, the tool schemas, and the guardrails are all hand-written.

## How it works

The agent gets four tools, each exposed to Gemini as a structured function-calling schema:

| Tool | What it does |
|---|---|
| `get_files_info` | Lists files and directories inside the working directory |
| `get_file_content` | Reads a file's contents |
| `write_file` | Writes or overwrites a file |
| `run_python` | Executes a Python file and captures output |

`function_dispatcher.py` routes each model tool call to the real implementation, feeds the result back into the conversation, and loops until the model decides the task is done. All file operations are constrained to the sandboxed working directory, so the agent cannot touch anything outside the project it is pointed at.

A deliberately buggy calculator project ships in `calculator/` as the test target: ask the agent to find and fix the bug, and watch it read, patch, and re-run the code on its own.

## Usage

```bash
# requires Python 3.10+ and a Gemini API key
echo 'GEMINI_API_KEY=your-key-here' > .env
uv sync            # or: pip install google-generativeai python-dotenv

python main.py "fix the bug in the calculator" --verbose
```

`--verbose` prints every tool call and its result, so you can watch the agent's reasoning loop step by step.

## Why it exists

Production agent frameworks (Agno, LangChain, the OpenAI Agents SDK) wrap this exact loop in abstractions. Writing it raw once makes those abstractions legible. The same pattern, scaled up, powers my final-year project [DDAI](https://github.com/razi03/DDAI), a multi-agent AI workspace.

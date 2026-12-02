# Calculator AI Agent

A small LangChain agent that answers maths questions in plain language. The model decides **what** to calculate; Python tools do the actual arithmetic, so results are exact rather than guessed.

## Tools

| Tool | Does |
|---|---|
| `calculate` | One operation: add, subtract, multiply, divide, modulus, power, square_root, percentage |
| `evaluate_expression` | A whole expression with brackets and BODMAS, e.g. `(12 + 8) * 3 - 4 / 2`. Parses the arithmetic safely; it never runs code |
| `calculate_average` | Average of 1 to 100 numbers |

## Setup (once, in cmd)

```cmd
cd /d C:\Users\KartikSarraf\python-projects\calculator
uv venv --python 3.12 .venv
uv pip install --python .venv\Scripts\python.exe -r requirements.txt
copy .env.example .env
notepad .env
```

In `.env`, set `GROQ_API_KEY` (free key from console.groq.com) and optionally `MODEL`.

Use Python 3.11–3.13. Python 3.15 on this laptop has a broken pip, so don't create the venv with it.

## Run

```cmd
cd /d C:\Users\KartikSarraf\python-projects\calculator
.venv\Scripts\python.exe main.py
```

Ask things like `15% of 240`, `(12 + 8) * 3`, `average of 4, 8, 15`. Type `exit` to quit.

## Models and limits

Default: Groq `qwen/qwen3.8-27b`. Also good: `openai/gpt-oss-20b`, `openai/gpt-oss-120b`. Set `MODEL=` in `.env`, or `set MODEL=openai/gpt-oss-20b` in cmd for one session.

Groq's free tier allows 200,000 tokens per day **per model**, shared with anything else that uses the same key (such as the Appian reviewer). If you see `tokens per day (TPD)`, switch to another model or wait. The agent paces its requests and retries once if a model sends a malformed tool call.

Other providers (`PROVIDER=openrouter`, `huggingface`, `ollama`) work the same way as in the Appian reviewer; for Ollama, also run `uv pip install --python .venv\Scripts\python.exe langchain-ollama`.

## Files

| File | Purpose |
|---|---|
| `main.py` | Interactive loop and agent (`langchain.agents.create_agent`) |
| `calculator.py` | The three tools |
| `prompts.py` | System prompt |
| `config.py` | Provider presets, model, rate limiting, retries |
| `.env.example` | Template for `.env` (keys stay out of git) |

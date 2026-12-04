# Calculator AI Agent

A LangChain agent that answers maths questions in plain language, such as *"What is 15% of 240?"* or *"(12 + 8) × 3 − 4 ÷ 2"*. The model decides **what** to calculate; Python tools do the actual arithmetic, so results are exact rather than guessed. You can chat with it in the **browser** (FastAPI) or in the **terminal**.

## How it works

```
Your question ──► agent (LangChain create_agent, Groq model)
                     │  decides which tool to use and with which numbers
                     ▼
                  calculate / evaluate_expression / calculate_average   (plain Python)
                     │  exact result
                     ▼
                  answer: "Answer: 36" + short steps
                  shown in the browser chat or the terminal
```

| Part | Technology |
|---|---|
| Agent | LangChain 1.x `create_agent` (LangGraph underneath), keeps the last 20 messages so follow-ups like "now double it" work |
| LLM | Groq (default), OpenRouter, Hugging Face or Ollama, all OpenAI-compatible |
| Browser UI | FastAPI + Jinja2 template (`web.py`, `templates/index.html`) |
| Terminal UI | `rich` (panels, Markdown, spinner) |

## Tools

| Tool | Does |
|---|---|
| `calculate` | One operation: add, subtract, multiply, divide, modulus, power, square_root, percentage |
| `evaluate_expression` | A whole expression with brackets and BODMAS, e.g. `(12 + 8) * 3 - 4 / 2`. Accepts `×`, `÷` and `^`. Parses the arithmetic safely; it **never runs code** |
| `calculate_average` | Average of 1 to 100 numbers |

Safety and accuracy:
- `evaluate_expression` uses Python's syntax tree and allows only numbers, `+ - * / % **` and brackets. It never calls `eval()`, so names, function calls and imports are rejected.
- Expressions can be up to 200 characters, and powers up to 1000.
- Division by zero, square roots of negative numbers and results too large to represent come back as clear errors, not wrong numbers.
- Results don't show floating-point noise: `0.1 + 0.2` gives `0.3`, and `58.0` gives `58`.
- The answers' LaTeX (`\times`, `\frac{a}{b}`, `$...$`) is turned into plain symbols before you see it.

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

### Browser chat (FastAPI)

```cmd
cd /d C:\Users\KartikSarraf\python-projects\calculator
.venv\Scripts\python.exe -m uvicorn web:app --port 8000
```

Then open http://127.0.0.1:8000.
- Each browser tab is its own conversation. Click **New chat** to start over.
- Press Ctrl+C in cmd to stop the server.
- If port 8000 is already in use by another agent, use `--port 8001`.

| Endpoint | Purpose |
|---|---|
| `GET /` | Chat page (`templates/index.html`) |
| `POST /api/chat` | `{session_id, message}` → `{answer}` (or `{error}`) |
| `POST /api/reset` | `{session_id}` → forgets that chat |
| `GET /api/info` | Model in use |
| `GET /docs` | FastAPI's interactive API docs |

### Terminal

```cmd
cd /d C:\Users\KartikSarraf\python-projects\calculator
.venv\Scripts\python.exe main.py
```

Type `exit` to quit.

### Example questions

- `15% of 240`
- `(12 + 8) * 3 - 4 / 2`
- `square root of 144`
- `average of 4, 8, 15, 16, 23, 42`
- `2 ^ 10`, then `now divide that by 4`

## Models and limits

Default: Groq `qwen/qwen3.8-27b`. Also good: `openai/gpt-oss-20b`, `openai/gpt-oss-120b`. Set `MODEL=` in `.env`, or run `set MODEL=openai/gpt-oss-20b` in cmd for one session.

Groq's free tier allows 200,000 tokens per day **per model**, shared with everything else that uses the same key (your other agents too). If you see "Today's free token limit for this model is used up", switch model or wait. The agent paces its requests and retries once if a model sends a malformed tool call.

## Settings (`.env`)

| Setting | Default | Purpose |
|---|---|---|
| `PROVIDER` | groq | `groq`, `openrouter`, `huggingface` or `ollama` |
| `MODEL` | provider default | Model id |
| `GROQ_API_KEY` / `OPENROUTER_API_KEY` / `HF_TOKEN` | | Key for your provider |
| `REQUESTS_PER_MINUTE` | 12 on Groq | Request pacing |
| `MAX_OUTPUT_TOKENS` | 900 (Qwen on Groq), 3000 (gpt-oss) | Answer length cap |
| `REASONING_EFFORT` | medium (gpt-oss) | `low` is faster |
| `BASE_URL` | | Point at any other OpenAI-compatible server |

For Ollama, also run `uv pip install --python .venv\Scripts\python.exe langchain-ollama`.

## Troubleshooting

| Message | What to do |
|---|---|
| `Today's free token limit for this model is used up` | Switch model (`MODEL=openai/gpt-oss-20b`) or wait until the limit resets |
| `Too many requests this minute` | Wait a few seconds and ask again |
| `The API key was rejected` | Check `GROQ_API_KEY` in `.env` |
| `GROQ_API_KEY is not set` | Create `.env` from `.env.example` and add your key |
| Browser page doesn't load | Check that the uvicorn command is still running and that you opened the same port |
| `[Errno 10048] ... address already in use` | Another app uses port 8000: stop it, or run with `--port 8001` |

## Files

| File | Purpose |
|---|---|
| `main.py` | Agent setup, terminal chat loop, conversation history, LaTeX clean-up, friendly errors |
| `web.py` | FastAPI browser chat: chat, reset and info endpoints; one history per browser tab |
| `templates/index.html` | Chat page (chat bubbles, Markdown answers, light/dark theme) |
| `calculator.py` | The three tools and the safe expression evaluator |
| `prompts.py` | System prompt (which tools to use, answer format) |
| `config.py` | Provider presets, model, rate limiting, retries |
| `requirements.txt` | Dependencies |
| `.env.example` | Template for `.env` (keys stay out of git) |

`.env` is listed in `.gitignore`. Never commit it.

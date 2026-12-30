# Set up Nova OS (public demo)

Instructions for any AI assistant (Claude, Codex, Cursor, Gemini or another) setting this up on a new computer.

**What it is:** a small personal AI team with one lead agent and a queue of decisions for you to approve. It runs on made-up data and changes nothing real.

## Prerequisites

git and Python 3.10 or newer (`python3 --version`). No packages to install. macOS's built-in Python can be older than 3.10. If so, install a newer one, or use `uv run --no-project --python 3.12 python` in place of `python3`.

## Clone and run

```bash
git clone https://github.com/chamu262/nova-os-demo.git && cd nova-os-demo
```

```bash
python3 -m nova
```

Open http://127.0.0.1:7878. 

## Check it works

```bash
python3 -m unittest
```

## Secrets

None needed: without a key it runs in mock mode. For real answers, **the person** sets `ANTHROPIC_API_KEY` in their own shell. Don't ask for the key in chat. `.env.example` lists the other settings, including `PORT`.

## Working on it

`nova/router.py` picks the agent, `nova/llm.py` answers, `nova/team.py` holds the decisions. Each folder has its own README.

- This repo is public: made-up data only, and no real names, hosts or keys.
- Keep it standard library only, so it still starts with one command.

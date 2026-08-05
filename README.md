# 10minagent

**A minimal, tool-using LLM agent built with LangGraph and LangChain — generates and persists sample data through natural-language conversation.**

![Python](https://img.shields.io/badge/python-3.12%2B-blue)
![LangGraph](https://img.shields.io/badge/LangGraph-1.0-1C3C3C)
![LangChain](https://img.shields.io/badge/LangChain-1.2-1C3C3C)
![License](https://img.shields.io/badge/license-unspecified-lightgrey)

## Overview

`10minagent` is a compact, single-file implementation of a ReAct-style agent ("DataGen") that runs in the terminal. You describe the sample data you want in plain English, and the agent plans which tools to call, generates realistic user records, and writes them to disk as JSON — all through a conversational REPL that keeps message history across turns.

It's built on [LangGraph](https://github.com/langchain-ai/langgraph)'s `create_react_agent` prebuilt, wired to an OpenAI chat model (`gpt-4o-mini`) via `langchain-openai`, with a small set of custom tools exposed to the model through LangChain's `@tool` decorator.

## Features

- **Conversational CLI agent** — a `while True` REPL loop (`main.py`) that accepts natural-language requests and streams the agent's replies back to the terminal.
- **ReAct-style tool orchestration** — built on `langgraph.prebuilt.create_react_agent`, letting the LLM decide when and how to call tools and chain multiple tool calls per turn (e.g. generate data, then immediately write it to a file).
- **Custom LangChain tools**:
  - `generate_sample_users` — synthesizes fake user records (name, email, username, age, registration timestamp) from lists of first names, last names, and email domains, with input validation on age ranges and empty lists.
  - `write_json` — pretty-prints a dictionary to a JSON file on disk.
  - `read_json` — loads and returns the contents of a JSON file, with explicit handling for missing files and malformed JSON.
- **Multi-turn conversation state** — message history (`HumanMessage` / `AIMessage`) is accumulated and passed back into the agent on every turn, so follow-up requests have context.
- **Guardrailed system prompt** — the agent is instructed to fill in reasonable defaults rather than asking clarifying questions, and to explicitly ask for details again if a request references undefined prior context ("those users").
- **Environment-based configuration** — API keys are loaded via `python-dotenv` from a local `.env` file, keeping secrets out of source control.

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.12+ |
| Agent framework | [LangGraph](https://github.com/langchain-ai/langgraph) (`create_react_agent`) |
| LLM orchestration | [LangChain](https://github.com/langchain-ai/langchain) (`langchain-core`, `langchain-openai`) |
| Model | OpenAI `gpt-4o-mini` |
| Config | `python-dotenv` |
| Dependency management | [`uv`](https://github.com/astral-sh/uv) (`pyproject.toml` + `uv.lock`) |

## Installation

```bash
git clone https://github.com/advayiscoding/10minagent.git
cd 10minagent

# Install dependencies with uv
uv sync

# Or with pip
pip install -e .
```

Create a `.env` file in the project root with your OpenAI API key:

```
OPENAI_API_KEY=sk-...
```

## Usage

Run the agent from the command line:

```bash
uv run main.py
# or
python main.py
```

Then interact with it conversationally:

```
You: Generate users named John, Jane, Mike with last names Smith, Jones and save to users.json
Agent: I've generated 3 sample users and saved them to 'users.json'.

You: Create 5 users aged 25-35 with company.com emails
Agent: ...

You: quit
Goodbye!
```

Type `quit`, `exit`, `q`, or an empty line to end the session.

## Skills Demonstrated

- **Agent design** — implementing a ReAct-loop agent with LangGraph's prebuilt agent constructor rather than a bespoke prompt-parsing loop.
- **Tool use / function calling** — defining typed, documented LangChain tools (`@tool`) with input validation and structured error handling, so the LLM can reliably invoke them.
- **LLM orchestration** — wiring an OpenAI chat model into an agent graph, managing a system prompt that constrains agent behavior (default-filling, context-checking).
- **Conversational state management** — persisting and replaying multi-turn message history across a REPL session.
- **Practical tooling** — file I/O (JSON read/write) exposed safely to an LLM-driven agent, with defensive error handling around filesystem and parsing failures.

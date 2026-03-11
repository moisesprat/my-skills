---
name: prospect-ai
description: Use this skill when working on the ProspectAI project — a multi-agent investment analysis system built with CrewAI. Triggers include: running or debugging ProspectAI, modifying agents or their configurations, updating the sector analysis logic, switching between OpenAI and Ollama backends, interpreting analysis output, or adding new agents/tools to the crew. Also use when the user asks about investment analysis workflows tied to this codebase.
---

# ProspectAI — Multi-Agent Investment Analysis System

## Project Overview

ProspectAI is a Python CrewAI-based multi-agent system for investment analysis. It supports two LLM backends (OpenAI and Ollama) and analyzes sectors: Technology, Healthcare, Finance, Energy, Consumer.

## Project Location

```
~/Development/ProspectAI/
├── main.py                  # Entry point — CLI with --ollama, --model, --sector flags
├── prospect_ai_crew.py      # Crew definition and agent orchestration
├── agents/                  # Individual agent definitions
├── config/                  # Agent and LLM configuration files
├── utils/                   # Shared utilities
├── data/                    # Output and intermediate data
└── tests/                   # Test suite
```

## Running the System

```bash
cd ~/Development/ProspectAI

# Default: OpenAI, Technology sector
python main.py

# Ollama backend
python main.py --ollama --model llama3.2:3b

# Specific sector
python main.py --sector Healthcare

# Remote Ollama
python main.py --ollama --url http://192.168.1.100:11434 --sector Finance
```

## Key Configuration Files

- `AGENT_CONFIGURATION.md` — agent roles, goals, and backstories
- `AGENT_LLM_CONFIGURATION.md` — LLM backend settings per agent
- `env.example` — required environment variables (copy to `.env`)

## Development Guidelines

- Each agent lives in `agents/` as its own module
- When adding a new agent, register it in `prospect_ai_crew.py`
- Tests go in `tests/` — run with `pytest`
- Keep agent goals single-responsibility; avoid overlapping mandates between agents

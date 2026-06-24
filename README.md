# Crew-Stock-Picker

Hierarchical multi-agent stock research crew powered by [CrewAI](https://crewai.com). Given a sector, agents find trending companies in the news, research each one, and pick the best investment candidate — with structured JSON outputs, persistent memory, and optional Pushover alerts.

## Features

- **Hierarchical crew** — a manager agent delegates tasks across three specialists
- **Web search via Serper** — real-time news and market data through [SerperDevTool](https://docs.crewai.com/en/tools/search-research/serperdevtool)
- **Structured outputs** — Pydantic models enforce typed JSON for trending companies and research reports
- **Multi-layer memory** — long-term SQLite storage, short-term RAG, and entity memory across runs
- **Push notifications** — optional alerts via [Pushover](https://pushover.net) when a pick is made
- **YAML-driven configuration** — agents and tasks in `stock_picker/src/stock_picker/config/`
- **OpenAI models** — `gpt-4o-mini` for workers, `gpt-4o` for the manager

## How It Works

```mermaid
flowchart TD
    A[Sector input] --> M[Manager]
    M --> B[Find trending companies]
    B --> C[Research companies]
    C --> D[Pick best company]
    B --> E[output/trending_companies.json]
    C --> F[output/research_report.json]
    D --> G[output/decision.md]
    D --> H[Pushover notification]
```

| Agent                   | Role                              | Tasks                      |
|-------------------------|-----------------------------------|----------------------------|
| Manager                 | Delegates and coordinates the crew  | Hierarchical oversight     |
| Trending Company Finder | Discovers 2–3 trending companies  | `find_trending_companies`  |
| Financial Researcher    | Deep-dives each trending company  | `research_trending_companies` |
| Stock Picker            | Selects the best pick and notifies | `pick_best_company`     |

The crew uses **hierarchical process**: the manager delegates tasks sequentially. Each step builds on the previous via task context, and memory persists learnings across sessions.

## Tech Stack

- [CrewAI](https://docs.crewai.com) `0.108.0` (with tools)
- [crewAI Tools](https://docs.crewai.com/en/tools/overview) — SerperDevTool, custom Pushover tool
- [OpenAI](https://platform.openai.com) — `gpt-4o-mini`, `gpt-4o`, `text-embedding-3-small` (memory embeddings)
- [uv](https://docs.astral.sh/uv/) for dependency management
- Python `>=3.10, <3.13`

## Project Structure

```
Crew-Stock-Picker/
├── stock_picker/                      # CrewAI project root
│   ├── src/stock_picker/
│   │   ├── main.py                    # Entry point & sector input
│   │   ├── crew.py                    # Agents, tasks, memory, and crew assembly
│   │   ├── config/
│   │   │   ├── agents.yaml            # Manager & specialist agent definitions
│   │   │   └── tasks.yaml             # Find, research, and pick tasks
│   │   └── tools/
│   │       └── push_tool.py           # Pushover push notification tool
│   ├── knowledge/
│   │   └── user_preference.txt        # Optional user context for agents
│   ├── memory/                        # Long-term & RAG memory storage (created at runtime)
│   ├── output/                        # Generated JSON reports and decision
│   ├── .env                           # API keys (not committed)
│   └── pyproject.toml
├── LICENSE
└── README.md
```

## Prerequisites

1. **Python 3.10–3.12** — verify with `python --version`
2. **uv** — install with `pip install uv` or see [uv installation docs](https://docs.astral.sh/uv/getting-started/installation/)
3. **CrewAI CLI** — install with:
   ```bash
   uv tool install crewai
   ```
   If `crewai` is not found, run `uv tool update-shell` and restart your terminal.
4. **OpenAI API key** — create one at [platform.openai.com](https://platform.openai.com) (used for LLM calls and memory embeddings)
5. **Serper API key** — create one at [serper.dev](https://serper.dev) (required for web search)
6. **Pushover credentials** *(optional)* — sign up at [pushover.net](https://pushover.net) for mobile push alerts

## Installation

Clone the repository and install dependencies from the `stock_picker` directory:

```bash
git clone https://github.com/ssarthak0/Crew-Stock-Picker.git
cd Crew-Stock-Picker/stock_picker
```

Install project dependencies:

```bash
crewai install
```

## Environment Setup

Create a `.env` file inside `stock_picker/`:

```env
OPENAI_API_KEY=sk-your_openai_api_key_here
SERPER_API_KEY=your_serper_api_key_here
PUSHOVER_USER=your_pushover_user_key_here
PUSHOVER_TOKEN=your_pushover_app_token_here
```

| Variable          | Required | Description                                              |
|-------------------|----------|----------------------------------------------------------|
| `OPENAI_API_KEY`  | Yes      | OpenAI API key for LLM inference and memory embeddings   |
| `SERPER_API_KEY`  | Yes      | Serper API key for web search                            |
| `PUSHOVER_USER`   | No       | Pushover user key for push notifications                 |
| `PUSHOVER_TOKEN`  | No       | Pushover application token for push notifications        |

> **Note:** Do not commit `.env`. It is listed in `.gitignore`.

## Running the Project

From the `stock_picker/` directory:

```bash
crewai run
```

This researches the default sector defined in `src/stock_picker/main.py`:

> **Technology**

The final investment decision is printed to the terminal. Outputs are saved to:

- `stock_picker/output/trending_companies.json` — trending companies found via web search
- `stock_picker/output/research_report.json` — detailed analysis per company
- `stock_picker/output/decision.md` — chosen company, rationale, and runners-up

A push notification is also sent if Pushover credentials are configured.

### Change the Sector

Edit the `inputs` dict in `stock_picker/src/stock_picker/main.py`:

```python
inputs = {
    'sector': 'Healthcare',
    "current_date": str(datetime.now())
}
```

Then run `crewai run` again.

## Customization

| File | What to change |
|------|----------------|
| `src/stock_picker/config/agents.yaml` | Agent roles, goals, backstories, and LLM models |
| `src/stock_picker/config/tasks.yaml` | Task descriptions, expected outputs, output paths |
| `src/stock_picker/crew.py` | Pydantic output models, memory config, tools, process type |
| `src/stock_picker/main.py` | Runtime inputs (e.g. sector, date) |
| `src/stock_picker/tools/push_tool.py` | Push notification delivery logic |
| `knowledge/user_preference.txt` | Optional context injected into agent knowledge |

### Switch LLM Provider

Update the `llm` field in `agents.yaml` and the corresponding API key in `.env`. If switching to Groq or another LiteLLM-routed provider, install LiteLLM and add the `cache_breakpoint` workaround used in [MootCrew](https://github.com/ssarthak0/MootCrew):

```bash
uv pip install "litellm>=1.84.0"
```

```python
import crewai.llms.cache as _crewai_cache
_crewai_cache.mark_cache_breakpoint = lambda msg: msg
```

See [CrewAI LLM connections](https://docs.crewai.com/en/learn/llm-connections) for supported providers.

## Troubleshooting

| Issue | Fix |
|-------|-----|
| `crewai` command not found | Run `uv tool install crewai`, then `uv tool update-shell` |
| `Invalid API Key` (OpenAI) | Confirm `OPENAI_API_KEY` in `.env` is valid |
| Serper / search errors | Confirm `SERPER_API_KEY` is set in `.env` |
| Memory / embedding errors | OpenAI key must have access to `text-embedding-3-small` |
| Push notification not received | Set `PUSHOVER_USER` and `PUSHOVER_TOKEN` in `.env` |
| `cache_breakpoint is unsupported` (Groq) | Add the LiteLLM workaround above if you switch providers |
| Emoji / `charmap` warnings on Windows | Harmless console encoding noise; execution is unaffected |

## Disclaimer

Reports and stock picks generated by this crew are for **informational and educational purposes only** and should not be used as a basis for trading or investment decisions. Always consult a qualified financial advisor before making investment choices.

## License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for the full text.

```
MIT License

Copyright (c) 2026 ssarthak0

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

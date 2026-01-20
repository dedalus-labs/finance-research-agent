# Finance Research Agent

A terminal-based finance agent built with the [Dedalus SDK](https://dedaluslabs.ai). Connects to Yahoo Finance and Exa Search MCP servers for real-time market data and company research.

## Features

- **Live stock quotes** - prices, volume, day range, key metrics
- **Historical data** - OHLCV candles for any time range
- **Company info** - business summary, sector, industry, employees
- **Financial metrics** - margins, P/E, revenue growth
- **Web research** - news, analysis, SEC filings via Exa Search
- **Multi-turn conversations** - remembers context across questions

## Quick Start

```bash
# 1. Clone and enter the directory
git clone https://github.com/dedalus-labs/finance-research-agent.git
cd finance-research-agent

# 2. Set up environment
cp .env.example .env
# Edit .env and add your DEDALUS_API_KEY (get one at https://dedaluslabs.ai)

# 3. Run the agent
uv run python src/main.py
```

## Example Session

```
Finance Research Agent
==================================================
MCP Servers: Yahoo Finance, Exa Search
Type 'quit' to exit, 'clear' to reset conversation

You: What's happening with NVIDIA today?

Agent: NVIDIA (NVDA) is trading at $142.50, up 3.5% today.

Key metrics:
- Day range: $138.20 - $143.80
- Volume: 45.2M (above average)
- Market cap: $3.5T

Recent news:
- "NVIDIA rallies on CES AI chip announcements" - Reuters
- "Jensen Huang keynote drives semiconductor sector" - Bloomberg

Tools used: get_quote, exa_search

You: Compare that to AMD this month

Agent: January 2025 Performance:

| Stock | Start   | Now     | Change |
|-------|---------|---------|--------|
| NVDA  | $135.20 | $142.50 | +5.4%  |
| AMD   | $121.80 | $119.40 | -2.0%  |

NVIDIA outperforming on AI datacenter momentum. AMD facing headwinds from PC market softness.

Tools used: get_historical_data

You: quit
Goodbye!
```

## MCP Servers Used

| Server | Slug | Description |
|--------|------|-------------|
| Yahoo Finance | `tsion/yahoo-finance-mcp` | Stock quotes, historical prices, company info, financials |
| Exa Search | `tsion/exa` | Web search, find similar pages, get page contents |

## Commands

- `quit` / `exit` / `q` - Exit the agent
- `clear` - Reset conversation history

## Requirements

- Python 3.10+
- [uv](https://docs.astral.sh/uv/) (recommended) or pip
- Dedalus API key

## License

MIT

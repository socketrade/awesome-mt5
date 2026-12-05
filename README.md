# awesome-mt5

A short, opinionated list of things that actually work with MetaTrader 5 — packages, bridges, data, and the browsers that run a terminal without Windows.

No paid placements. If something is listed here it is because it is used, not because someone asked.

## Running MT5 without a Windows box

- [Socketrade](https://www.socketrade.com) — hosted MT5 API. REST and WebSocket, reads and trades, no terminal per account. Demo seat free.
- [MetaApi](https://metaapi.cloud) — hosted MT5 and MT4 API. Terminal per account behind their service.
- [mt5linux](https://github.com/lucas-campagna/mt5linux) — run the MT5 Python package on Linux by talking to a Windows terminal.
- [mt5-docker-api](https://github.com/jefrnc/mt5-docker-api) — MT5 in Docker with REST and WebSocket.
- [mt5-httpapi](https://github.com/psyb0t/mt5-httpapi) — MT5 over REST and MCP from a Windows VM.

## Python

- [MetaTrader5](https://pypi.org/project/MetaTrader5/) — the official package. Windows only.
- [socketrade](https://pypi.org/project/socketrade/) — minimal client for a hosted MT5 API.
- [pandas](https://pandas.pydata.org/) and [numpy](https://numpy.org/) — for anything that starts with "store the bars".
- [backtesting.py](https://github.com/kernc/backtesting.py) — small, readable event-driven backtester.

## MQL5

- [MQL5 documentation](https://www.mql5.com/en/docs) — the only complete reference.
- [EA template](https://github.com/EarnForex/MT5-Expert-Advisor-Template) — a sane starting skeleton.
- [MetaTrader5-gRPC-server](https://github.com/Starmel/Metatrader5-gRPC-server) — gRPC in front of the terminal.

## Agents and MCP

- [socketrade-mcp](https://github.com/respondsetausi-del/socketrade-mcp) — MCP server for the Socketrade API.
- [mcp-metatrader5-server](https://github.com/Qoyyuum/mcp-metatrader5-server) — MCP server that talks to a local terminal.
- [Auto-GPT MetaTrader plugin](https://github.com/isaiahbjork/Auto-GPT-MetaTrader-Plugin) — the agent-plugin angle, dated but instructive.

## Data

- [Dukascopy tick data](https://www.dukascopy.com/swiss/english/marketwatch/historical/) — free historical ticks, per instrument.
- [HistData](https://www.histdata.com/) — free M1 sets, one month per download.
- [MT5 broker servers list](https://github.com/icepick0826/mt5-brokers) — community list of servers.

## Reading and forums

- [MQL5 forum](https://www.mql5.com/en/forum) — where the language's real answers live.
- [Forex Factory](https://www.forexfactory.com/forex-forum/) — volume, noise, occasional expertise.
- [r/algotrading](https://www.reddit.com/r/algotrading/) — general, strict about low-effort posts.

## Contributing

One line per entry: name, link, and why it earns its place. Open a pull request. Dead links get removed without discussion.

## Licence

CC0.

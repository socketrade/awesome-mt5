# awesome-mt5

A short, opinionated list of things that actually work with MetaTrader 5 — how to run it without Windows, which brokers expose a real web terminal, which packages survive, and where the answers live.

Every entry earns its place by being used. No paid placements, no affiliate links, and no entry that exists only to advertise its owner. Competitors are listed; a list that mentions one product is an advert.

## Start here

- **I have an EA or a script and I am tired of a VPS per account.** Section 1, then check your broker against section 2.
- **I want the data, not the trading.** Section 6 has free sources that need no account.
- **I am building an app or an agent on top of MT5.** Section 1 and section 5.

## 1. Running MT5 without Windows

- [Socketrade](https://www.socketrade.com) — hosted MT5 API. REST and WebSocket: positions, history, prices, market orders. No terminal per account. Free demo seat. ([MCP server](https://github.com/socketrade/socketrade-mcp), [Python client](https://github.com/socketrade/socketrade-python))
- [MetaApi](https://metaapi.cloud) — hosted MT5 and MT4 API, terminal per account behind their service.
- [TradeCopierAPI](https://tradecopierapi.com) — hosted MT5 and MT4 API for copying trades between accounts, one event per copy with its reason. Test mode on sample accounts is open, live accounts open in small groups. ([Python and Node clients](https://github.com/iamkazi2050/tradecopierapi-sdk))
- [mt5linux](https://github.com/lucas-campagna/mt5linux) — run the official Python package on Linux by talking to a Windows terminal.
- [mt5-docker-api](https://github.com/jefrnc/mt5-docker-api) — MT5 in Docker with REST and WebSocket.
- [mt5-httpapi](https://github.com/psyb0t/mt5-httpapi) — MT5 over REST and MCP from a Windows VM.
- [Metatrader5-gRPC-server](https://github.com/Starmel/Metatrader5-gRPC-server) — gRPC in front of a terminal.

## 2. Brokers with a real MT5 web terminal

A web terminal means the broker already runs the platform, so you can reach a session without installing anything. Each host below answered as a terminal on 7 December 2026 and named the server beside it — the method is in section 8, so you can repeat it.

Read it as "the host is real and names this server", not "the broker is proven". Only a demo login proves a broker.

- **Admirals** — AdmiralsGroup-Live, AdmiralsGroup-Demo → `mt5.admiralmarkets.com`
- **Deriv** — DerivSVG-Server, Deriv-Demo → `mt5.deriv.com`
- **Errante** — ErranteSC-Live → `webtrader.errante.com`
- **FundedNext** — FundedNext-Server → `webterminal.fundednext.com`
- **Fxview** — FxviewCOM-Server → `webtrader.fxview.com`
- **Grand Capital** — GrandCapital-Demo → `mt5demo.grandcapital.net`
- **HYCM** — HYCM-Live → `webtrader.hycm.com`
- **IC Markets** — ICMarketsSC-MT5, -2, -3, -4, ICMarketsSC-Demo → `mt5web.icmarkets.com` and siblings
- **IG** — IG-LIVE → `mt5.ig.com`
- **Infinox** — InfinoxLimited-MT5Demo → `mt5demo.infinox.com`
- **Inveslo** — InvesloTrading-MT5 → `wt.inveslo.com`
- **Key to Markets** — KeyToMarkets-Server → `mt5.keytomarkets.com`
- **Land Prime** — LandPrime-Live → `mt5.landprime.com`
- **MarketsVox** — MarketsVox-Live → `webtrader.marketsvox.com`
- **MyFX Markets** — MyFXMarkets-Live → `mt5.myfxmarkets.com`
- **RCG Markets** — RCGMarkets-Real → `webtrader.rcgmarkets.com`
- **Razor Markets** — RazorMarkets-Live → `webtrader.razormarkets.co.za`
- **TopFX** — TopFX-Live → `webtrader.topfx.com`
- **Trade245** — Trade245Global-Live → `webtrader.trade245.com`
- **Traders Trust** — TradersTrust-Server → `mt5.traders-trust.com`
- **TrioMarkets** — TriomarketsCapital-Live → `webtrader.triomarkets.com`

Others are known to run a web terminal but their host is not published here, because it has not been verified the same way. Missing a broker you use? Open an issue with the host and the server name it announces, and it goes on the list.

## 3. Python

- [MetaTrader5](https://pypi.org/project/MetaTrader5/) — the official package. Windows only, needs a terminal running.
- [socketrade](https://pypi.org/project/socketrade/) — minimal client for a hosted MT5 API.
- [pandas](https://pandas.pydata.org/) and [numpy](https://numpy.org/) — for anything that starts with "store the bars".
- [backtesting.py](https://github.com/kernc/backtesting.py) — small, readable, event-driven backtester.

## 4. MQL5

- [MQL5 reference](https://www.mql5.com/en/docs) — the only complete documentation, and it is good.
- [Expert Advisor template](https://github.com/EarnForex/MT5-Expert-Advisor-Template) — a sane starting skeleton.
- [MQL5 Market](https://www.mql5.com/en/market) — where EAs are sold, and a useful read on what people actually buy.

## 5. Agents and MCP

- [socketrade-mcp](https://github.com/socketrade/socketrade-mcp) — MCP server: read accounts, place and close orders from Claude or Cursor.
- [mcp-metatrader5-server](https://github.com/Qoyyuum/mcp-metatrader5-server) — MCP server that talks to a local terminal.
- [Auto-GPT MetaTrader plugin](https://github.com/isaiahbjork/Auto-GPT-MetaTrader-Plugin) — dated, but the guardrail questions it raises have not been answered by anyone.

## 6. Data

- [Dukascopy historical data](https://www.dukascopy.com/swiss/english/marketwatch/historical/) — free tick data per instrument, no account.
- [HistData](https://www.histdata.com/) — free M1 sets, one month per download.

## 7. Reading

- [The drop test](https://www.socketrade.com/drop-test) — a live session killed on purpose and measured: back in 14.7 seconds, order and close after recovery. Dated, method included.
- [Api2Trade compared honestly](https://www.socketrade.com/alternatives/api2trade) — including where it is the better choice.
- [Awesome Quant](https://github.com/wilsonfreitas/awesome-quant) — the wider list, if you are going beyond MT5.

## 8. Check a broker yourself

A MetaTrader web terminal answers with its own configuration when asked. No account, no login:

```bash
curl -s "https://webtrader.example.com/terminal" | grep -o '__terminal_params[^;]*'
```

A `servers` array means the host is a real terminal and the names in it are the servers you can connect to. Nothing, or a 404, means it is a landing page. That is how section 2 was built.

## 9. Communities

- [MQL5 forum](https://www.mql5.com/en/forum) — where the language's real answers live.
- [Forex Factory](https://www.forexfactory.com/forex-forum/) — volume, noise, occasional expertise.
- [r/algotrading](https://www.reddit.com/r/algotrading/) — general, strict about low-effort posts.

## Contributing

One line per entry: name, link, and why it earns its place. Dead links are removed without discussion. Open a pull request or an issue.

## Licence

CC0. Copy it, mirror it, do what you like.

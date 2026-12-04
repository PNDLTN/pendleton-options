# Pendleton Options

An options-analytics product for equity-index and single-name options. It is being built to grow beyond a single user. This repository is a public description of the product. It is not the app, not a login, and not market data.

The product is labeled **Context, not a forecast**. It does not place trades.

## Direction

The current build is a working private product. The stack is already split the way a larger product needs: a Python market engine, a web front end, and auth plus a database. Broader access would also need the right market-data license. Today the data is used under a single-user license, and nothing here redistributes it.

## What it covers

- **Dashboard.** Intraday and daily candles, VWAP, implied-move cards, an iron condor card, and related session context. Implied move is the at-the-money call mid plus put mid, as a dollar amount and as a percent of spot, for 0DTE and the nearest Friday expiration.
- **Dealer gamma (GEX).** Heat map and strike bars, including an open-interest-only view and flow-adjusted views. Zero-gamma and call/put wall levels. Live and historical replay.
- **HIRO-style flow.** A running delta-notional flow measure from the open, shown next to GEX. Labeled context, not a signal.
- **Flow classifier.** Option trades classified by where they printed versus the quote, grouped into short episodes, with a package rule for multi-leg prints.
- **Also in the product, at various stages of being built:** a daily market readout, breadth (% of stocks above moving averages), earnings-move context versus implied move, and day replay of saved sessions.

Focus underlyings are SPY, QQQ, and IWM, plus a set of single names.

## How it is built

- A Python market engine.
- [Databento](https://databento.com) as the licensed market-data source. This repository does not contain Databento data, extracts, or derived series.
- A [Lovable](https://lovable.dev) front end.
- [Supabase](https://supabase.com) for auth and the database.

## What this repository is not

- Not the website, and not a way to sign in.
- Not a data feed, API, or redistribution of market data.
- Not trading advice, and not an automated trading system.

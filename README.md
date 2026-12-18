# Paper trading practice

A free practice trading app: real crypto charts and prices, fake money.

**Practice only. No real money. Nothing here is financial advice.**

Open it at **https://dzazlan.github.io/trade/** (once GitHub Pages is on).

## What it does

- **Trade:** live candlestick charts for Bitcoin, Ethereum, Solana, BNB, XRP and Dogecoin (15m, 1h, 4h, 1 day) with 20 and 50 candle averages. Buy or sell "Now", or set limit and stop orders. Before every order it tells you in plain words what happens to your money, fees included (0.1%).
- **My money:** where every dollar sits (cash vs coins), each coin's gain or loss in plain words, waiting orders, and full trade history. Start over with $1,000, $10,000 or $100,000, and back up or restore your account as text.
- **Signals:** what trend, moving averages, momentum and RSI say about each coin now, plus how often the same reading was followed by a rise in the past compared with chance. A scoreboard runs three simple strategies on every coin. These are learning tools, not predictions.
- **Test a strategy:** backtest a moving-average crossover (simple or EMA) or RSI dip-buying with an optional stop-loss on up to 1,000 past candles, and compare it with just holding.
- **Learn:** short plain-word explanations of order types, candles, indicators, backtesting and risk.

## How it works

One `index.html`, no build step. Prices come straight from your browser to Binance's free public API (`data-api.binance.vision`, falling back to `api.binance.com`), no key needed. Charts use TradingView's open-source Lightweight Charts. Your practice account is saved in your browser on that device; use Back up / restore to move it.

If Binance can't be reached (for example inside a viewer that blocks outside requests), the app switches to clearly labelled simulated prices.

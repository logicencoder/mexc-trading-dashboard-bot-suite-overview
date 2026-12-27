# MEXC Trading Dashboard and Bot Suite

![MEXC Trading Dashboard and Bot Suite: five bot modes, chart, order book, balances and live trades (lab copy, invented data)](assets/mexc-trading-dashboard-bot-suite-trading-desk.png)

> **About the screenshots:** they come from a lab copy with invented account data, because the real data is private. This is the first generation of the desk, and development continues in the [MEXC Trading App](https://github.com/logicencoder/mexc_trading_app-overview).

MEXC Trading Dashboard and Bot Suite is a self-hosted trading desk for MEXC spot markets: a chart, order book, live trades, balances and orders in the browser, and a bot with five modes. You can trade by hand and let the bot work on the same screen, and see what happened to every order.

## Tech stack

| Layer | Technologies |
|---|---|
| Application | Python, FastAPI |
| Trading interface | HTML, CSS and JavaScript, TradingView chart |
| Exchange integration | MEXC spot API |

## The trading desk

Panels can be moved, resized and collapsed. Save Layout stores the arrangement, Reset Layout restores the default and Snapshot UI captures the current screen. The header keeps the selected symbol and the connection state in view, and notification settings choose which events are announced. Orders, deals, deposits, balances, trades and the order book are updated live.

## Market and manual orders

The market view combines the chart, the order book with depth and the live trades tape, and a symbol search switches all of them to another market. The Trading Panel places buy and sell orders beside the balances, with size shortcuts of 25, 50, 75 and 100 percent of the available funds, fixed dollar amounts and a custom amount, in coins or in USDT. Open orders can be cancelled or modified, and order history, a live stream of deals and the Funds History tab with deposits show what happened after an action.

## Automation modes

The Bot Panel offers five modes. Mode 1, Instant Execution, takes orders inside a price range with immediate-or-cancel limit orders and a TAKE, PING, 50/50 or RANDOM execution style. Mode 2, Grid Limit Orders, places layered limit orders in a range and replenishes them when filled. Mode 3, Step Re-entry Ladder, places an order and moves the price by a percentage after each full fill until a stop rule or the budget is reached. Mode 4, Front of Book, keeps one resting order at the best bid or ask and re-quotes when it is displaced. Mode 5, Scheduled Exact, places one exact limit order at a set time (HH:MM:SS) with an optional one-tick jump.

![Bot controls with execution style, safety limits and status beside the open orders and the trades tape (lab copy, invented data)](assets/mexc-trading-dashboard-bot-suite-orders-and-bot-controls.png)

## Presets, trial run and logs

Bot settings can be saved as presets in the browser and applied again, so a repeated strategy does not need to be entered from memory. A trial run does everything the same way and writes down what it would have ordered, but sends nothing. Each running bot shows its status and its own log stream, a Multi Bots workspace covers several bot contexts, and a performance view reports bot activity. The history of orders, deals, funds and bot logs is kept, so you can go back to it later.

Exchange use is subject to the MEXC terms.

---

Private code: [mexc-trading-dashboard-bot-suite](https://github.com/logicencoder/mexc-trading-dashboard-bot-suite)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)

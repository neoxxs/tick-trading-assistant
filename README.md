# Tick — AI-Assisted Futures Trading Assistant

Tick is a desktop trading assistant for Micro Nasdaq (MNQ) futures. It finds and grades trade setups, sends them to the trader for approval, and manages risk automatically once a trade is on.

> **Source code is private.** Tick is being developed as a subscription product. This repository describes what it does and how it is built.

## What it does

- **Setup scanning and grading.** Watches the market in real time and grades each setup from *don't take* to *A+*, using order-flow and volatility features.
- **Human-approved execution.** Every setup goes to the trader's desktop and phone with **Approve / Deny** buttons. Nothing is placed without a human decision.
- **Automatic risk management.**
  - Position sizing based on how much drawdown room is left in the account
  - Stop set before entry, then moved to breakeven automatically at 1R, including on trades entered by hand
  - Bracket (OCO) orders kept aligned after fills
  - Daily loss limit, cooldown after a loss, and set trading windows (New York, plus optional Asia and London sessions)
  - A target-path check that blocks or flags trades with an opposing level inside 1R
- **Trade tracking.** Reads the live position from the brokerage, tracks it to the exit, and logs wins, losses and breakevens.
- **Scorecard backtester.** Replays every setup Tick proposed on 1-minute bars to show how each grade actually performed.
- **Dashboard.** A local web dashboard with P&L, win rate and rule-violation flags, viewable from a phone on the same network.
- **TradingView integration.** A custom Pine Script indicator sends levels (prior-day high/low, overnight range, VWAP) to Tick by webhook.

## How it's built

| Component | Role |
|---|---|
| Brokerage client | REST API client for the TopstepX (ProjectX) futures platform: accounts, positions, orders, brackets |
| Quant features | Tick-rule volume delta and CVD from 1-second bars, VWAP bands, ATR, efficiency-ratio regime filter |
| Setup scanner | Rules engine: windows, grading, tiered sizing, approved-order placement, breakeven management |
| Desktop app | tkinter pixel-art character with Approve/Deny controls, speech-bubble alerts and a right-click menu |
| Phone approvals | Push notifications with Approve/Deny actions |
| AI checklist | An LLM reviews each setup against a written checklist before it is shown |
| Scorecard | Replays proposed setups on historical bars and scores them by grade |
| Dashboard | Local web server and HTML dashboard for P&L and rule tracking |

**Tech:** Python, REST APIs, tkinter, Pine Script (TradingView), Claude API, push notifications.

## Design principles

1. **A human approves every trade.** Tick proposes; the trader decides.
2. **Risk rules are enforced in code,** not left to willpower in the moment.
3. **Measure everything.** Every proposed setup is scored, whether it was taken or not.

## Related

- [futures-trading-indicators](https://github.com/neoxxs/futures-trading-indicators): Pine Script indicators for ES/NQ (SMT divergence, market structure)
- [coinbase-perps-bot](https://github.com/neoxxs/coinbase-perps-bot): automated crypto perpetuals bot with backtesting

---

Built by Philip Nedeltchev

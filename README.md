# Tick: AI-Assisted Futures Trading Assistant

A desktop trading buddy for Nasdaq futures. Tick finds setups, asks before every trade, and manages the trades you approve.

> **Source code is private.** Tick is being developed as a subscription product. This page describes what it does and how it's built.

Tick is a small pixel character who sits on top of your charts. Behind him is a Python program connected to a TopstepX futures account and to Claude (Anthropic's AI). He reads the market, proposes trades on MNQ (Micro Nasdaq-100 futures), and handles the steps that are easy to skip in the moment, like moving a stop or stopping after losses.

**He never opens a trade on his own.** Every setup waits for the trader to tap Approve or Deny, on screen or by phone.

## How a trade happens

**Watch → Screen → Analyze → Filter → Ask → Manage**

1. **Watch.** With auto-watch on, Tick checks the market every 5 minutes during four sessions (ET): Asia 7–10 PM, London 3–5 AM, New York 9:45–11:00 AM and 1:30–3:30 PM.
2. **Screen.** He only goes further when price is near a level that matters and the market isn't chopping sideways. This filters weak ideas and keeps AI costs down.
3. **Analyze.** Claude receives recent price bars plus:
   - **Key levels:** VWAP and its bands, session high/low, opening range, and custom levels from TradingView
   - **Order flow:** estimated buying vs. selling pressure, unsupported moves, and absorption
   - **Conditions:** volatility, trend vs. chop, and upcoming high-impact news
   - **His own record:** how past setups performed, so grading stays honest

   Claude works through a checklist (trend, level, stop room, target, timing, chasing, order flow) and proposes a trade or says there isn't one.
4. **Hard filters.** Fixed rules in code get the last word. A setup is rejected if the stop sits inside normal noise, price is stretched, the market is choppy, a level blocks the path too close to entry, or risk exceeds the cap.
5. **Trader decides.** The offer shows direction, size, entry, stop, target, dollar risk and reasoning, and expires after 3 minutes. On approval, Tick re-checks price and rules, then sends the order with its stop and target attached, or rests a limit order that cancels after 30 minutes or if price hits the target first.

## Trade management

- **Breakeven at 1R.** Once a trade is up as much as it risked, the stop moves to the actual entry price.
- **Fitted stops and targets.** Stops go just past nearby swings and levels; targets (default 2R) can be pulled in front of a level that might stop the move.
- **Optional trailing stop.** Off by default.
- **Exit alerts.** Phone notifications when a target, stop or breakeven exit fills.
- **Manual trades.** Tick detects trades entered by hand, warns about a missing stop or oversized position, and moves the stop to breakeven at 1R.

## Account protection

| Guardrail | What it does |
|---|---|
| Position sizing | Sizes each trade from the room left above the account's loss limit (risk capped at 15% of that room, max $600) |
| Goal tracking | Stops proposing trades once the profit target is reached |
| Daily loss limit | Stops after two losses; breakeven exits don't count |
| Cooldown | 15 minutes after a loss before anything new |
| News pause | No new trades within 10 minutes of high-impact US news |
| End of day | No new trades after 3:55 PM ET |
| Leftover orders | Cancels exit orders still working after a position closes |
| Crash watchdog | A separate process alerts the phone if Tick freezes, closes or loses the broker connection |
| AI budget | Daily cap on Claude checks, with some reserved for the New York session |

## Graded setups

Traders can ask for a setup at any time. Tick returns the best one available and grades it honestly: **A+ / Good / Decent / Poor / Don't take**. Every grade can be approved, with clear warnings on the worst, and all account guardrails still apply.

## Phone control

Through the free ntfy app, the trader can Approve/Deny and send commands: `check`, `force`, `status`, `journal`, `scorecard`.

## Keeping score

- **Journal:** logs every priced setup, including denied and blocked ones.
- **Scorecard:** replays every setup on real 1-minute prices, taken or not, and reports results by grade after estimated fees.
- **Self-filter:** if a grade is losing after 30+ replayed trades, Tick stops recommending it until it recovers.
- **Dashboard:** a private web page with trades and results across accounts, viewable on desktop or phone over home Wi-Fi.

## Built with

Python · REST APIs (TopstepX / ProjectX) · Claude API · tkinter · Pine Script (TradingView webhooks) · ntfy push notifications

## Limitations

- Tick can't promise profits. His setups don't yet have a long enough record to prove an edge.
- His limits cover his own setups; he can warn about manual orders but can't block them.
- He needs the computer awake and online.
- Order flow is estimated from 1-second price data, not true order-book data.
- The newest features passed simulated tests but have limited live use so far.

*Futures trading carries a high risk of loss. This page describes software and isn't financial advice.*

## Related

- [multi-agent-market-research](https://github.com/neoxxs/multi-agent-market-research): the AI research workflow Tick grew out of
- [futures-trading-indicators](https://github.com/neoxxs/futures-trading-indicators): Pine Script indicators for ES/NQ
- [coinbase-perps-bot](https://github.com/neoxxs/coinbase-perps-bot): automated crypto perpetuals bot with backtesting

---

Built by Philip Nedeltchev

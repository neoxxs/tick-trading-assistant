# Tick: AI-Assisted Futures Trading Assistant

A desktop trading buddy for Nasdaq futures. Tick finds setups, normally asks before he trades, manages the trades you take, and keeps an honest score.

> **Source code is private.** Tick is being developed as a subscription product. This page describes what it does and how it's built.

> **No proven edge.** Tick's tests have not shown that his setups make money. See [Testing and results](#testing-and-results).

Tick is a small pixel character who sits on top of your charts. Behind him is a Python program connected to a TopstepX futures account and to Claude (Anthropic's AI). He reads the market, proposes trades on MNQ (Micro Nasdaq-100 futures), and handles the steps that are easy to skip in the moment, like moving a stop.

**He asks first, unless you tell him not to.** Normally every setup waits for the trader to click Approve or Deny on the computer. Two features can place a real order without that click: the [autopilot](#autopilot) in LIVE mode, and the "Take the best trade, or none" button. Both can only be started on the computer.

## How a trade happens

**Watch → Screen → Analyze → Filter → Enter → Manage**

1. **Watch.** With auto-watch on, Tick checks the market every 5 minutes during four sessions (ET): Asia 7–10 PM, London 3–5 AM, New York 9:45–11:00 AM and 1:30–3:30 PM.
2. **Screen.** He only goes further when price is near a level that matters and the market isn't chopping sideways. This also keeps AI costs down.
3. **Analyze.** Claude receives recent price bars plus:
   - **Key levels:** VWAP and its bands, session high/low, opening range, and custom levels from TradingView
   - **Order flow:** estimated buying vs. selling pressure, unsupported moves, and absorption
   - **Conditions:** volatility, trend vs. chop, and upcoming high-impact news
   - **His own record:** how past setups performed

   Claude works through a checklist (trend, level, stop room, target, timing, chasing, order flow) and proposes a trade or says there isn't one.
4. **Hard filters.** Fixed rules in code get the last word. A normal setup is rejected if the stop sits inside normal noise, price is stretched, the market is choppy, a level blocks the path too close to entry, or risk exceeds the cap.
5. **Trader decides.** The offer shows direction, size, entry, stop, target, dollar risk and reasoning, and expires after 3 minutes. On approval, Tick re-checks price and rules, then sends the order with its stop and target attached, or rests a limit order that cancels after 30 minutes or if price hits the target first.

## Autopilot

The autopilot runs the same steps without waiting for a click. It has three modes:

| Mode | What it does |
|---|---|
| Off | Tick only offers trades |
| Practice | Does everything except send orders, and keeps score. **This is the starting mode.** |
| LIVE | Places real orders. Asks for confirmation before it turns on. |

- **Waits for confirmation.** It enters only when a finished 1-minute candle touches the entry and closes on the right side. If that doesn't happen within 30 minutes, it drops the idea.
- **Has its own daily limits.** It stops for the day at a set dollar loss or number of trades. Trades entered by hand count toward the loss.
- **Handles crashes.** If Tick stops while sending an order, the autopilot pauses until the trader has checked the account, so it can't send a second one.
- **Won't leave a trade bare.** If a trade it opened has no stop after three checks, it tries to close the trade, pauses and alerts the phone.

**Take the best trade, or none** is a button that looks for one real trade through the same checks, in any autopilot mode. It says "No trade" and why when conditions aren't right, and can be cancelled while it waits for its candle.

The tests don't support trusting either feature with real money yet, so practice mode is where the autopilot belongs for now.

## Trade management

- **Breakeven at 1R.** Once a trade is up as much as it risked, the stop moves to the actual entry price.
- **Tighter stops before 1R.** Tick may suggest moving the stop closer. It only moves if the trader approves.
- **Fitted stops and targets.** Stops go just past nearby swings and levels; targets (default 2R) can be pulled in front of a level that might stop the move.
- **Optional trailing stop.** Off by default.
- **Exit alerts.** Phone notifications when a target, stop or breakeven exit fills.
- **Manual trades.** Tick detects trades entered by hand, warns about a missing stop or an oversized position, and moves the stop to breakeven at 1R.
- **Heads-ups.** Tick points out trades outside New York hours, soon after a loss, or against certain price patterns. These are messages only and never block a trade.

## Account protection

Limits are configurable.

| Guardrail | What it does |
|---|---|
| Position sizing | Sizes each trade to fit a risk cap, which shrinks with the room left above the account's loss limit |
| Goal tracking | Optional. Stops proposing trades once a profit target is reached |
| Loss counter | Alerts after two losses, then uses only the smallest size. Can also stop offers for the day, but that is optional. Breakeven exits don't count |
| Daily dollar stop | Ends the day for the autopilot and the best-trade button. Doesn't cover approved or manual trades |
| Cooldown | 15 minutes after a loss before anything new. Setups the trader asks for skip it |
| News pause | No new trades within 10 minutes of high-impact US news |
| End of day | No new trades from 3:55 PM ET |
| Leftover orders | Cancels exit orders still working after a position closes |
| Crash watchdog | A separate process alerts the phone if Tick freezes or closes. Tick himself warns if he loses the broker connection for 5 minutes |
| AI budget | Daily cap on Claude checks, with some reserved for the New York session |

## Graded setups

Traders can ask for a setup at any time. Tick returns the best one available with a grade from Claude: **A+ / Good / Decent / Poor / Don't take**. Every grade can be approved, with a clear warning on the worst. The news pause, end-of-day rule and risk cap still apply; the loss counter and cooldown only show a warning.

**The grades are unproven.** In testing, better grades did not do better.

## Phone alerts

Setups, fills and warnings arrive through the free ntfy app. **Trades can't be approved from the phone.** With a private access token set up, the trader can also send commands: `check`, `force`, `status`, `journal`, `scorecard`, and `stop`, which turns the autopilot off. None of them can place a trade.

## Keeping score

- **Journal:** logs every priced setup, including denied and blocked ones.
- **Scorecard:** replays every setup on real 1-minute prices, taken or not, and reports results by grade after estimated fees.
- **Self-filter:** if a grade is losing after 30+ replayed trades, Tick stops recommending it until it recovers.
- **Dashboard:** a password-protected page with trades and results across accounts. It opens only on the computer running Tick.
- **Daily bias:** a bullish, bearish or neutral call each morning, graded after the close. It's a record only and never affects a trade.

## Testing and results

Tick includes tools that check his ideas on past prices. None of them can place a trade.

- **Backtest:** tests his kind of levels, stops and exits with fixed rules in place of Claude, next to a coin flip.
- **Claude replay:** shows Claude past moments with nothing after that minute, and plays out his answers.
- **Paper tests:** fixed rules, logged daily and never traded.
- **Order flow recorder:** saves live NQ and MNQ trades with their buy or sell tag, to find out whether real order flow helps.

**None of this has found a proven edge.** Average result per trade after costs, in R (the amount risked):

| Test | Period | Result |
|---|---|---|
| Claude's own picks (replay) | Oct 25 – Dec 24, 2026 | -0.02R over 279 trades, margin of error 0.14R |
| Simple rule: bounce off the level (same moments) | Oct 25 – Dec 24, 2026 | +0.08R over 338 trades, margin of error 0.13R |
| Coin flip (same moments) | Oct 25 – Dec 24, 2026 | -0.07R over 331 trades, margin of error 0.13R |
| Fixed rules, long backtest | May 2019 – Nov 2026 | Every rule lost, by 0.13R to 0.19R a trade |

In the two-month test, every result is within its margin of error of zero, and Claude did no better than the simple rule. The long backtest doesn't include Claude's judgment.

## Built with

Python · REST APIs (TopstepX / ProjectX) · Claude API · tkinter · SQLite · Pine Script (TradingView webhooks) · ntfy push notifications

## Limitations

- Tick can't promise profits. He has losing trades, and his own tests haven't found a proven edge.
- His limits cover his own setups; he can warn about manual orders but can't block them.
- He needs the computer awake and online. Stops and targets already placed stay with the broker, but nobody moves them to breakeven.
- A stop move can fail if the broker refuses it or the connection drops, so it needs checking.
- His setups use order flow estimated from 1-second price data, not true order-book data, and the estimate tends to read too large. He records real trades but doesn't use them in setups yet.
- The autopilot and best-trade button are new. They passed simulated tests but have had little live use.

*Futures trading carries a high risk of loss. This page describes software and isn't financial advice.*

## Related

- [multi-agent-market-research](https://github.com/neoxxs/multi-agent-market-research): the AI research workflow Tick grew out of
- [futures-trading-indicators](https://github.com/neoxxs/futures-trading-indicators): Pine Script indicators for ES/NQ
- [coinbase-perps-bot](https://github.com/neoxxs/coinbase-perps-bot): automated crypto perpetuals bot with backtesting

---

Built by Philip Nedeltchev

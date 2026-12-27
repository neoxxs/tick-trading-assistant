# Tick: AI-Assisted Futures Trading Assistant

A desktop trading buddy for Nasdaq futures. Tick finds setups, normally asks before he trades, manages the trades you take, and keeps an honest score.

> **Source code is private.** Tick is being developed as a subscription product. This page describes what it does and how it's built.

> **No proven edge.** Tick's tests have not shown that his setups make money. See [Testing and results](#testing-and-results).

Tick is a small pixel character who sits on top of your charts. Behind him is a Python program connected to a TopstepX futures account and to Claude (Anthropic's AI). He reads the market, proposes trades on MNQ (Micro Nasdaq-100 futures), and handles the steps that are easy to skip in the moment, like moving a stop.

**He asks first, unless you tell him not to.** Normally every setup waits for the trader to press Approve or Deny, on the computer or on the phone. Two features can place a real order without that: the [autopilot](#autopilot) in LIVE mode, and the "Take the best trade, or none" button. Both can only be started on the computer.

## How a trade happens

**Watch → Screen → Analyze → Filter → Enter → Manage**

1. **Watch.** With auto-watch on, Tick checks the market every 5 minutes in two New York windows (ET): 9:45–11:00 AM and 1:30–3:30 PM. Asia and London windows are optional and off by default.
2. **Screen.** He only goes further when price is near a level that matters and the market isn't chopping sideways. This also keeps AI costs down.
3. **Analyze.** Claude receives recent price bars plus:
   - **Key levels:** VWAP and its bands, session high/low, opening range, and custom levels from TradingView
   - **Order flow:** estimated buying vs. selling pressure, unsupported moves, and absorption
   - **Conditions:** volatility, trend vs. chop, and upcoming high-impact news
   - **News and the team read:** official US economic news from the last day, and the day's [team read](#market-context)
   - **His own record:** how past setups performed, today's losing setups, and [lessons from ideas that failed testing](#learning-from-mistakes)

   Claude works through a checklist (trend, level, stop room, target, timing, chasing, order flow) and proposes a trade or says there isn't one.
4. **Hard filters.** Fixed rules in code get the last word. A normal setup is rejected if the stop sits inside normal noise, price is stretched, the market is choppy, a level blocks the path too close to entry, or risk exceeds the cap. Setups Tick finds himself are also skipped when the stop is so small that costs eat too much of the trade, or when recorded buying and selling clearly runs against it.
5. **Trader decides.** The offer is a short card with direction, size, entry, stop, target, dollar risk and every caution; the full reasoning is one click away. It expires after 3 minutes. On approval, Tick re-checks price and rules, then sends the order with its stop and target attached, or rests a limit order that cancels after 30 minutes or if price hits the target first.

## Market context

Each Nasdaq setup comes with background to help the trader decide. Claude reads the team read and the economic news before he grades; the rest is **advice only** and never changes a grade, size, stop or target. None of it is a proven edge.

- **Team read.** Each weekday morning, a small team of AI analysts studies the news and the chart, argues the bull and bear case, and makes one call: long, short or stand aside. Claude sees it when he grades a setup. He's told it may lower a grade but never raise one.
- **Macro picture.** Whether Treasury yields and the Nasdaq's strength against the S&P 500 are for or against the trade, plus the day's US releases.
- **Entry checks.** Seven quick checks (location, direction, market type, room, news, last trade, stop and size), each a pass, a caution or unknown.
- **Order flow and volume notes.** Who has led recently in recorded NQ and MNQ trades, busy price areas in the way, stacked buying or selling, absorption, and the order book when the broker sends it.
- **Range forecast.** How far the Nasdaq is likely to move that day, never which way.
- **US economic news.** Big releases from official government feeds, on screen and by phone.

**Macro trades** are a separate, simpler kind of offer: a limit order at a key level when both macro signs agree. On real accounts they always need approval. On a broker practice account, Tick places them himself.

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

- **Breakeven at 1R.** Once a trade is up as much as it risked, the stop moves just past the entry price, so a trade stopped there roughly covers its fees.
- **Tighter stops before 1R.** Tick may suggest moving the stop closer. It only moves if the trader approves.
- **Fitted stops and targets.** Stops go just past nearby swings and levels; targets (default 2R) can be pulled in front of a level that might stop the move.
- **Optional trailing stop.** Off by default.
- **Exit alerts.** Phone notifications when a target, stop or breakeven exit fills.
- **Manual trades.** Tick detects trades entered by hand, warns about a missing stop or an oversized position, and moves the stop to breakeven at 1R.
- **Stops that don't match.** Tick warns when the working stops don't add up to the size held, for example after closing part of a trade.
- **Heads-ups.** Tick points out trades outside New York hours, soon after a loss, or against certain price patterns. These are messages only and never block a trade.

## Account protection

Limits are configurable.

| Guardrail | What it does |
|---|---|
| Position sizing | Sizes each trade to fit a risk cap, which shrinks with the room left above the account's loss limit |
| Goal tracking | Optional. Sizes trades toward a profit or payout goal and stops proposing them once it's reached |
| Loss counter | Alerts after two losses, then trades smaller. Can also stop offers for the day, but that is optional. Breakeven exits don't count |
| Fewer trades | Optional. Caps the number of trades per session, spaces them apart and refuses very small stops |
| All accounts together | After one real account hits its loss limit, offers stop on every real account until the next session. A daily trade limit counts trades entered by hand too |
| Opposite trades | Warns about being long on one account and short on another, and refuses any order of his own that would cause it |
| Evaluation deadlines | Shows the days left on a time-limited evaluation account and warns as the end gets close |
| Daily dollar stop | Ends the day for the autopilot and the best-trade button. Doesn't cover approved or manual trades |
| Cooldown | 15 minutes after a loss before anything new, including setups the trader asks for |
| News pause | No new trades within 10 minutes of high-impact US news |
| End of day | No new trades from 3:55 PM ET, and earlier on holidays and half days |
| Leftover orders | Cancels exit orders still working after a position closes |
| Crash watchdog | A separate process alerts the phone if Tick freezes or closes. Tick himself warns if he loses the broker connection for 5 minutes |
| AI budget | Daily cap on Claude checks, with some reserved for the New York session |

**Some optional settings add risk.** Tick can size up trades on evaluation accounts, either on setups the trader asks for or when time is running short. In simulation this passed more accounts but also blew up many more.

## Graded setups

Traders can ask for a setup at any time. Tick returns the best one available with a grade from Claude: **A+ / Good / Decent / Poor / Don't take**. Any grade can be approved, with a clear warning on the worst. The account-wide limits, cooldown, news pause, end-of-day rule and risk cap still apply; the two-loss counter only warns and cuts the size.

After a requested setup is finished, Tick can keep looking and bring the next one, each waiting for approval, up to a daily limit.

**The grades are unproven.** In testing, better grades did not do better.

## Phone alerts

Setups, fills and warnings arrive through the free ntfy app. **Setup alerts can carry Approve and Deny buttons.** A tap counts once, only for that setup and only for 3 minutes, and goes through the same checks as a click on the computer. The buttons can be limited to private alert channels or turned off.

With a private access token set up, the trader can also send commands: `check`, `force`, `status`, `journal`, `scorecard`, and `stop`, which turns the autopilot off. None of these typed commands can place a trade.

## Keeping score

- **Journal:** logs every priced setup, including denied and blocked ones.
- **Scorecard:** replays every setup on real 1-minute prices, taken or not, and reports results by grade after estimated fees.
- **Main score:** one question with its rule fixed in advance: do new setups make money after fees? It answers yes, no or can't tell yet, and only at set checkpoints.
- **Self-filter:** if a grade is losing after 30+ replayed trades, Tick stops recommending it until it recovers.
- **Dashboard:** a password-protected page with trades and results across accounts. It opens only on the computer running Tick.
- **Terminal:** a read-only page showing everything going in and out as it happens: prices, news, what Claude was asked and answered, orders, and the thinking behind every decision, even when the answer is no trade.
- **True profit:** payouts minus what the accounts cost.
- **Daily bias:** a bullish, bearish or neutral call each morning, graded after the close. It's a record only and never affects a trade.

## Learning from mistakes

- **Failed tests.** Claude reads what failed on past prices before he grades a setup, so an idea that already failed doesn't earn a better grade.
- **Repeated mistakes.** Tick compares his losing setups with the rest. A habit counts as a mistake only after many separate setups, when luck no longer explains it. He then skips his own setups that repeat it, and drops the rule if it stops being true.
- **Loss team.** After the close, Claude can review the day's losses and suggest ideas. Each idea is only counted on trades made after it was written, and it never places or blocks an order.

None of this has been shown to improve results yet.

## Testing and results

Tick includes tools that check his ideas on past prices. None of them can place a trade.

- **Backtest:** tests his kind of levels, stops and exits with fixed rules in place of Claude, next to a coin flip.
- **Claude replay:** shows Claude past moments with nothing after that minute, and plays out his answers.
- **Paper tests:** seven fixed rules, logged on new days and never traded.
- **Account simulator:** replays past trades as thousands of make-believe accounts to see how many would survive.
- **Order flow recorder:** saves live NQ and MNQ trades with their buy or sell tag, to find out whether real order flow helps.

Many ideas have been tried. One passed its test on past prices, an overnight idea that isn't part of Tick's setups and is only being tracked on paper. **None of this has given Tick's setups a proven edge.**

## Built with

Python · REST APIs (TopstepX / ProjectX) · Claude API · tkinter · SQLite · Pine Script (TradingView webhooks) · ntfy push notifications

## Limitations

- Tick can't promise profits. He has losing trades, and his own tests haven't found a proven edge.
- His limits cover his own setups; he can warn about manual orders but can't block them.
- Approving from the phone only works while the computer is on and Tick is running.
- He needs the computer awake and online. Stops and targets already placed stay with the broker, but nobody moves them to breakeven.
- A stop move can fail if the broker refuses it or the connection drops, so it needs checking.
- Claude judges order flow from an estimate built on 1-second price data, which tends to read too large. Recorded trades are used for notes and to skip setups, and show as unknown when the recording has gaps.
- Much of Tick is new, including the autopilot, best-trade button and phone approval. It passes simulated tests but has had little live use.

*Futures trading carries a high risk of loss. This page describes software and isn't financial advice.*

## Related

- [multi-agent-market-research](https://github.com/neoxxs/multi-agent-market-research): the AI research workflow Tick grew out of
- [futures-trading-indicators](https://github.com/neoxxs/futures-trading-indicators): Pine Script indicators for ES/NQ
- [coinbase-perps-bot](https://github.com/neoxxs/coinbase-perps-bot): automated crypto perpetuals bot with backtesting

---

Built by Philip Nedeltchev

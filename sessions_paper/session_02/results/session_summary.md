# Session 02 — Summary (Paper Track)

- **Session number:** 02 (continuation; second paper session)
- **Symbol / timeframe:** BINANCE:BTCUSDT, 1-minute
- **Strategy used:** EMA9/EMA21 Trend-Follow + Continuation Entry **v02** (snapshot `../strategy/strategy_v02.md`)
- **Start time:** 09:00 Europe/Berlin — anchor bar unix 1781161200
- **End time:** 10:00 Europe/Berlin — bar unix 1781164800
- **Runtime:** 60 minutes of market/bar time (measured from exchange bar timestamps; OS clock unreliable)
- **Starting balance:** $1000.00 (trade_reset, confirmed via trade_status; 0.075%/side commission, 10:1 leverage)
- **Ending balance:** $975.43 (trade_status; broker = source of truth)

## Session objective result
- **Net P&L:** −$24.57 (**−2.46%**)
- **+5% target:** **MISSED**
- One trade taken and lost; the rest of the hour was chop in which the strategy (correctly) produced no clean trigger.

## Number of trades
- **1 filled** (0 wins / 1 loss, win rate 0%). Avg R −2.26 (best/worst both −2.26R; single trade).
- **2 additional valid short triggers never reached the book** — orders were rejected for insufficient margin (oversize) before the sizing rule was corrected. They are documented in the log but, having never opened a position, carry no trade-log row and no P&L.
- **Max drawdown:** ≈ −2.46% (equity peaked ~+$6 intratrade at ~$999.7, troughed at the $975.43 close).

## Market conditions
- Three regimes in the hour: (1) **09:00–09:12 downtrend** — price fell ~62,985→62,616 (EMA9<EMA21, EMA21 falling); (2) **09:12–09:20 base/reversal** — an oversold (RSI~28) bounce stalled the downtrend and flipped it; (3) **09:20–10:00 chop** — after a sharp pop to ~62,843, BTCUSDT spent 40 minutes whipsawing in a tight ~62,616–62,750 band with the EMAs converged and flat.
- Net move over the hour: roughly −0.4% (≈ 62,985 → 62,738), but almost all of it was non-trending chop around two brief impulse legs.

## Strategy used
- v02 = v01 + a continuation/pullback entry (Entry B) + a session-window no-entry rule, all numeric parameters unchanged (see strategy changes below). Entry A (EMA9×EMA21 cross) unchanged.

## Trade review
- **Trade #1 (LONG, Entry A cross-up):** EMA9 crossed above EMA21 on the 09:21 close after the reversal leg (green momentum bar, EMA21 rising, RSI 60). Entered ~at trigger level, filled **62,753.45**, SL 62,675 / TP 62,963 (broker brackets). It poked to 62,843 (+0.14%) then faded; pullbacks held EMA9 for ~12 bars before momentum died, and at ~09:38 the EMAs reverse-crossed exactly as price hit the stop. Broker SL filled **62,670** (5pt slippage). **−$24.57, −2.26R.** A textbook valid signal that died in the surrounding chop — the entry was correct by the rules; the market simply didn't trend.
- **The two rejected shorts (Entry B, 09:03 & 09:12):** both were rule-valid pullback-to-EMA9 + red-reclaim continuation triggers in the 09:00–09:12 downtrend. Both orders were **rejected for margin** because I capped notional to balance×10 = $10,000, ignoring the $100 margin buffer (usable margin only $900 → max notional ~$9,000). Diagnosed via `ui_evaluate` on the broker (status 5 = rejected). After correcting the cap to (balance−buffer)×10, the long filled normally **with brackets** — so brackets/duration were never the cause.

## Risk review
- Hard limits respected: max one position, 2% risk cap (the trade actually risked ~1.1% price-risk / $10.87), no martingale, no revenge trading (the post-loss bars were correctly skipped as chop, not chased).
- **Fee drag is the headline risk finding.** At 10:1 leverage a 2%-risk trade with a ~0.13% stop produces ~$8.7k notional; round-trip commission (~0.15%) ≈ **$13**, i.e. ~1.2× the dollar price-risk. So a clean −1R stop-out realised as **−2.26R**. The TP floor (0.30%) is sized to clear fees on a *win*, but on a *loss* you pay full fees on top of the stop — making the effective loss far worse than −1R. This silently determines expectancy.

## Weaknesses (exposed this session)
1. **Sizing bug (now fixed mid-session):** the leverage cap must subtract the margin buffer, or large orders are rejected. Cost two valid short entries in the only trending part of the hour. The base strategy's sizing section says `notional <= balance*10` — that is wrong on this broker.
2. **Fee drag at high leverage / tight stops:** fees scale with notional, not risk; tight structural stops blow the realised R far below −1 on losses. Not accounted for anywhere in v02's sizing/expectancy.
3. **Whipsaw in chop (again):** Entry A took a valid cross that immediately rolled over; Entry B's continuation logic kept *arming* in the chop but the slope filter mostly (correctly) vetoed it. The single timeframe gives no way to tell "trend" from "range" beyond the flat-EMA21 heuristic, which is lagging.
4. **Polling vs. fast bars:** two triggers fired inside a single fast bar between polls; not fatal here (price didn't run), but the cadence can miss the exact trigger close.

## Improvements for the next session (hypotheses to test)
1. **Fix the sizing rule permanently:** cap `notional <= (balance − margin_buffer) × leverage` (buffer ≈ 10% of balance here). Carry this into v03's strategy doc so orders are never rejected.
2. **Make sizing fee-aware / reduce leverage:** either cap leverage lower (e.g. 3–5×) so notional and therefore fees shrink, or require a minimum stop distance such that round-trip fees are a small fraction of risk (e.g. fees ≤ 0.3R). This directly attacks the −2.26R-per-stop problem.
3. **A chop filter to stand down when EMA21 is flat:** add an explicit "EMA21 slope magnitude over N bars must exceed X" gate (not just sign), so the system stops arming during glued-EMA ranges like 09:20–10:00.
4. **Gather more trades before judging Entry B:** it never actually filled this session (margin), so the continuation entry still has **no realised data** — priority next session is to let it trade (correctly sized) and measure it.

## Strategy changes made before the session
- Adopted **v02**: added **Entry B (continuation/pullback)** and a **session-window no-entry rule**; **all numeric parameters unchanged** from v01. Motivated by session_01's 0-trade result (a pure crossover can't enter a running trend). Changelog strategy fields were written before monitoring; results filled at session end.

## Headline
A 60-minute live paper session that finally **traded**: one rule-valid EMA-cross long (the new pipeline worked end-to-end once sized correctly) that whipsawed back to its stop in a choppy tape, closing **−$24.57 (−2.46%)**, target missed. The session's real value is two diagnostics it forced out: (1) the leverage cap must leave the **margin buffer** or orders are rejected (which silently killed two valid short entries), and (2) at 10× leverage **fees (~1.2× the price-risk) turn a −1R stop into −2.26R** — the dominant driver of expectancy and the top priority to fix in v03.

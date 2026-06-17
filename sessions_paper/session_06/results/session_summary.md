# Session 06 — Summary (BINANCE:BTCUSDT 1m, live Paper Trading)

- **Session number:** 06
- **Date:** 2026-06-17
- **Strategy:** v06 (snapshot: sessions_paper/session_06/strategy/strategy_v06.md)
- **Start time:** 09:00 Europe/Berlin (anchor bar unix 1781679600, derived live from OHLCV)
- **End time:** ~09:58 Europe/Berlin (T2 closed on reverse-cross in the session's final bars; flat thereafter, no new entries allowed in the 09:58+ window; session boundary 10:00 / unix 1781683200)
- **Runtime:** 60 min market/bar time from the 09:00 open bar (full session)
- **Starting balance (trade_status):** $1000.00 (reset; commission 0.075%/side; 10× leverage)
- **Ending balance (trade_status):** $974.17

## Session objective result
- **Net P&L: −$25.83 (−2.58%).** Target **+5%: MISSED.** Result was a net loss.
- Equity path: flat through 09:00–09:19; one short (T1) from 09:21, chopped around breakeven, time-stopped −$8.16 at 09:47; a second short (T2) from 09:51 went to +$12.80 (equity briefly back to ~$1000.4) then fully reversed and was cut −$17.67 at 09:58. Intratrade equity low ≈ $972.7 (−2.7%).

## Trades (2)
| # | Entry | Dir | Type | Fill in | Stop | TP | Exit | Fill out | P&L | R | Reason |
|---|-------|-----|------|---------|------|----|------|----------|-----|---|--------|
| T1 | 09:21 | short | Entry C (flag-break) | 65537.68 | 65729.25 | 65087.35 | 09:47 | ~65533 | −$8.16 | −0.49R | time_stop |
| T2 | 09:51 | short | Entry B (pullback) | 65407.99 | 65637.00 | 65053.60 | 09:58 | ~65513 | −$17.67 | −0.89R | reverse_cross |

- **Trades:** 2 | **Wins:** 0 | **Losses:** 2 | **Win rate:** 0%
- **Avg R:** −0.69R | **Best:** −0.49R | **Worst:** −0.89R
- **Max drawdown:** ≈ −2.7% (intratrade equity low ~$972.7); closed −2.58%

## Market conditions
A textbook **mean-reverting / whippy** hour — the dominant regime in 5 of the now-6 paper sessions. The first ~18 min chopped 65556–65710 with every impulse reverting (a +110pt pop 65586→65710 round-tripped entirely). Then a genuine **range breakdown** developed (65556 → new lows 65482 → 65477 → 65444 → a −170pt spike to 65251), but **every down-leg was bought back hard** within a few bars, and the hour ended with a full reversal back up to ~65580. Net hourly move was small despite large intrabar swings. EMA9–EMA21 separation only reached the v06 a2 gate (0.03%) during the genuine breakdown legs; in the chop it sat at 0.02–0.03% (below gate), and at fresh crosses ~0.

## Strategy used
v06: EMA9/EMA21 trend-follow (Entry A cross / B pullback / C flag-break) gated by a recalibrated regime gate (a1 slope 0.018%, a2 separation 0.03%, branch-b 1.3×median-range expansion + 2-bar follow-through), PLUS the new **Entry D range-fade** for the chop regime. Fee-survival stop floor 0.35% / cap 0.70%, trend TP 1.8R, reverse-cross exit, 25-bar trend time-stop, 2% risk, margin-aware sizing, session-window rule.

## Trade review
- **T1 (Entry C short, −0.49R, time_stop):** The most structurally legitimate signal of the day — a 138pt expansion bar that broke 65556 support to a new session low, with the gate passing via **both** a2 (−0.038%) and branch-b (incl. the new follow-through). Entry was timely; the bounce-to-fill even gave a better short price. But the breakdown immediately stalled into dead low-vol chop, retraced to entry, and ground to the 25-bar time-stop ~flat on price (+$0.4). The **~$8.56 round-trip fees dominated** → −$8.16. Painfully, the breakdown's *second* leg (to 65444/65251) began ~1 bar after the time-stop closed me.
- **T2 (Entry B short, −0.89R, reverse_cross):** A valid pullback-reclaim short in the resumed downtrend (a2 −0.043%), entered inside the session window. Fill (65408) came in well below the trigger (price broke down on entry). It worked immediately to +$12.80 (price −170pt to 65251, within ~200pt of the 1.8R TP) — but the TP was never hit and the move fully reversed back above entry; cut on the reverse-cross/trend-flip at session end for −$17.67.
- **Execution issue (caught & fixed):** T2's initial SL was computed off the *intended* entry (65466) not the actual fill (65408); the lower fill widened the stop to 287pt = 2.5% risk, breaching the 2% hard limit. Detected immediately and **corrected via cancel+replace to SL 65637** (the 0.35% floor off the real fill = 2.0% risk). A manual standalone stop was used, which left an orphan working order after the close — cleared with trade_flatten.

## Risk review
- Both trades sized to ~2% (T1 risk $16.71/1.67%; T2 corrected to $19.83/2.0%). Max one position throughout. No martingale, no revenge (T2 was a fresh rule-valid signal in a continuing trend, not a size-up after T1). Intratrade DD never exceeded ~2.7%; neither −1R stop was hit (T1 time-stopped, T2 cut on reverse-cross inside −1R).
- **Fees remain the structural drag:** at the 0.35% floored stop, round-trip fees ≈ 0.5R, so any trade that exits near entry price is a ~−0.5R loss regardless of signal quality (T1 is the clean example).
- The SL-off-intended-entry bug is the one real risk-process miss; it was caught and corrected within the limit, but the sizing/stop must be computed off the **fill**, not the intended entry, especially when fills slip.

## Weaknesses
1. **The gate still only clears on violent impulses that, in a reverting tape, revert** — exactly the v05 finding. Both trades fired on genuine breakdown momentum and both got bought back. v06's follow-through filter screened lone single-bar spikes (good) but a multi-bar breakdown into support at oversold RSI is still a high-reversion-probability short.
2. **Fee drag at the 0.35% floor (~0.5R round trip)** turns breakeven-price exits into ~−0.5R losses (T1).
3. **branch-a a2 (0.03%) is still near the 1m ceiling** — it only passed on the strong breakdown legs; in the chop and at fresh crosses it sat below, so Entry A crosses were repeatedly vetoed for lagging the expansion bar by a bar (09:10 cross). The lowering helped (a2 *did* fire for the first time on T1/T2) but it gates only the late, extended part of a move.
4. **Entry D never armed** — the chop never presented a clean range extreme *poke-and-reject* while the trend gate was failing; it stayed mid-range. New & unvalidated still.
5. **25-bar time-stop unlucky on T1** (closed 1 bar before the real move) — but it's a fixed rule; the issue is really #1/#2, not the time-stop length.
6. **SL computed off intended entry, not fill** — process bug (caught/corrected).

## Improvements for next session (v07)
1. **Headline — anti-reversion location filter for branch-b/expansion entries:** do NOT take a breakout/breakdown entry when price is entering INTO a recent extreme/support-resistance at a stretched RSI (e.g. skip a short whose trigger closes within X of the session/range low with RSI < ~32, mirror for longs). Both T1 and T2 shorted into/near the lows and got reverted. Pair with: require the trigger to break a level with *room to run* (not into immediate support).
2. **Attack fee drag directly:** either (a) raise the minimum reward (only take trades whose realistic near-term target ≥ ~2.5–3× round-trip fees, i.e. tie a minimum TP-distance to the fee, not just to R), or (b) reduce per-trade fee exposure (smaller notional / lower leverage) so a breakeven-price exit isn't −0.5R. v07 should make a trade that goes nowhere cost ~0, not −0.5R.
3. **Make Entry A usable on fresh crosses:** allow the gate to read the expansion on the bar(s) immediately PRECEDING the cross (the impulse that caused it), not only the cross bar itself — the 09:10 cross was vetoed because the expansion was one bar earlier.
4. **Reconsider the time-stop / add a "let a winner run past the time-stop if trending" rule** — cautiously; T1 would have profited, but T2 shows holding longer also reverses. Lower priority than #1/#2.
5. **Tighten Entry D triggering OR consider it the primary chop tool** — given chop dominates 5–6/6 sessions, a working mean-reversion fade is likely the higher-expectancy mode than trend-breakout; loosen its range/RSI conditions so it actually arms, and test it.
6. **Process fix (adopt as rule):** compute stop_distance, size, and brackets off the **actual fill** read back from trade_status, not the intended entry — re-place brackets if the fill slips enough to change the % stop.

## Strategy changes made before the session
v06 (vs v05): (1) recalibrated branch-a to reachable 1m values (a2 0.06%→0.03%, a1 0.03%→0.018%); (2) added an anti-spike 2-bar follow-through requirement to branch-b breakout entries; (3) lowered branch-b multiple 1.5×→1.3× (median anchor); (4) added **Entry D — range-fade** for the chop regime (evaluated only when the trend gate fails both branches). All hard risk limits unchanged. See the changelog for full rationale.

## Headline takeaway
v06's recalibrated gate **worked as intended** — for the first time since session_02 it produced trades, and a2 cleared the gate legitimately on a genuine breakdown. But both shorts, though directionally correct on entry and well-managed, were beaten by the session's relentless mean-reversion (every down-leg bought back) and by **fee drag at the floored stop**. Net −2.58%. The lesson is no longer "the gate won't let me trade" (fixed) but "the gate lets me trade breakouts that revert, and fees punish the flat ones" — so v07's priorities are an anti-reversion *location* filter and a direct fix to fee drag, plus finally getting the Entry D fade to arm in the chop that keeps dominating.

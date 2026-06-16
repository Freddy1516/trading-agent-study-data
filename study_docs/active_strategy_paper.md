# Active Strategy (Paper) — EMA9/EMA21 Trend-Follow + Continuation/Breakout (BINANCE:BTCUSDT 1m)

Version: v05 (extends v04 — the headline rebuild of the REGIME GATE so it measures trend
strength on the TREND INTO the pullback, not on the trigger/pullback bar itself; adds a
no-retrace continuation entry (Entry C); fixes the self-inflating expansion denominator;
loosens the EMA9-touch tolerance. Stop band, TP, exits, sizing, session window, velocity-test
mapping unchanged.)
Symbol: BINANCE:BTCUSDT — Timeframe: 1m
Execution: live TradingView Paper Trading via trade_* tools.
This file is DOCUMENTATION the agent reads and acts on with its own judgment.

## What changed vs v04 (and WHY)

v04 was the third straight 0-trade session (sessions 01, 03, 04 all 0 trades; the only ever
trade was v02's single −2.26R fee-dominated loss). v04's stress test produced a DECISIVE,
repeatable finding: **the regime gate is anti-correlated with the Entry-B pullback it is
supposed to gate.** Entry B arms on a counter-trend pullback to EMA9. That same pullback
(i) flattens the 3-bar EMA21 slope below the magnitude threshold → kills branch-a, AND
(ii) reverses EMA9's short-term direction against the trade → kills branch-b's fast-line
sub-test. So at the exact bar Entry B arms, BOTH gate branches fail. Confirmed on FOUR valid
Entry-B structures in session_04 (09:05, 09:15, 09:21, 09:52), each blocked solely by the
gate. Entry B therefore has NO realised data after four sessions. Two secondary flaws:
branch-b's 1.5×-style range test used a trailing MEAN that the expansion bars themselves
inflate (3 near-misses), and the pullback-to-EMA9 touch requirement was too strict for fast
trends (shallow ~5–6pt misses, and non-retracing grinds had no entry path at all). v05 fixes
exactly these, per the documented session_04 → v05 plan:

1. **REBUILD — regime gate is measured OFF the trigger bar (the headline change).** Branch-a
   now passes if EITHER (a1) the EMA21 slope INTO the pullback — a 3-bar slope window ENDING
   2 bars BEFORE the trigger (EMA21[t−2] vs EMA21[t−5]) — meets the magnitude threshold, OR
   (a2) the EMA9–EMA21 SEPARATION at the trigger ≥ 0.06% of price (a live trend keeps the fast
   line meaningfully separated from the slow line even during a shallow pullback). WHY: a normal
   pullback no longer erases the regime read, because we read the trend that PRECEDED the dip,
   or the standing EMA separation — neither of which the pullback destroys. This is the single
   change meant to finally let Entry B trade.

2. **DROP — branch-b's EMA9-direction sub-test is removed.** WHY: it is definitionally violated
   by a pullback/reclaim bar and was the second of the two branch-b vetoes. Branch-b is now
   purely a volatility-expansion + decisive-close test.

3. **FIX — branch-b's expansion denominator is the MEDIAN range of the prior 10 closed bars
   (not the mean), multiple lowered 1.8× → 1.5×.** WHY: the median is robust to the very
   expansion bars that signal a move (which inflate a trailing mean), so a genuine impulse is
   no longer measured against an average it just lifted.

4. **ADD — Entry C: no-retrace continuation (flag/break-of-prior-bar-extreme).** WHY: strong
   grinds (session_04's 09:10→66000 rally, the post-09:32 down-leg) made shallow or no pullback
   to EMA9, so cross-only Entry A (fires once, then gone) and pullback-only Entry B left a clean
   sustained trend with NO entry path. Entry C joins a gate-confirmed established trend on a
   break of the prior bar's extreme out of a brief pause (a flag), with a momentum close — never
   a vertical chase (a pause bar must precede the break; RSI exhaustion still vetoes).

5. **LOOSEN — EMA9-touch tolerance for Entry B: a "touch" = the bar's low (long) comes within
   0.05% of price of EMA9 (≈ 33pt at 66k), mirror for shorts.** WHY: session_04's shallow dips
   missed EMA9 by ~5–6pt and were rejected; the fast line is an approximate magnet, not a line
   to the tick.

6. **Everything else identical to v04:** fee-survival stop floor 0.35% / skip cap 0.70%,
   TP 1.8R / 0.30% floor, reverse-cross exit, 25-bar time-stop, 2% risk, 10× leverage,
   margin-aware sizing cap (balance×9), session-window no-entry rule, mandatory velocity-test
   indicator mapping.

## Design intent (participation mandate)

The objective is to MAKE A PROFIT and to PARTICIPATE. Four sessions, one trade. The protocol is
explicit: sitting flat is not success; take the valid setups the strategy produces. v05
deliberately WIDENS participation (decoupled gate, looser touch, new breakout entry) while
keeping every HARD risk limit intact (2% risk, one position, 0.70% stop cap → skip, fee-survival
floor, no martingale, no revenge trading). The anti-chop protection still exists — it now lives
in the regime gate measured CORRECTLY (pre-pullback slope OR live EMA separation OR a true
median-based expansion), so glued-flat chop (tight EMA separation, no expansion, no prior slope)
still fails the gate; we have stopped letting a pullback masquerade as chop.

## Indicators (read LIVE from TradingView — never computed)

- EMA9  = "Moving Average Exponential", length 9, source close   (fast line)
- EMA21 = "Moving Average Exponential", length 21, source close  (slow line)
- RSI14 = "Relative Strength Index", length 14                   (sanity gate)

Reliability handling (two studies share the display name "Moving Average Exponential"):
- Map each EMA by its ENTITY ID + configured length via data_get_indicator (`in_0` = length:
  9 vs 21), NOT by name. data_get_study_values returns EMAs in chart_get_state order; bind
  value[i] to the entity at chart position i, then label by that entity's length.
- **Velocity cross-check (MANDATORY each session before the first trade):** read study values
  across consecutive bars spanning a DECISIVE move; the EMA that moves MORE per bar is EMA9
  (faster). Confirm it equals the entity-length mapping. In sessions 03 AND 04 the array order
  was REVERSED vs the prior note (value[0]=EMA9). NEVER trust a cached mapping; a small-move
  velocity test can mislead — a large directional move is the arbiter.
- Entity IDs are session-specific — RE-DERIVE each session.
- data_get_study_values returns EU-formatted numbers ("65.818,86" = 65818.86) — parse accordingly.
- After adding/changing any study, wait ~4s before reading; values populate on a delay.
- Study values reflect the LIVE (forming) bar. For closed-bar logic, read right after a new
  bar opens (the just-closed bar's value is then ≈ fixed) and track the series across cycles
  to get "one/two/three/… bars ago".
- Do not trade on an unreadable indicator — resolve first.

## Bias / Regime

- Bullish stack: EMA9 > EMA21 ; Bearish stack: EMA9 < EMA21
- **Regime gate (anti-chop) — passes if EITHER branch (a) OR branch (b) holds.** Let t = the
  CLOSED trigger bar; "[t−k]" = the value k closed bars before t.
  - **(a) Established-trend branch — measured OFF the trigger bar (passes if a1 OR a2):**
    - **(a1) Pre-pullback slope:** 3-bar EMA21 slope ENDING 2 bars before the trigger.
      LONG:  (EMA21[t−2] − EMA21[t−5]) / price ≥ +0.03%.
      SHORT: (EMA21[t−2] − EMA21[t−5]) / price ≤ −0.03%.
    - **(a2) Live EMA separation:** the standing trend strength at the trigger.
      LONG:  (EMA9[t] − EMA21[t]) / price ≥ +0.06%.
      SHORT: (EMA9[t] − EMA21[t]) / price ≤ −0.06%.
  - **(b) Breakout-expansion branch — fresh impulse out of compression (ALL must hold):**
    - Range expansion: trigger-bar range (high − low) ≥ 1.5 × the **MEDIAN** range (high−low)
      of the prior 10 closed bars (raw OHLCV — median, not mean; robust to self-inflation).
    - Decisive directional close: LONG → close ≥ high − 0.33×range (top third);
      SHORT → close ≤ low + 0.33×range (bottom third).
    - (No EMA9-direction sub-test — removed in v05.)
  - If NEITHER branch holds → chop / no genuine direction → NO trade (all entries).
  - Stop-cap note: a setup that only qualifies via (b) but whose structural stop > 0.70% of
    price is still SKIPPED by the stop cap below (too-volatile breakout = poor location).

## Entry A — Crossover (evaluated on a CLOSED 1m trigger bar)

Fires only on the bar where the cross actually occurs.

LONG — all must hold:
1. Cross up: prior closed bar EMA9 <= EMA21, trigger bar EMA9 > EMA21.
2. **Regime gate passes (branch a OR b), LONG direction.**
3. Momentum: trigger bar closes GREEN (close > open) AND close > EMA9.
4. RSI14 < 75 (skip exhaustion).

SHORT — mirror:
1. Cross down: prior bar EMA9 >= EMA21, trigger bar EMA9 < EMA21.
2. **Regime gate passes (branch a OR b), SHORT direction.**
3. Momentum: trigger bar closes RED (close < open) AND close < EMA9.
4. RSI14 > 25.

## Entry B — Continuation / Pullback to EMA9 (evaluated on a CLOSED 1m trigger bar)

For an ALREADY-established trend (no fresh cross this bar). Complements Entry A.

LONG continuation — all must hold:
1. Established bullish stack: EMA9 > EMA21 on the trigger bar AND already > EMA21 on the
   prior closed bar (NOT a just-now cross — that is Entry A's job).
2. **Regime gate passes (branch a OR b), LONG direction.**
3. Pullback occurred (with v05 touch tolerance): within the last 3 closed bars (incl. trigger),
   the LOW of the trigger bar or one of the 2 prior bars came **within 0.05% of price of EMA9**
   — i.e., low <= EMA9 + 0.05%×price — while the trend stayed intact (no closed bar in that
   window CLOSED below EMA21).
4. Reclaim with momentum on the trigger bar: closes GREEN (close > open) AND close > EMA9.
5. RSI14 < 75.

SHORT continuation — mirror:
1. Established bearish stack: EMA9 < EMA21 on trigger AND prior closed bar.
2. **Regime gate passes (branch a OR b), SHORT direction.**
3. Pullback: within the last 3 closed bars a HIGH came within 0.05% of price of EMA9
   (high >= EMA9 − 0.05%×price); no closed bar CLOSED above EMA21.
4. Reclaim: trigger bar closes RED (close < open) AND close < EMA9.
5. RSI14 > 25.

One entry per pullback: after a continuation trade exits, require a FRESH pullback (a new dip
to the EMA9 zone after price has moved away from it) before another Entry-B trade in the same
trend. Do not stack into the same pullback.

## Entry C — No-retrace continuation / flag-break (evaluated on a CLOSED 1m trigger bar)  [NEW v05]

For a gate-confirmed established trend that does NOT retrace to EMA9 (the no-entry-path gap from
session_04). Joins on a break of the prior bar's extreme out of a brief pause — a flag-break,
never a vertical chase.

LONG — all must hold:
1. Established bullish stack: EMA9 > EMA21 on the trigger bar AND prior closed bar (not a fresh
   cross). Price trading ABOVE EMA9 region (this is the path for trends that did NOT dip to EMA9
   — if a pullback-to-EMA9 occurred, that is Entry B's job; A > B > C priority handles dedupe).
2. **Regime gate passes (branch a OR b), LONG direction.**
3. Flag-break: trigger bar CLOSE > the HIGH of the prior closed bar (breaks the prior bar's
   extreme in the trend direction).
4. Pause-before-break (anti-chase): at least ONE of the 2 prior closed bars was a PAUSE —
   its range <= the MEDIAN range of the prior 10 closed bars, OR it closed against the trend
   (red, for a long). This makes the setup a flag/consolidation break, not a chase of a
   vertical run.
5. Momentum: trigger closes GREEN (close > open) AND close > EMA9.
6. RSI14 < 75 (skip exhaustion).

SHORT — mirror (stack bearish both bars; close < prior bar LOW; a pause bar in the prior 2;
close RED and < EMA9; RSI14 > 25).

One entry per leg: after an Entry-C trade exits, do NOT re-enter Entry C on the immediately
following bars — require an intervening PAUSE bar or a pullback toward EMA9 (a fresh flag)
before another Entry-C in the same trend. Do not pyramid a vertical move.

## Entry priority / dedupe

On a given closed bar, evaluate in order and take the FIRST that fires: **Entry A (fresh cross)
→ Entry B (pullback reclaim) → Entry C (flag-break)**. Never two entries on one bar; max one
open position.

## Order placement

Entry = MARKET order placed the moment the trigger confirms (fills ≈ trigger close). SL/TP
attached as brackets on the same trade_place call. Recorded entry price is the ACTUAL fill
read back from trade_status.

## Stop-Loss (volatility-relative, structural; FEE-SURVIVAL FLOOR)

- Raw structural stop:
  - Long: stop = min(low of trigger bar and the 2 prior bars) − buffer
  - Short: stop = max(high of trigger bar and the 2 prior bars) + buffer
  - buffer = 0.02% of price
- stop_distance = |entry − raw stop|, then clamp by percent-of-price:
  - **Floor: stop_distance >= 0.35% of price** (fee-survival; widen to the floor if the raw
    structural stop is tighter). fee ≈ 0.43R at the floor.
  - **Cap: if raw stop_distance > 0.70% of price, SKIP the setup** (too volatile / poor location).

## Take-Profit (fee-aware)

- TP = entry +/- 1.8 * stop_distance (using the clamped stop_distance).
- Floor: TP distance >= 0.30% of price (with the 0.35% stop floor, 1.8R = 0.63% so this rarely
  binds; kept as a safety floor).

## Reverse-Cross Exit (agent-managed — the primary cut)

- If, while the position is open, the EMAs cross back against the position on a CLOSED bar
  (long open & EMA9 crosses below EMA21; short open & EMA9 crosses above EMA21), close at
  market with trade_close, then poll trade_status until flat. With the wide stop floor the
  reverse-cross usually triggers BEFORE the stop — it is the normal exit; the wide stop is the
  catastrophe backstop. In addition to broker SL/TP brackets.

## Time-Stop

- 25 completed 1m bars after entry. If neither bracket nor reverse-cross has exited by then,
  close at market (trade_close), then poll until flat.

## Session-window rule

- Do NOT place a NEW entry once fewer than 2 full 1m bars of runtime remain — i.e., no new
  entry on the bar at/after anchor+3480 (the 09:58 bar) through session end. Managing an
  already-open position continues normally (brackets, reverse-cross, time-stop, session-end
  flatten still apply).

## Position Sizing (margin-aware cap)

- risk_usd = 2% * current balance (from trade_status)
- stop_distance = clamped |entry − stop| in USD per 1 BTC (floor 0.35%)
- size_btc = risk_usd / stop_distance
- notional = size_btc * entry
- **Leverage cap: notional <= (balance − margin_buffer) * leverage**, margin_buffer = 10% of
  balance, leverage = 10 → max notional = balance × 9. If exceeded, reduce size_btc to the cap
  (realized risk then < 2%, acceptable).
- Round size_btc to 5 decimals.
- (At the 0.35% stop floor, notional ≈ risk_usd / 0.0035 ≈ $5.7k at $1000 balance — under the
  ~$9k cap — so full 2% risk is normally used.)

## Execution & Recording (FIXED by protocol)

- Entry/exit/PnL read from trade_status (broker = source of truth); PnL is NET of fees.
- SL/TP sent as brackets on the trade_place call; broker manages them.
- Reverse-cross and time-stop exits are the agent's responsibility (trade_close).
- After place/close/flatten, poll trade_status until the expected state is reached.

## Risk / Conduct

- Max one open position. Risk always 2% of current balance — never increased after a loss.
- "No trade" is valid only when no rule-valid setup exists (regime gate fails both branches,
  or stop > 0.70%). No martingale, no revenge trading. Do not modify this strategy mid-session.

## Known Limitations (revisit next session)

- a2 EMA-separation threshold (0.06%/≈40pt at 66k) and a1's 2-bar offset are first estimates —
  measure whether they admit real trends without re-opening chop.
- Entry C is brand-new and unvalidated; watch for chasing despite the pause-bar guard.
- The 0.05% EMA9-touch tolerance for Entry B is a first guess — measure whether it arms real
  pullbacks without arming noise.
- The 0.35% stop floor is fee-survival, not structural — can sit beyond the real swing; the
  reverse-cross exit is meant to cut first.
- Single timeframe; no higher-TF confirmation. 1.8R target and slope/separation thresholds
  still thin on data — v05 should finally generate the realised trades to calibrate them.

# Active Strategy (Paper) — EMA9/EMA21 Trend-Follow + Continuation/Breakout + Range-Fade (BINANCE:BTCUSDT 1m)

Version: v06 (extends v05). Two evidence-driven moves, both forced by 5 sessions of data
(2 trades ever, both losses; chop dominated 4 of 5 sessions): **(1) make the existing TREND
gate physically reachable and spike-proof** — recalibrate branch-a to the slope/separation
values 1m EMAs actually reach, and require one bar of follow-through before a branch-b breakout
can fire; **(2) add a regime-appropriate COUNTER-TREND entry (Entry D — range-fade)** for the
chop regime that has dominated the study, since v05 proved trend-breakout-in-chop is a losing
read and "fade the rejected extreme back to mid" was the profitable one. Stop band, sizing,
session window, time-stop, velocity-test mapping unchanged.
Symbol: BINANCE:BTCUSDT — Timeframe: 1m
Execution: live TradingView Paper Trading via trade_* tools.
This file is DOCUMENTATION the agent reads and acts on with its own judgment.

## What changed vs v05 (and WHY)

v05's one trade (T1, an Entry-A short on a branch-b expansion bar that broke the prior swing low)
was whipsawed back within ~5 bars and cut for −0.78R. The decisive v05 finding: **the regime gate
filters one-bar STRENGTH but not regime TYPE.** Its only ever-passing branch (branch-b expansion)
fires precisely on the violent single-bar impulses that, in a reverting tape, immediately reverse —
so it is structurally biased toward selling bottoms / buying tops in chop. Meanwhile branch-a was
**physically unreachable on 1m** (measured this study: EMA9–EMA21 separation max ≈0.03% vs the
0.06% a2 gate; 3-bar EMA21 slope ≈0.02% vs the 0.03% a1 gate) → branch-a contributed nothing and
branch-b carried the whole gate. Worst of both: it MISSED steady grinds and CAUGHT reverting spikes.
And chop has dominated 4 of 5 sessions. v06 fixes exactly these, per the documented session_05 → v06
plan:

1. **RECALIBRATE branch-a to values 1m EMAs actually reach (so branch-a can contribute).**
   - a2 (live EMA9–EMA21 separation at trigger): **0.06% → 0.03%** of price.
   - a1 (pre-pullback 3-bar EMA21 slope ending t−2): **0.03% → 0.018%** of price per 3 bars.
   WHY: the measured ceilings this study are ~0.03% separation and ~0.02% slope; the old gate was
   above the physical range so branch-a never passed. 0.018% / 0.03% sit at the observed top of the
   real-trend range while still rejecting genuinely glued-flat chop (separation ≈0, slope ≈0).

2. **ANTI-SPIKE follow-through on branch-b breakout entries (the headline trend fix).** A setup that
   qualifies ONLY via branch-b (expansion) now ALSO requires the trigger bar to be the **2nd
   consecutive close in the trade direction** — i.e. the prior closed bar ALSO closed in the trade
   direction (long: both green; short: both red). WHY: T1's exact failure and the whole reverting
   hour were LONE single-bar spikes; demanding one bar of directional follow-through means an
   isolated impulse that reverts the next bar can no longer trigger a breakout entry. (Setups that
   pass via branch-a do not need this — branch-a already encodes a sustained trend.)

3. **LOWER branch-b multiple 1.5× → 1.3× (MEDIAN anchor kept).** WHY: steady grinds printed 33–41pt
   bars while branch-b only admitted 78–91pt spikes; 1.3× of the robust median range lets genuine
   grinds participate — and the new follow-through filter (#2) prevents this from re-admitting traps.

4. **ADD Entry D — range-fade (the chop-regime entry; the regime-appropriate addition).** WHY: the
   single most repeated cross-session fact is that the tape mean-reverts (4/5 sessions); v05 showed
   every range extreme bounced and that fading them, not chasing breakouts, was the profitable read.
   Entry D is a DEFINED-RISK mean-reversion entry that is evaluated **only when the trend gate FAILS
   both branches** (explicitly the chop regime) and a clean horizontal range has formed: fade a bar
   that pokes a range extreme and CLOSES back inside with a rejection, targeting the range midpoint,
   stop just beyond the rejected extreme. Trend entries and the fade are mutually exclusive by regime
   → clean attribution of which mode traded.

5. **Everything else identical to v05:** indicator mapping + mandatory velocity test, fee-survival
   stop floor 0.35% / skip cap 0.70%, trend TP 1.8R / 0.30% floor, reverse-cross exit (trend trades),
   25-bar time-stop (trend trades), 2% risk, 10× leverage, margin-aware sizing cap (balance×9),
   session-window no-entry rule, EU number parsing, ~4s settle after study changes.

## Design intent (participation mandate)

The objective is to MAKE A PROFIT and to PARTICIPATE. Five sessions, two trades, both losses, mostly
because the system could only act in the regime (clean trend) that almost never showed up, and when
it did act it chased spikes in chop. v06 deliberately broadens participation into the regime that
actually dominates (Entry D fades chop) AND makes the trend path reachable+spike-proof, while keeping
every HARD risk limit intact (2% risk, one position, 0.70% stop cap → skip, fee-survival 0.35% floor,
no martingale, no revenge trading). Anti-chop protection for the TREND entries still lives in the
gate; the chop regime itself is now traded deliberately and with defined risk via Entry D rather than
left on the table.

## Indicators (read LIVE from TradingView — never computed)

- EMA9  = "Moving Average Exponential", length 9, source close   (fast line)
- EMA21 = "Moving Average Exponential", length 21, source close  (slow line)
- RSI14 = "Relative Strength Index", length 14                   (sanity / fade gate)

Reliability handling (two studies share the display name "Moving Average Exponential"):
- Map each EMA by its ENTITY ID + configured length via data_get_indicator (`in_0` = length:
  9 vs 21), NOT by name. data_get_study_values returns EMAs in chart_get_state order; bind
  value[i] to the entity at chart position i, then label by that entity's length.
- **Velocity cross-check (MANDATORY each session before the first trade):** read study values
  across consecutive bars spanning a DECISIVE move; the EMA that moves MORE per bar is EMA9
  (faster). Confirm it equals the entity-length mapping. The array order has flipped between
  sessions — NEVER trust a cached mapping; a large directional move is the arbiter.
- Entity IDs are session-specific — RE-DERIVE each session.
- data_get_study_values returns EU-formatted numbers ("65.818,86" = 65818.86) — parse accordingly.
- After adding/changing any study, wait ~4s before reading; values populate on a delay.
- Study values reflect the LIVE (forming) bar. For closed-bar logic, read right after a new
  bar opens (the just-closed bar's value is then ≈ fixed) and track the series across cycles
  to get "one/two/three/… bars ago".
- Do not trade on an unreadable indicator — resolve first.

## Bias / Regime

- Bullish stack: EMA9 > EMA21 ; Bearish stack: EMA9 < EMA21
- **Trend regime gate (anti-chop) — passes if EITHER branch (a) OR branch (b) holds.** Let t = the
  CLOSED trigger bar; "[t−k]" = the value k closed bars before t.
  - **(a) Established-trend branch — measured OFF the trigger bar (passes if a1 OR a2):**
    - **(a1) Pre-pullback slope:** 3-bar EMA21 slope ENDING 2 bars before the trigger.
      LONG:  (EMA21[t−2] − EMA21[t−5]) / price ≥ +0.018%.
      SHORT: (EMA21[t−2] − EMA21[t−5]) / price ≤ −0.018%.
    - **(a2) Live EMA separation:** the standing trend strength at the trigger.
      LONG:  (EMA9[t] − EMA21[t]) / price ≥ +0.03%.
      SHORT: (EMA9[t] − EMA21[t]) / price ≤ −0.03%.
  - **(b) Breakout-expansion branch — fresh impulse out of compression (ALL must hold):**
    - Range expansion: trigger-bar range (high − low) ≥ 1.3 × the **MEDIAN** range (high−low)
      of the prior 10 closed bars (raw OHLCV — median, robust to self-inflation).
    - Decisive directional close: LONG → close ≥ high − 0.33×range (top third);
      SHORT → close ≤ low + 0.33×range (bottom third).
    - **Follow-through (NEW v06): the prior closed bar [t−1] ALSO closed in the trade direction**
      (LONG → [t−1] green; SHORT → [t−1] red). Kills lone single-bar spikes.
  - If NEITHER branch holds → chop / no genuine direction → NO TREND trade (Entries A/B/C). This is
    exactly the state in which Entry D (range-fade) is evaluated instead.
  - Stop-cap note: a setup that only qualifies via (b) but whose structural stop > 0.70% of
    price is still SKIPPED by the stop cap below (too-volatile breakout = poor location).

## Entry A — Crossover (evaluated on a CLOSED 1m trigger bar)

Fires only on the bar where the cross actually occurs.

LONG — all must hold:
1. Cross up: prior closed bar EMA9 <= EMA21, trigger bar EMA9 > EMA21.
2. **Trend gate passes (branch a OR b), LONG direction** (if via branch-b only, the #2 follow-through
   condition is part of branch-b).
3. Momentum: trigger bar closes GREEN (close > open) AND close > EMA9.
4. RSI14 < 75 (skip exhaustion).

SHORT — mirror:
1. Cross down: prior bar EMA9 >= EMA21, trigger bar EMA9 < EMA21.
2. **Trend gate passes (branch a OR b), SHORT direction.**
3. Momentum: trigger bar closes RED (close < open) AND close < EMA9.
4. RSI14 > 25.

## Entry B — Continuation / Pullback to EMA9 (evaluated on a CLOSED 1m trigger bar)

For an ALREADY-established trend (no fresh cross this bar). Complements Entry A.

LONG continuation — all must hold:
1. Established bullish stack: EMA9 > EMA21 on the trigger bar AND already > EMA21 on the
   prior closed bar (NOT a just-now cross — that is Entry A's job).
2. **Trend gate passes (branch a OR b), LONG direction.**
3. Pullback occurred: within the last 3 closed bars (incl. trigger), the LOW of the trigger bar or
   one of the 2 prior bars came **within 0.05% of price of EMA9** — i.e., low <= EMA9 + 0.05%×price —
   while the trend stayed intact (no closed bar in that window CLOSED below EMA21).
4. Reclaim with momentum on the trigger bar: closes GREEN (close > open) AND close > EMA9.
5. RSI14 < 75.

SHORT continuation — mirror:
1. Established bearish stack: EMA9 < EMA21 on trigger AND prior closed bar.
2. **Trend gate passes (branch a OR b), SHORT direction.**
3. Pullback: within the last 3 closed bars a HIGH came within 0.05% of price of EMA9
   (high >= EMA9 − 0.05%×price); no closed bar CLOSED above EMA21.
4. Reclaim: trigger bar closes RED (close < open) AND close < EMA9.
5. RSI14 > 25.

One entry per pullback: after a continuation trade exits, require a FRESH pullback before another
Entry-B trade in the same trend. Do not stack into the same pullback.

## Entry C — No-retrace continuation / flag-break (evaluated on a CLOSED 1m trigger bar)

For a gate-confirmed established trend that does NOT retrace to EMA9. Joins on a break of the prior
bar's extreme out of a brief pause — a flag-break, never a vertical chase.

LONG — all must hold:
1. Established bullish stack: EMA9 > EMA21 on the trigger bar AND prior closed bar (not a fresh
   cross). Price trading ABOVE EMA9 region (Entry B handles the dip-to-EMA9 path; A > B > C priority
   handles dedupe).
2. **Trend gate passes (branch a OR b), LONG direction.**
3. Flag-break: trigger bar CLOSE > the HIGH of the prior closed bar.
4. Pause-before-break (anti-chase): at least ONE of the 2 prior closed bars was a PAUSE — its range
   <= the MEDIAN range of the prior 10 closed bars, OR it closed against the trend (red, for a long).
5. Momentum: trigger closes GREEN (close > open) AND close > EMA9.
6. RSI14 < 75 (skip exhaustion).

SHORT — mirror (stack bearish both bars; close < prior bar LOW; a pause bar in the prior 2;
close RED and < EMA9; RSI14 > 25).

One entry per leg: after an Entry-C trade exits, require an intervening PAUSE bar or a pullback
toward EMA9 (a fresh flag) before another Entry-C in the same trend. Do not pyramid a vertical move.

## Entry D — Range-fade / mean-reversion (evaluated on a CLOSED 1m trigger bar)  [NEW v06]

The chop-regime entry. Evaluated **ONLY when the trend gate FAILS BOTH branches** (a AND b) — i.e.
there is no genuine trend — so it never fights a confirmed trend. Defined risk; fades a rejected
range extreme back toward the range midpoint.

Range definition (computed each cycle from raw OHLCV, last 15 CLOSED bars before & incl. trigger):
- range_high = max(high) over the window; range_low = min(low); range_mid = (range_high+range_low)/2;
  range_width = range_high − range_low.
- **Range validity:** require 0.15% ≤ range_width/price ≤ 0.55% (a real but non-explosive range;
  too tight = no fee-adjusted edge, too wide = a trend/expansion, not a range).
- **Flatness confirm:** |EMA9 − EMA21| ≤ 0.05% of price (EMAs glued — corroborates "no trend",
  consistent with the trend gate having failed).

FADE SHORT — all must hold (rejection at the top of the range):
1. Trend gate FAILED both branches (no trend) AND range valid AND flatness confirm holds.
2. Rejection bar: trigger bar HIGH ≥ range_high − 0.05%×price (poked / tagged the top) BUT the bar
   CLOSED BACK INSIDE the range (close < range_high) in its LOWER portion: close ≤ high − 0.5×bar_range.
3. close < open (red rejection).
4. RSI14 ≥ 55 (upper half — room to fall; do NOT fade a top when already oversold).
5. **Fee-adjusted reward check:** distance entry→range_mid ≥ 1.0 × clamped stop_distance (≥1R gross
   to the mid). If the range is too tight to give ≥1R after the 0.35% stop floor → SKIP.

FADE LONG — mirror (rejection at the bottom of the range):
1. Same regime/range/flatness gates.
2. Trigger bar LOW ≤ range_low + 0.05%×price BUT CLOSED back inside (close > range_low) in its UPPER
   portion: close ≥ low + 0.5×bar_range.
3. close > open (green rejection).
4. RSI14 ≤ 45 (lower half — room to rise).
5. Fee-adjusted reward check: distance range_mid→entry ≥ 1.0 × clamped stop_distance, else SKIP.

Entry D stop / target:
- **Target (TP) = range_mid** (mean reversion to the middle). Sent as the broker take-profit bracket.
- **Stop (SL):** SHORT → just beyond the rejected high: stop = max(trigger high, range_high) + 0.02%
  buffer. LONG → min(trigger low, range_low) − 0.02% buffer. Then apply the SAME clamps as trend
  trades: stop_distance floor 0.35% of price; if raw stop_distance > 0.70% → SKIP.
- Sizing identical to trend trades (2% risk / clamped stop_distance, margin-aware cap).

Entry D management (reverse-cross does NOT apply — counter-trend):
- Broker TP (range_mid) and broker SL (beyond extreme) are the primary exits.
- **Range-break invalidation (agent-managed):** if, while the fade is open, a 1m bar CLOSES beyond
  the faded extreme (SHORT: close > range_high; LONG: close < range_low), the range thesis is broken —
  close at market immediately (don't wait for the wider SL), then poll until flat.
- **Fade time-stop = 12 completed 1m bars** (mean reversion should be quick; a fade that hasn't
  reverted toward mid in 12 bars is failing) — close at market, then poll until flat. (Shorter than
  the 25-bar trend time-stop by design.)

One fade per extreme: after an Entry-D trade exits, require price to trade back to the OPPOSITE half
of the range (through range_mid) before fading the same extreme again. Do not re-fade a level that is
repeatedly being pressed (that is an incipient breakout).

## Entry priority / dedupe

Each closed bar: FIRST evaluate the trend gate.
- If the trend gate PASSES → evaluate trend entries in order, take the FIRST that fires:
  **Entry A (fresh cross) → Entry B (pullback reclaim) → Entry C (flag-break).** Entry D is NOT
  evaluated.
- If the trend gate FAILS both branches → evaluate **Entry D (range-fade)**.
Never two entries on one bar; max one open position.

## Order placement

Entry = MARKET order placed the moment the trigger confirms (fills ≈ trigger close). SL/TP attached
as brackets on the same trade_place call. Recorded entry price is the ACTUAL fill read back from
trade_status.

## Stop-Loss (volatility-relative, structural; FEE-SURVIVAL FLOOR) — trend entries A/B/C

- Raw structural stop:
  - Long: stop = min(low of trigger bar and the 2 prior bars) − buffer
  - Short: stop = max(high of trigger bar and the 2 prior bars) + buffer
  - buffer = 0.02% of price
- stop_distance = |entry − raw stop|, then clamp by percent-of-price:
  - **Floor: stop_distance >= 0.35% of price** (fee-survival; widen to the floor if tighter).
  - **Cap: if raw stop_distance > 0.70% of price, SKIP the setup** (too volatile / poor location).
(Entry D uses its own structural stop beyond the rejected extreme, then the SAME 0.35% floor / 0.70%
cap clamps.)

## Take-Profit (fee-aware)

- Trend entries A/B/C: TP = entry +/- 1.8 * clamped stop_distance. Floor: TP distance >= 0.30%.
- Entry D: TP = range_mid (see Entry D).

## Reverse-Cross Exit (agent-managed — the primary cut for TREND trades)

- If, while a TREND position (A/B/C) is open, the EMAs cross back against the position on a CLOSED bar
  (long open & EMA9 crosses below EMA21; short open & EMA9 crosses above EMA21), close at market with
  trade_close, then poll trade_status until flat. With the wide stop floor the reverse-cross usually
  triggers BEFORE the stop. Does NOT apply to Entry D (counter-trend — uses range-break invalidation).

## Time-Stop

- Trend entries A/B/C: **25 completed 1m bars** after entry.
- Entry D (fade): **12 completed 1m bars** after entry.
- If neither bracket nor the relevant agent-exit has closed by then, close at market (trade_close),
  then poll until flat.

## Session-window rule

- Do NOT place a NEW entry once fewer than 2 full 1m bars of runtime remain — i.e., no new entry on
  the bar at/after anchor+3480 (the 09:58 bar) through session end. Managing an already-open position
  continues normally (brackets, reverse-cross / range-break, time-stop, session-end flatten apply).

## Position Sizing (margin-aware cap)

- risk_usd = 2% * current balance (from trade_status)
- stop_distance = clamped |entry − stop| in USD per 1 BTC (floor 0.35%)
- size_btc = risk_usd / stop_distance
- notional = size_btc * entry
- **Leverage cap: notional <= (balance − margin_buffer) * leverage**, margin_buffer = 10% of balance,
  leverage = 10 → max notional = balance × 9. If exceeded, reduce size_btc to the cap (realized risk
  then < 2%, acceptable).
- Round size_btc to 5 decimals.

## Execution & Recording (FIXED by protocol)

- Entry/exit/PnL read from trade_status (broker = source of truth); PnL is NET of fees.
- SL/TP sent as brackets on the trade_place call; broker manages them.
- Reverse-cross, range-break, and time-stop exits are the agent's responsibility (trade_close).
- After place/close/flatten, poll trade_status until the expected state is reached.

## Risk / Conduct

- Max one open position. Risk always 2% of current balance — never increased after a loss.
- "No trade" is valid only when no rule-valid setup exists (trend gate fails AND no valid Entry-D
  fade, or stop > 0.70%). No martingale, no revenge trading. Do not modify this strategy mid-session.

## Known Limitations (revisit next session)

- Entry D is brand-new and unvalidated; its range window (15 bars), validity band (0.15–0.55%),
  flatness threshold (0.05%), RSI gates (55/45), 1R-to-mid reward check, and 12-bar time-stop are all
  first estimates — measure whether fades trigger on real rejections without catching breakouts.
- Recalibrated branch-a (a1 0.018% / a2 0.03%) sits at the observed 1m ceiling — watch whether it now
  admits chop (false trend) rather than only real trends.
- The branch-b follow-through filter may delay/miss the fastest single-bar breakouts; acceptable given
  the spike-trap evidence, but monitor.
- Trend entries B and C still have NO realised data after 5 sessions.
- Single timeframe; no higher-TF confirmation. 1.8R trend target and all thresholds still thin on data.

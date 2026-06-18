# Active Strategy (Paper) — EMA9/EMA21 Trend-Follow + Continuation/Breakout + Range-Fade (BINANCE:BTCUSDT 1m)

Version: v07 (extends v06). The study now has **6 sessions / 4 trades, ALL losses**, and a
single dominant fact: **this 1m BTC tape mean-reverts (≈6/6 sessions); breakout-chasing loses
and fading rejected extremes is the read that keeps working.** v07 makes three evidence-forced
moves: **(1) PROMOTE + actually arm Entry D (range-fade) as the PRIMARY chop tool** — v06's fade
never armed because its gates were too strict; loosen them so real rejections trigger without
catching breakouts; **(2) add an ANTI-EXHAUSTION / LOCATION gate to the branch-b breakout trend
entries** — both session_06 shorts and the session_05 short shorted INTO the lows at stretched RSI
and were reverted; require breaks to have ROOM to run; **(3) directly attack FEE DRAG** — raise the
stop floor to 0.40% (lowers fee-in-R) and add absolute TP-distance floors so a win clearly clears
the ~0.15% round-trip. Plus a formalized fill-based bracket rule and a small Entry-A fresh-cross fix.
All HARD risk limits unchanged.
Symbol: BINANCE:BTCUSDT — Timeframe: 1m
Execution: live TradingView Paper Trading via trade_* tools.
This file is DOCUMENTATION the agent reads and acts on with its own judgment.

## What changed vs v06 (and WHY)

v06's recalibrated gate finally produced trades (2 shorts) — both **directionally right on entry,
both losses** to relentless mean-reversion. T1 (Entry C, −0.49R) broke 65556 to new lows on a 138pt
expansion bar, then the breakdown stalled into dead chop, retraced to entry and ground to the 25-bar
time-stop ~flat on price where **round-trip fees (~$8.6) dominated**. T2 (Entry B short, −0.89R)
ran to +$12.80 then fully reversed back above entry and was cut on the reverse-cross. Both shorted
into the session lows; every down-leg was bought back. **The diagnosis has shifted: it is no longer
"the gate won't let me trade" (fixed in v06) but "the gate lets me trade impulses that revert, and
fees punish the trades that go nowhere."** Entry D (the regime-appropriate fade) **never armed** —
chop stayed mid-range. v07 attacks exactly these, per the documented session_06 → v07 plan:

1. **PROMOTE + ARM Entry D — range-fade is now the PRIMARY chop tool (HEADLINE).** Chop has
   dominated ~6/6 sessions and v05/v06 both showed fading the rejected extreme back to mid was the
   profitable read, yet v06's fade never triggered. Loosen the gates so genuine rejections arm it,
   without catching breakouts:
   - Range-validity band: **0.15–0.55% → 0.12–0.60%** of price (admit slightly tighter / wider
     real ranges; many study ranges sat ~0.2–0.4%).
   - Flatness confirm: **|EMA9−EMA21| ≤ 0.05% → ≤ 0.06%** of price.
   - RSI room gate: **≥55 / ≤45 → ≥52 / ≤48** (a range top often only reaches RSI ~55–62; the old
     55 gate was likely blocking real rejections).
   - Rejection close-portion: **lower/upper half (0.5×range) → 0.45×range** (close in the lower/upper
     55% of the bar still counts as a rejection wick).
   - Keep the ≥1R-to-mid reward check AND add an absolute TP floor (see #3). Poke tolerance, 15-bar
     window, 12-bar fade time-stop, range-break invalidation, one-fade-per-extreme all unchanged.

2. **ANTI-EXHAUSTION / LOCATION gate on branch-b breakout trend entries (HEADLINE).** Both
   session_06 shorts (and session_05's) fired on breaks INTO the lows at stretched RSI and reverted.
   A breakout entry must have ROOM to run, not be selling an exhausted flush / buying a blow-off top:
   - A trend entry (A/B/C) that qualifies **via branch-b (expansion)** now requires the trigger-bar
     **RSI14 to leave room in the trade direction: SHORT → RSI14 ≥ 35 ; LONG → RSI14 ≤ 65.** (This is
     stricter than the generic 25/75 exhaustion gate and applies specifically to fresh breakouts,
     which are the ones that overshoot.) An impulse that has already driven RSI < 35 (or > 65) is
     treated as exhausted into support/resistance and SKIPPED.
   - WHY: directly removes v06/v05's exact failure mode — "shorted the bottom / would buy the top."
     Branch-a (established-trend) entries are exempt: a sustained grind legitimately runs RSI
     to an extreme and is the trend, not a flush.

3. **DIRECTLY ATTACK FEE DRAG (HEADLINE).** Fee-in-R = round-trip-fee% ÷ stop% and is independent
   of leverage/balance — the only levers are stop distance and the win's R. T1 died because price
   went nowhere and ~0.15% round-trip fees turned a breakeven-on-price exit into ≈−0.5R.
   - **Raise the fee-survival stop floor 0.35% → 0.40%** → fee-in-R drops ≈0.43R → ≈0.375R.
   - **Absolute TP-distance floors (a win must clearly clear the round trip):** trend entries A/B/C
     TP distance **≥ 0.50% of price** (≈ 3.3× round trip; 1.8×0.40% = 0.72% already satisfies this);
     Entry D TP (range_mid) distance **≥ 0.30% of price** (≈ 2× round trip) — if the range is too
     tight to give that, SKIP. The skip-cap stays 0.70%.

4. **Compute SL / size / brackets off the ACTUAL FILL from trade_status (formalized rule).** v06's
   T2 bug: SL was first computed off the intended entry, not the (lower) actual fill, briefly
   implying 2.5% risk. RULE: place the market order, poll trade_status for the real fill, compute
   the structural stop / TP / size from THAT fill, and if the fill slipped enough to move risk
   materially (> ~0.1R) re-place the brackets to the fill-based levels. Never leave a bracket that
   implies > 2% risk.

5. **Entry A fresh-cross: read branch-b expansion on the trigger bar OR the bar immediately before
   the cross.** v06 vetoed a valid fresh cross because the expansion impulse printed one bar earlier.
   For Entry A only, branch-b's "range expansion + decisive close + follow-through" may be satisfied
   by the trigger bar **or** by bar [t−1] (the impulse that produced the cross). Branch-a unchanged.

6. **Everything else identical to v06:** recalibrated branch-a (a1 0.018% / a2 0.03%), branch-b
   follow-through (2nd consecutive same-direction close), branch-b 1.3× MEDIAN multiple, Entry A/B/C
   structure, trend TP 1.8R, reverse-cross exit (trend trades), 25-bar trend / 12-bar fade time-stop,
   2% risk, 10× leverage, margin-aware sizing cap (balance×9), session-window no-entry rule, EU number
   parsing, mandatory velocity-test indicator mapping, ~4s settle after study changes.

## Design intent (participation mandate)

The objective is to MAKE A PROFIT and to PARTICIPATE. Six sessions, four trades, all losses — the
system has been acting mainly in the regime (impulsive breakouts) that this tape punishes, while the
regime that dominates (mean-reverting chop) has been traded ZERO times because the fade never armed.
v07 deliberately shifts the weight onto the fade (Entry D) — the higher-expectancy read in this tape —
arms it, protects the trend breakouts against the reversion failure mode, and cuts fee drag, while
keeping every HARD risk limit intact (2% risk, one position, 0.70% stop cap → skip, fee-survival
0.40% floor, no martingale, no revenge trading).

## Indicators (read LIVE from TradingView — never computed)

- EMA9  = "Moving Average Exponential", length 9, source close   (fast line)
- EMA21 = "Moving Average Exponential", length 21, source close  (slow line)
- RSI14 = "Relative Strength Index", length 14                   (sanity / fade / room gate)

Reliability handling (two studies share the display name "Moving Average Exponential"):
- Map each EMA by its ENTITY ID + configured length via data_get_indicator (`in_0` = length:
  9 vs 21), NOT by name. data_get_study_values array order has FLIPPED between sessions — bind by
  the velocity test, never by cached position.
- **Velocity cross-check (MANDATORY each session before the first trade):** read study values
  across consecutive bars spanning a DECISIVE move; the EMA that moves MORE per bar (and sits nearer
  recent price) is EMA9 (faster). Confirm against the entity-length mapping. A large directional
  move is the arbiter.
- Entity IDs are session-specific — RE-DERIVE each session.
- data_get_study_values returns EU-formatted numbers ("65.818,86" = 65818.86) — parse accordingly.
- After adding/changing any study, wait ~4s before reading; values populate on a delay.
- Study values reflect the LIVE (forming) bar. For closed-bar logic, read right after a new bar
  opens (the just-closed bar's value is then ≈ fixed) and track the series across cycles to get
  "one/two/three/… bars ago".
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
    - Follow-through: the prior closed bar [t−1] ALSO closed in the trade direction
      (LONG → [t−1] green; SHORT → [t−1] red). Kills lone single-bar spikes.
    - **Anti-exhaustion / location (NEW v07): RSI14 must have ROOM — SHORT → RSI14 ≥ 35 ;
      LONG → RSI14 ≤ 65.** A break that has already pushed RSI past these is exhausted into
      support/resistance → SKIP. (Applies to branch-b-qualified entries; branch-a exempt.)
    - (Entry A only) the expansion + decisive close + follow-through may be read on the trigger bar
      OR on bar [t−1] (the impulse that produced the cross).
  - If NEITHER branch holds → chop / no genuine direction → NO TREND trade (Entries A/B/C). This is
    exactly the state in which Entry D (range-fade) is evaluated instead.
  - Stop-cap note: a setup that only qualifies via (b) but whose structural stop > 0.70% of price is
    still SKIPPED by the stop cap below (too-volatile breakout = poor location).

## Entry A — Crossover (evaluated on a CLOSED 1m trigger bar)

Fires only on the bar where the cross actually occurs.

LONG — all must hold:
1. Cross up: prior closed bar EMA9 <= EMA21, trigger bar EMA9 > EMA21.
2. Trend gate passes (branch a OR b), LONG direction (branch-b incl. its follow-through +
   anti-exhaustion room gate; for Entry A the branch-b read may use bar [t−1], see Bias/Regime).
3. Momentum: trigger bar closes GREEN (close > open) AND close > EMA9.
4. RSI14 < 75 (skip exhaustion).

SHORT — mirror:
1. Cross down: prior bar EMA9 >= EMA21, trigger bar EMA9 < EMA21.
2. Trend gate passes (branch a OR b), SHORT direction.
3. Momentum: trigger bar closes RED (close < open) AND close < EMA9.
4. RSI14 > 25.

## Entry B — Continuation / Pullback to EMA9 (evaluated on a CLOSED 1m trigger bar)

For an ALREADY-established trend (no fresh cross this bar). Complements Entry A.

LONG continuation — all must hold:
1. Established bullish stack: EMA9 > EMA21 on the trigger bar AND already > EMA21 on the prior
   closed bar (NOT a just-now cross — that is Entry A's job).
2. Trend gate passes (branch a OR b), LONG direction (branch-b incl. anti-exhaustion room gate).
3. Pullback occurred: within the last 3 closed bars (incl. trigger), the LOW of the trigger bar or
   one of the 2 prior bars came **within 0.05% of price of EMA9** — i.e., low <= EMA9 + 0.05%×price —
   while the trend stayed intact (no closed bar in that window CLOSED below EMA21).
4. Reclaim with momentum on the trigger bar: closes GREEN (close > open) AND close > EMA9.
5. RSI14 < 75.

SHORT continuation — mirror:
1. Established bearish stack: EMA9 < EMA21 on trigger AND prior closed bar.
2. Trend gate passes (branch a OR b), SHORT direction.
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
2. Trend gate passes (branch a OR b), LONG direction (branch-b incl. anti-exhaustion room gate).
3. Flag-break: trigger bar CLOSE > the HIGH of the prior closed bar.
4. Pause-before-break (anti-chase): at least ONE of the 2 prior closed bars was a PAUSE — its range
   <= the MEDIAN range of the prior 10 closed bars, OR it closed against the trend (red, for a long).
5. Momentum: trigger closes GREEN (close > open) AND close > EMA9.
6. RSI14 < 75 (skip exhaustion).

SHORT — mirror (stack bearish both bars; close < prior bar LOW; a pause bar in the prior 2;
close RED and < EMA9; RSI14 > 25).

One entry per leg: after an Entry-C trade exits, require an intervening PAUSE bar or a pullback
toward EMA9 (a fresh flag) before another Entry-C in the same trend. Do not pyramid a vertical move.

## Entry D — Range-fade / mean-reversion (evaluated on a CLOSED 1m trigger bar)  [PRIMARY chop tool, loosened v07]

The chop-regime entry, and now the PRIMARY tool given chop dominates this tape. Evaluated **ONLY when
the trend gate FAILS BOTH branches** (a AND b) — no genuine trend — so it never fights a confirmed
trend. Defined risk; fades a rejected range extreme back toward the range midpoint.

Range definition (computed each cycle from raw OHLCV, last 15 CLOSED bars before & incl. trigger):
- range_high = max(high) over the window; range_low = min(low); range_mid = (range_high+range_low)/2;
  range_width = range_high − range_low.
- **Range validity:** require **0.12% ≤ range_width/price ≤ 0.60%** (real but non-explosive range).
- **Flatness confirm:** **|EMA9 − EMA21| ≤ 0.06% of price** (EMAs glued — corroborates "no trend").

FADE SHORT — all must hold (rejection at the top of the range):
1. Trend gate FAILED both branches AND range valid AND flatness confirm holds.
2. Rejection bar: trigger bar HIGH ≥ range_high − 0.05%×price (poked / tagged the top) BUT the bar
   CLOSED BACK INSIDE the range (close < range_high) in its LOWER portion: **close ≤ high − 0.45×bar_range**.
3. close < open (red rejection).
4. **RSI14 ≥ 52** (upper half — room to fall; do NOT fade a top when already oversold).
5. **Fee-adjusted reward check:** distance entry→range_mid ≥ 1.0 × clamped stop_distance (≥1R gross
   to the mid) **AND ≥ 0.30% of price** (absolute fee floor). If the range is too tight for both → SKIP.

FADE LONG — mirror (rejection at the bottom of the range):
1. Same regime/range/flatness gates.
2. Trigger bar LOW ≤ range_low + 0.05%×price BUT CLOSED back inside (close > range_low) in its UPPER
   portion: **close ≥ low + 0.45×bar_range**.
3. close > open (green rejection).
4. **RSI14 ≤ 48** (lower half — room to rise).
5. Fee-adjusted reward check: distance range_mid→entry ≥ 1.0 × clamped stop_distance AND ≥ 0.30% of
   price, else SKIP.

Entry D stop / target:
- **Target (TP) = range_mid** (mean reversion to the middle). Sent as the broker take-profit bracket.
- **Stop (SL):** SHORT → just beyond the rejected high: stop = max(trigger high, range_high) + 0.02%
  buffer. LONG → min(trigger low, range_low) − 0.02% buffer. Then apply the SAME clamps as trend
  trades: stop_distance floor **0.40%** of price; if raw stop_distance > 0.70% → SKIP.
- Sizing identical to trend trades (2% risk / clamped stop_distance, margin-aware cap).

Entry D management (reverse-cross does NOT apply — counter-trend):
- Broker TP (range_mid) and broker SL (beyond extreme) are the primary exits.
- **Range-break invalidation (agent-managed):** if, while the fade is open, a 1m bar CLOSES beyond
  the faded extreme (SHORT: close > range_high; LONG: close < range_low), the range thesis is broken —
  close at market immediately (don't wait for the wider SL), then poll until flat.
- **Fade time-stop = 12 completed 1m bars** — close at market, then poll until flat.

One fade per extreme: after an Entry-D trade exits, require price to trade back to the OPPOSITE half
of the range (through range_mid) before fading the same extreme again. Do not re-fade a level that is
repeatedly being pressed (that is an incipient breakout).

## Entry priority / dedupe

Each closed bar: FIRST evaluate the trend gate.
- If the trend gate PASSES → evaluate trend entries in order, take the FIRST that fires:
  **Entry A (fresh cross) → Entry B (pullback reclaim) → Entry C (flag-break).** Entry D is NOT
  evaluated.
- If the trend gate FAILS both branches → evaluate **Entry D (range-fade)** — the primary chop tool.
Never two entries on one bar; max one open position.

## Order placement

Entry = MARKET order placed the moment the trigger confirms (fills ≈ trigger close). SL/TP attached
as brackets on the same trade_place call. **Recorded entry price + all bracket/size math use the
ACTUAL fill read back from trade_status; if the fill slips materially, re-place the brackets off the
fill (see "What changed" #4).**

## Stop-Loss (volatility-relative, structural; FEE-SURVIVAL FLOOR) — trend entries A/B/C

- Raw structural stop:
  - Long: stop = min(low of trigger bar and the 2 prior bars) − buffer
  - Short: stop = max(high of trigger bar and the 2 prior bars) + buffer
  - buffer = 0.02% of price
- stop_distance = |entry − raw stop|, then clamp by percent-of-price:
  - **Floor: stop_distance >= 0.40% of price** (fee-survival; widen to the floor if tighter).
  - **Cap: if raw stop_distance > 0.70% of price, SKIP the setup** (too volatile / poor location).
(Entry D uses its own structural stop beyond the rejected extreme, then the SAME 0.40% floor / 0.70%
cap clamps.)

## Take-Profit (fee-aware)

- Trend entries A/B/C: TP = entry +/- 1.8 * clamped stop_distance. **Floor: TP distance >= 0.50%.**
- Entry D: TP = range_mid, with TP distance ≥ 0.30% of price (else SKIP; see Entry D).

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
- stop_distance = clamped |entry − stop| in USD per 1 BTC (floor 0.40%)
- size_btc = risk_usd / stop_distance
- notional = size_btc * entry
- **Leverage cap: notional <= (balance − margin_buffer) * leverage**, margin_buffer = 10% of balance,
  leverage = 10 → max notional = balance × 9. If exceeded, reduce size_btc to the cap (realized risk
  then < 2%, acceptable).
- Round size_btc to 5 decimals.

## Execution & Recording (FIXED by protocol)

- Entry/exit/PnL read from trade_status (broker = source of truth); PnL is NET of fees.
- SL/TP sent as brackets on the trade_place call; broker manages them; brackets computed off the
  actual fill (re-placed if the fill slips).
- Reverse-cross, range-break, and time-stop exits are the agent's responsibility (trade_close).
- After place/close/flatten, poll trade_status until the expected state is reached.

## Risk / Conduct

- Max one open position. Risk always 2% of current balance — never increased after a loss.
- "No trade" is valid only when no rule-valid setup exists (trend gate fails AND no valid Entry-D
  fade, or stop > 0.70%, or fee floors unmet). No martingale, no revenge trading. Do not modify this
  strategy mid-session.

## Known Limitations (revisit next session)

- Entry D is now PRIMARY but still UNVALIDATED (never armed in v06). Its loosened gates (0.12–0.60%
  width, 0.06% flatness, 52/48 RSI, 0.45 close-portion) are first estimates — measure whether fades
  trigger on real rejections without catching breakouts, and whether the ≥0.30% TP floor leaves
  enough setups.
- The branch-b anti-exhaustion gate (RSI 35/65) is new — watch that it doesn't veto every legitimate
  breakout (a real trend can run RSI to an extreme); branch-a is the exempt path for those.
- 0.40% stop floor cuts fee-in-R but widens stops → smaller size; watch net effect on participation.
- Trend entries B and C still have essentially no winning realised data after 6 sessions.
- Single timeframe; no higher-TF confirmation. 1.8R trend target and all thresholds still thin on data.
</content>
</invoke>

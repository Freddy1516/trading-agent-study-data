# Active Strategy (Paper) — EMA9/EMA21 Trend-Follow + Continuation/Breakout + Range-Fade (BINANCE:BTCUSDT 1m)

Version: v08 (extends v07). The study now has **7 sessions / 6 trades** and a single landmark
result: **session_07 (v07) was the FIRST profitable session in study history (+0.73%, 1 win / 1
loss)**. v07's headline anti-exhaustion gate worked — it refused a parabolic spike-top and instead
took a clean Entry-B pullback reclaim (T1, +0.60R, the study's first winning trade). The dominant
tape fact is unchanged: **this 1m BTC tape mean-reverts; breakout-chasing and spike-buying lose,
pullback-continuation and fading rejected extremes are the reads that work.** v08 keeps everything
that produced the first win and makes four evidence-forced moves taken straight from the session_07
→ v08 plan: **(1) ADD A RUNNER-CAPTURE EXIT** — T1's flat 25-bar time-stop capped a still-trending
winner at +0.60R and gave back ~$8 from a ~+1R peak while price ran further; lock breakeven+ at +1R
and trail under/over EMA9 thereafter. **(2) ANTI-EXTENSION / EXHAUSTION FILTER ON ENTRY B/C** — skip
a continuation when price is stretched > ~0.35% from EMA21 or RSI has rolled off a recent >80 / <20
extreme (would have screened the marginal, fee-losing T2). **(3) FEE-SURVIVAL PROGRESS CUT** — cut a
trend trade that has not reached +0.5R within 10 bars, before fees dominate a stalled trade.
**(4) PRE-STAGE ORDER PARAMS** to cut entry latency (both v07 fills slipped from deliberation delay).
All HARD risk limits unchanged.
Symbol: BINANCE:BTCUSDT — Timeframe: 1m
Execution: live TradingView Paper Trading via trade_* tools.
This file is DOCUMENTATION the agent reads and acts on with its own judgment.

## What changed vs v07 (and WHY)

v07 delivered the study's first profitable session (+0.73%). T1 (Entry B long, +0.60R) proved the
core engine — the anti-exhaustion gate refused the 09:15 +170pt parabolic spike-top, and the system
waited for the proper pullback-to-EMA9 reclaim at 09:19. But T1 peaked near **+1.0R (~+$19.8)**, never
tagged its 1.8R TP, and the **flat 25-bar time-stop exited it at only +0.60R (+$12.03)** — it gave
back ~$8 from the peak and price ran another ~+$15 after the exit. T2 was a second, rule-valid Entry B
at 09:52 into an already-EXTENDED / fading move (RSI rolled 82→65); the trend went flat, the trade
chopped around entry, and ~$7.6 round-trip fees turned a flat-on-price exit into **−0.23R (−$4.73)**.
v08 attacks exactly these two give-backs, per the documented session_07 → v08 plan:

1. **ADD A RUNNER-CAPTURE EXIT for trend trades A/B/C (HEADLINE).** Replace the role of the flat
   25-bar time-stop on *winning* trends with active profit-protection so a runner is not handed back:
   - **Breakeven+ lock at +1R:** the moment unrealized P&L reaches **+1.0R** (price has moved 1×
     the initial clamped stop_distance in favor — read from trade_status / price), move the broker
     SL to **breakeven + a fee buffer** = entry ± 0.05%×price in the trade direction (LONG → entry +
     0.05%; SHORT → entry − 0.05%). A subsequently stopped runner is then ~flat-to-slightly-green,
     never a loss. Re-place the SL bracket to this level; never loosen it.
   - **Trail beyond EMA9 after the lock is active:** on each subsequent CLOSED bar, trail the stop to
     just past EMA9 in the favorable direction — LONG → stop = EMA9 − 0.05%×price; SHORT → stop =
     EMA9 + 0.05%×price — but ONLY ever tighten (move the stop the favorable way); never widen it.
     This lets the confirmed trend run while protecting the gain. Re-place the broker SL each time it
     tightens by a material amount (> ~0.05% of price).
   - **Keep the 1.8R broker TP** as the hard target. The trail's job is to capture the T1 case (peaks
     ~+1R then stalls/fades short of TP), converting "gave back to +0.6R" into a protected ~+1R+ exit.
   - The flat 25-bar time-stop (below) is retained ONLY as a backstop for a position that never
     reaches +1R and is not yet trailing.

2. **ANTI-EXTENSION / EXHAUSTION FILTER on Entry B and Entry C (HEADLINE).** A continuation entry is
   SKIPPED when the move is already stretched / fading — directly screens v07's marginal T2:
   - **Extension gate:** if |trigger close − EMA21| / price > **0.35%**, the move is over-extended
     from its mean → SKIP the B/C entry (chase risk; pullback hasn't reset).
   - **RSI roll-off gate:** LONG B/C → SKIP if RSI14 printed a peak **> 80** within the last 5 closed
     bars AND has since rolled down (current RSI ≥ ~5 below that peak) — the momentum leg is
     exhausting. SHORT B/C → mirror with a **< 20** trough that has rolled up. (Entry A fresh crosses
     and Entry D fades are exempt — this targets continuation entries into a tiring trend.)
   - WHY: T2 entered a fading continuation (RSI rolled 82→65, trend went flat) and bled fees; both
     gates would have vetoed it.

3. **FEE-SURVIVAL PROGRESS CUT (tighter early time-stop on trend trades).** Count completed 1m bars
   since entry. If by **bar 10** the trade has NOT reached **+0.5R** of unrealized gain (and the
   breakeven+/trail from #1 is therefore not active), CLOSE at market — a stalled trade only bleeds
   the ~0.15% round-trip fee from here. This is tighter than, and fires before, the 25-bar backstop.
   WHY: T2 (and session_06's T1) died as flat-on-price trades the fees turned negative; cut them
   sooner. Entry D keeps its own 12-bar fade time-stop unchanged.

4. **PRE-STAGE ORDER PARAMS (latency fix, process rule).** Before each trigger evaluation, pre-compute
   the prospective direction / entry≈trigger-close / structural stop / clamped stop_distance / TP /
   size off the forming setup, so the instant the trigger confirms on the closed bar, trade_place
   fires immediately. Both v07 fills slipped up ~from a 2–3 min deliberation + feed-freeze delay;
   pre-staging removes most of that. (Recorded entry still uses the ACTUAL fill from trade_status.)

5. **Everything else identical to v07.** Anti-exhaustion branch-b gate (RSI 35/65) — KEEP, it enabled
   the first win. Entry B pullback-reclaim (the profit engine) — KEEP. Fee-survival 0.40% stop floor,
   absolute TP floors (trend ≥0.50%, Entry D ≥0.30%), 0.70% skip cap — KEEP. Fill-based bracket
   sizing + re-placement on slip — KEEP. Entry A/C structure, Entry D (range-fade, still the PRIMARY
   chop tool, gates unchanged), branch-a (a1 0.018% / a2 0.03%), branch-b follow-through + 1.3× MEDIAN
   multiple, trend TP 1.8R, reverse-cross exit, 25-bar trend backstop / 12-bar fade time-stop, 2%
   risk, 10× leverage, margin-aware sizing (balance×9), session-window rule, EU number parsing,
   mandatory velocity-test indicator mapping, ~4s settle after study changes — ALL KEEP.

## Design intent (participation mandate)

The objective is to MAKE A PROFIT and to PARTICIPATE. v07 broke the all-loss streak (+0.73%) by
refusing exhausted breakouts and taking the pullback-continuation read. v08's job is to make the
WINNERS bigger and the dead trades cheaper: capture the runner that v07 handed back, and stop
entering / quickly cut the stalled continuation that fees punish — while keeping every HARD risk
limit intact (2% risk, one position, 0.70% stop cap → skip, fee-survival 0.40% floor, no martingale,
no revenge trading). +5% net is the target; bank/press after that is judgment.

## Indicators (read LIVE from TradingView — never computed)

- EMA9  = "Moving Average Exponential", length 9, source close   (fast line)
- EMA21 = "Moving Average Exponential", length 21, source close  (slow line)
- RSI14 = "Relative Strength Index", length 14                   (sanity / fade / room / roll-off gate)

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
    - **Anti-exhaustion / location: RSI14 must have ROOM — SHORT → RSI14 ≥ 35 ; LONG → RSI14 ≤ 65.**
      A break that has already pushed RSI past these is exhausted into support/resistance → SKIP.
      (Applies to branch-b-qualified entries; branch-a exempt.)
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

For an ALREADY-established trend (no fresh cross this bar). Complements Entry A. **The v07 profit
engine — KEEP — now with the v08 anti-extension / exhaustion filter (step 6).**

LONG continuation — all must hold:
1. Established bullish stack: EMA9 > EMA21 on the trigger bar AND already > EMA21 on the prior
   closed bar (NOT a just-now cross — that is Entry A's job).
2. Trend gate passes (branch a OR b), LONG direction (branch-b incl. anti-exhaustion room gate).
3. Pullback occurred: within the last 3 closed bars (incl. trigger), the LOW of the trigger bar or
   one of the 2 prior bars came **within 0.05% of price of EMA9** — i.e., low <= EMA9 + 0.05%×price —
   while the trend stayed intact (no closed bar in that window CLOSED below EMA21).
4. Reclaim with momentum on the trigger bar: closes GREEN (close > open) AND close > EMA9.
5. RSI14 < 75.
6. **Anti-extension / exhaustion (NEW v08) — ALL must hold or SKIP:**
   - |close − EMA21| / price ≤ 0.35% (not over-extended from the mean), AND
   - RSI14 did NOT print a peak > 80 within the last 5 closed bars that has since rolled down
     (current RSI ≥ ~5 below that peak) — i.e., not entering a fading/exhausting up-leg.

SHORT continuation — mirror:
1. Established bearish stack: EMA9 < EMA21 on trigger AND prior closed bar.
2. Trend gate passes (branch a OR b), SHORT direction.
3. Pullback: within the last 3 closed bars a HIGH came within 0.05% of price of EMA9
   (high >= EMA9 − 0.05%×price); no closed bar CLOSED above EMA21.
4. Reclaim: trigger bar closes RED (close < open) AND close < EMA9.
5. RSI14 > 25.
6. **Anti-extension / exhaustion (NEW v08):** |close − EMA21|/price ≤ 0.35% AND RSI14 did NOT print a
   trough < 20 within the last 5 bars that has since rolled up (current RSI ≤ ~5 above that trough).

One entry per pullback: after a continuation trade exits, require a FRESH pullback before another
Entry-B trade in the same trend. Do not stack into the same pullback.

## Entry C — No-retrace continuation / flag-break (evaluated on a CLOSED 1m trigger bar)

For a gate-confirmed established trend that does NOT retrace to EMA9. Joins on a break of the prior
bar's extreme out of a brief pause — a flag-break, never a vertical chase. **Now also subject to the
v08 anti-extension / exhaustion filter (step 7).**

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
7. **Anti-extension / exhaustion (NEW v08):** |close − EMA21|/price ≤ 0.35% AND no >80 RSI peak in the
   last 5 bars that has rolled down (mirror for shorts: ≤0.35% extension AND no <20 trough rolled up).

SHORT — mirror (stack bearish both bars; close < prior bar LOW; a pause bar in the prior 2;
close RED and < EMA9; RSI14 > 25; v08 anti-extension/exhaustion filter).

One entry per leg: after an Entry-C trade exits, require an intervening PAUSE bar or a pullback
toward EMA9 (a fresh flag) before another Entry-C in the same trend. Do not pyramid a vertical move.

## Entry D — Range-fade / mean-reversion (evaluated on a CLOSED 1m trigger bar)  [PRIMARY chop tool — unchanged from v07]

The chop-regime entry, and the PRIMARY tool given chop dominates this tape. Evaluated **ONLY when
the trend gate FAILS BOTH branches** (a AND b) — no genuine trend — so it never fights a confirmed
trend. Defined risk; fades a rejected range extreme back toward the range midpoint. Still UNVALIDATED
(never armed in v06/v07) — measure whether it triggers on real rejections without catching breakouts.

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

Entry D management (reverse-cross AND the v08 runner-trail do NOT apply — counter-trend, fixed mid target):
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

## Order placement (pre-staged — v08)

Entry = MARKET order placed the moment the trigger confirms (fills ≈ trigger close). **Pre-stage the
direction / entry / structural stop / stop_distance / TP / size each cycle BEFORE the close so the
order fires immediately on confirmation (v08 latency fix).** SL/TP attached as brackets on the same
trade_place call. **Recorded entry price + all bracket/size math use the ACTUAL fill read back from
trade_status; if the fill slips materially (> ~0.1R), re-place the brackets off the fill.**

## Stop-Loss (volatility-relative, structural; FEE-SURVIVAL FLOOR) — trend entries A/B/C

- Raw structural stop:
  - Long: stop = min(low of trigger bar and the 2 prior bars) − buffer
  - Short: stop = max(high of trigger bar and the 2 prior bars) + buffer
  - buffer = 0.02% of price
- stop_distance = |entry − raw stop|, then clamp by percent-of-price:
  - **Floor: stop_distance >= 0.40% of price** (fee-survival; widen to the floor if tighter).
  - **Cap: if raw stop_distance > 0.70% of price, SKIP the setup** (too volatile / poor location).
- The INITIAL clamped stop_distance defines 1R for the trade (used by sizing, the +1R breakeven lock,
  the +0.5R progress cut, and r_multiple). The runner-trail (below) only ever TIGHTENS the live stop.
(Entry D uses its own structural stop beyond the rejected extreme, then the SAME 0.40% floor / 0.70%
cap clamps.)

## Take-Profit (fee-aware)

- Trend entries A/B/C: TP = entry +/- 1.8 * clamped stop_distance. **Floor: TP distance >= 0.50%.**
- Entry D: TP = range_mid, with TP distance ≥ 0.30% of price (else SKIP; see Entry D).

## Runner-capture exit (NEW v08 — trend trades A/B/C only)

Active profit-protection so a winning trend is not handed back to a flat time-stop (T1's give-back):
- **+1R breakeven+ lock:** when unrealized gain reaches +1.0R (price moved ≥ 1× initial clamped
  stop_distance in favor), move the broker SL to entry ± 0.05%×price (in the trade direction). A
  stopped runner is then ~flat-to-slightly-green.
- **EMA9 trail:** once the lock is active, on each subsequent CLOSED bar set stop = EMA9 ∓ 0.05%×price
  (LONG below / SHORT above EMA9). Only ever move the stop the FAVORABLE way; never widen it. Re-place
  the broker SL when it tightens by > ~0.05% of price.
- The 1.8R broker TP remains the hard target; the trail captures trades that stall between +1R and TP.
- Does NOT apply to Entry D (fixed range_mid target + range-break invalidation).

## Reverse-Cross Exit (agent-managed — primary cut for TREND trades that have not yet locked +1R)

- If, while a TREND position (A/B/C) is open, the EMAs cross back against the position on a CLOSED bar
  (long open & EMA9 crosses below EMA21; short open & EMA9 crosses above EMA21), close at market with
  trade_close, then poll trade_status until flat. With the wide stop floor the reverse-cross usually
  triggers BEFORE the stop. Does NOT apply to Entry D. (Once the v08 EMA9 trail is active, the trail
  stop generally fires at/around the reverse-cross anyway; whichever exit triggers first governs.)

## Time-Stops / progress cut (trend entries A/B/C)

- **Fee-survival progress cut (NEW v08): at 10 completed 1m bars after entry, if unrealized gain has
  NOT reached +0.5R (so the +1R lock/trail is not active), close at market** (trade_close), then poll
  until flat. Cuts stalled, fee-bleeding trades early.
- **25-bar backstop:** if a position is still open at 25 completed bars (e.g. holding between +0.5R
  and +1R without locking), close at market, then poll until flat.
- Entry D (fade): **12 completed 1m bars** — close at market, then poll until flat.

## Session-window rule

- Do NOT place a NEW entry once fewer than 2 full 1m bars of runtime remain — i.e., no new entry on
  the bar at/after anchor+3480 (the 09:58 bar) through session end. Managing an already-open position
  continues normally (brackets, runner-trail, reverse-cross / range-break, time-stops, session-end
  flatten apply).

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
  actual fill (re-placed if the fill slips, and re-placed by the v08 runner-trail as it tightens).
- Reverse-cross, range-break, runner-trail, progress cut, and time-stop exits are the agent's
  responsibility (trade_close / SL re-placement).
- After place/close/flatten, poll trade_status until the expected state is reached.

## Risk / Conduct

- Max one open position. Risk always 2% of current balance — never increased after a loss.
- "No trade" is valid only when no rule-valid setup exists (trend gate fails AND no valid Entry-D
  fade, or stop > 0.70%, or fee floors unmet, or anti-extension/exhaustion veto). No martingale, no
  revenge trading. Do not modify this strategy mid-session.

## Known Limitations (revisit next session)

- The v08 runner-trail is NEW and unvalidated — watch that the EMA9 trail doesn't exit a healthy
  trend prematurely on a normal pullback to EMA9 (the 0.05% buffer is a first estimate), and that the
  +1R lock isn't reached then immediately stopped on noise.
- The anti-extension (0.35% from EMA21) and RSI-roll-off (>80/<20) gates are first estimates — watch
  they don't veto every good continuation; only T2 is the calibration point so far.
- The +0.5R-by-bar-10 progress cut may cut trades that would have worked on a slower timeframe; it is
  a fee-drag trade-off, measure its effect on the win that v07 produced.
- Entry D still UNVALIDATED (never armed in v06/v07) — no clean range has formed to fade.
- The 0.03% branch-a gate still blocks some clean 1m down-legs (friction noted in session_07).
- Single timeframe; no higher-TF confirmation. 1.8R trend target and most thresholds still thin on
  data (6 trades across 7 sessions).
</content>
</invoke>

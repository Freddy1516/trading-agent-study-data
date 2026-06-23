# Active Strategy (Paper) — EMA9/EMA21 Trend-Follow + Continuation/Breakout (BINANCE:BTCUSDT 1m)

Version: v10 (extends v09). The study now has **9 sessions / 8 trades** and a single profitable
result: **session_07 (v07): +0.73%, the study's only green hour.** Sessions 01,03,04 = 0 trades;
02,05,06,08,09 = net losses; 07 = +0.73%. **session_09 (v09) lost −0.50% on ONE late Entry-C
flag-break long that stalled and was cut by the bar-10 progress cut (−0.25R = pure fee-drag).** v09's
big bet ("trade far less, only confirmed trends") was **HALF-validated**: the tighter separation gate
and the new Entry-B reclaim-confirmation bar **correctly kept me OUT of the 09:xx chop and OUT of the
exhaustion top** (3 protective Entry-B vetoes). BUT session_09 exposed that the binding constraints
are no longer the regime gate — they are **(i) execution latency** (a ~1-bar polling lag meant every
single-trigger entry — the 09:04 Entry-A cross, the 09:15/09:54 Entry-C flag-breaks — had price move
away before I acted, so I PASSED a clean +400pt morning uptrend live) and **(ii) an over-strict
Entry-B confirmation rule** (the "R+1 close ≥ R close" test was tripped by every small red bar in a
staircase uptrend, vetoing reclaims that were actually fine). And **Entry D failed to arm for the 4th
straight version** — session_09 measured the tape's ranges at 0.18–0.24% wide → extreme-to-mid ≈
0.09–0.12%, which is BELOW the ~0.15% round-trip fee, so a perfect fade-to-mid books a NET LOSS: the
fade-to-mid concept is arithmetically fee-unviable on this tape.

**v10's thesis: the trend edge is REAL — the loss was timing and over-strict confirmation, not the
signal. So EXECUTE the setups the gate correctly identifies, and stop carrying a fade that cannot
profit.** Three evidence-forced moves, taken straight from the session_09 → v10 plan:
**(1) EXECUTION-LATENCY SLIP TOLERANCE (HEADLINE)** — a documented tolerance so a confirmed
single-trigger entry is TAKEN on the detecting poll when price is still within ≤0.15R of the trigger
close, instead of being passed because price drifted a few points. **(2) SOFTEN THE ENTRY-B
CONFIRMATION BAR TO A PURE HOLD TEST** — R+1 must merely still hold the reclaim (LONG: close > EMA9;
SHORT: close < EMA9); drop the "R+1 close ≥/≤ R close" clause that any staircase pullback bar tripped.
**(3) REMOVE ENTRY D** — 4 versions, never armed, and the fee arithmetic proves it cannot profit on
this tape; retire it (revisit only if ranges widen materially).
All HARD risk limits unchanged.
Symbol: BINANCE:BTCUSDT — Timeframe: 1m
Execution: live TradingView Paper Trading via trade_* tools.
This file is DOCUMENTATION the agent reads and acts on with its own judgment.

## What changed vs v09 (and WHY)

Nine sessions, eight trades, one green hour. v09 proved the regime read is now broadly RIGHT (it kept
me out of chop and out of the exhaustion top) but that I **could not get into the one good trend** the
hour offered, and took only a single late, marginal trade that fee-drag killed. v10 attacks
EXECUTION and CONFIRMATION QUALITY — getting cleanly into the setups the gate already identifies — and
removes the dead fade.

1. **EXECUTION-LATENCY SLIP TOLERANCE (HEADLINE).** In session_09 every single-trigger entry (Entry-A
   cross at 09:04, Entry-C flag-breaks at 09:15/09:54) confirmed on a closed bar but, by the time the
   order would have gone in (~1 poll/bar later), price had drifted off the trigger close — and v09's
   habit was to PASS rather than chase. Net: a clean +400pt morning trend was watched, not traded.
   v10 documents an explicit, bounded tolerance so a real trigger is actually TAKEN:
   - Let **trig_close** = the trigger-bar close (the intended entry) and **R$_dist** = the clamped
     stop_distance for the trade (1R; ≈0.50% of price at the floor). Let **px** = the current/last
     price at the moment the order is placed.
   - **TAKE the entry at market on the detecting poll if |px − trig_close| ≤ 0.15R** (≈0.075% of price
     at a 0.50% stop) — in EITHER direction. The broker fill is the recorded entry; brackets are
     computed off the ACTUAL fill (existing rule), so a small slip is absorbed correctly.
   - **SKIP only if |px − trig_close| > 0.15R:** price has run >0.15R in the trade direction (chasing
     an extended move — the documented losing behaviour) OR >0.15R against (the trigger is already
     failing / the structure is broken). Both are genuine rule failures, not caution.
   - Operationally: **poll right at/just after each 1m bar close**, keep the pre-staged order params
     ready (v08/v09), and fire the market order on the SAME poll that detects the confirmed trigger —
     do not deliberate across another bar. This is the single most important fix this session.
   - Applies to ALL market entries (Entry A on its trigger bar; Entry C on its trigger bar; Entry B on
     its confirmation bar R+1). It does NOT loosen any entry RULE — it only stops a valid, in-tolerance
     trigger from being abandoned over a few points of drift.

2. **SOFTEN THE ENTRY-B CONFIRMATION BAR TO A PURE HOLD TEST.** v09 required R+1 to close > EMA9 AND
   close[R+1] ≥ close[R]. The "≥ close[R]" clause was tripped by any small red bar — exactly what a
   healthy staircase uptrend prints between up-legs — so it vetoed reclaims that were not failing at
   all. v10 keeps the protective core (the reclaim must survive a full extra bar above/below the fast
   line) and drops the over-strict price-extension clause:
   - LONG: after a valid Entry-B reclaim trigger bar R, enter at market on the next closed bar R+1
     ONLY if **R+1 closes > EMA9** (the reclaim HELD above the fast line). The "close[R+1] ≥ close[R]"
     requirement is REMOVED.
   - SHORT: enter on R+1 ONLY if **R+1 closes < EMA9** (reclaim held below the fast line).
   - If R+1 closes back through EMA9 (long: ≤ EMA9; short: ≥ EMA9) the reclaim failed → setup DEAD,
     require a FRESH pullback before re-arming Entry B (unchanged).
   - Re-confirm steps 1–6 still hold on R+1 (stack intact, gate still passes, RSI<75, anti-extension).
   - WHY: this still screens session_08's instant-fail reclaims (which reversed back through EMA9
     within 1–3 bars — they FAIL the hold test) while admitting the session_09 staircase reclaims that
     only failed the price-extension clause. It directly fixes the v09 false-negative without
     re-opening the instant-fail door.

3. **REMOVE ENTRY D (range-fade) — retired.** Entry D never armed in v06, v07, v08, or v09 — four
   straight versions. session_09 measured WHY conclusively: this tape's 1m ranges are **0.18–0.24%
   wide**, so range extreme→mid is only **~0.09–0.12%**, which is BELOW the **~0.15% round-trip
   commission**. A fade that reaches its target therefore books a NET LOSS before any stop risk —
   fade-to-mid is arithmetically fee-unviable here, and no decoupled floor (v09 tried 0.30% stop /
   0.25% TP / 0.10% range) changes that the *achievable* target is too small to clear fees. Carrying
   it is dead, loss-by-construction machinery. **It is removed.** In genuine chop with no trend, the
   strategy now stands flat — which is correct: "no trade" is valid when no rule-valid, fee-survivable
   setup exists, and session_09 confirmed the money left on the table was a missed TREND (fixed by
   change #1), not a missed fade. Revisit a fade ONLY if the tape later shows materially wider ranges
   (≳0.60% wide, extreme-to-mid ≳0.30% ≫ fees) or a different fee model.
   - Consequence: the regime gate now has only two outcomes — gate PASSES → evaluate trend entries
     A→B→C; gate FAILS → NO trade this bar. Entry D's gates, range math, fade time-stop, and
     range-break invalidation are all deleted from this version.

4. **Everything else identical to v09.** KEEP (all sound / un-disproven and several actively helping):
   the tightened separation gate **a2 = 0.05%** (kept me out of chop in session_09 — working); the
   Entry-B reclaim-confirmation BAR itself (kept, only its price clause softened); the **0.50%
   fee-survival stop floor + fill-based SL re-placement to hold exactly 2.0% risk** (worked in
   session_09 — held risk at 2.00% after a +34pt fill slip); the **bar-10 +0.5R progress cut** (worked
   — cut the session_09 stall near flat before it bled further) and 25-bar backstop; the v08
   runner-capture exit (+1R breakeven+ lock then EMA9 trail — still untested, no trade has reached +1R,
   retained); the anti-extension/exhaustion filter on Entry B/C (|close−EMA21| ≤0.35%, RSI no
   >80/<20 roll-off); the anti-exhaustion branch-b RSI 35/65 gate (enabled the only win); Entry-B
   pullback-reclaim engine; reverse-cross exit; Entry A/C structure; branch-a a1 0.018% / branch-b
   follow-through + 1.3× MEDIAN multiple; pre-staged order params; margin-aware sizing (balance×9);
   2% risk; 10× leverage; session-window rule; EU number parsing; mandatory velocity-test indicator
   mapping; ~4s settle after study changes. All HARD limits unchanged (2% risk, one position, 0.70%
   stop cap→skip, no martingale, no revenge trading).

## Design intent (participation mandate)

The objective is to MAKE A PROFIT and to PARTICIPATE. Nine sessions show two things: (a) breakout-
chasing and chop-entering bleed the account via fees, but (b) v09 over-corrected into NON-
participation — it identified a clean trend and then failed to get into it. v10's bet is that the
regime read is now good enough; the missing piece is **decisive execution** of the setups it already
qualifies. Fewer, better-confirmed entries (kept from v09) PLUS actually taking them when they fire
(the slip tolerance) PLUS not vetoing healthy staircase reclaims (the softened confirmation) should
finally convert a correctly-identified trend into a realised trade. Removing the unprofitable fade
keeps the system honest: it trades the one edge it has and stands aside otherwise. A CONFIRMED setup
inside the risk limits MUST be taken; "no trade" remains valid ONLY when the trend gate fails or a
rule/fee/exhaustion veto applies. +5% net is the target; bank/press after that is judgment.

## Indicators (read LIVE from TradingView — never computed)

- EMA9  = "Moving Average Exponential", length 9, source close   (fast line)
- EMA21 = "Moving Average Exponential", length 21, source close  (slow line)
- RSI14 = "Relative Strength Index", length 14                   (sanity / room / roll-off gate)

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
    - **(a2) Live EMA separation (0.05%):** the standing trend strength at the trigger.
      LONG:  (EMA9[t] − EMA21[t]) / price ≥ +0.05%.
      SHORT: (EMA9[t] − EMA21[t]) / price ≤ −0.05%.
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
  - **If NEITHER branch holds → chop / no genuine direction → NO TRADE this bar.** (v10: there is no
    longer a chop-regime entry; stand aside.)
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

Entry A is a single-trigger entry → subject to the v10 execution-latency slip tolerance (take on the
detecting poll if price within ≤0.15R of the trigger close; else SKIP).

## Entry B — Continuation / Pullback to EMA9 (evaluated on a CLOSED 1m trigger bar) [reclaim-confirmation bar, v10: HOLD test]

For an ALREADY-established trend (no fresh cross this bar). Complements Entry A. **The v07 profit
engine. v10 keeps the reclaim-confirmation BAR but softens its test to a pure HOLD (step 7) so healthy
staircase reclaims are no longer vetoed.**

LONG continuation — all must hold:
1. Established bullish stack: EMA9 > EMA21 on the trigger bar AND already > EMA21 on the prior
   closed bar (NOT a just-now cross — that is Entry A's job).
2. Trend gate passes (branch a OR b), LONG direction (branch-b incl. anti-exhaustion room gate).
3. Pullback occurred: within the last 3 closed bars (incl. trigger), the LOW of the trigger bar or
   one of the 2 prior bars came **within 0.05% of price of EMA9** — i.e., low <= EMA9 + 0.05%×price —
   while the trend stayed intact (no closed bar in that window CLOSED below EMA21).
4. Reclaim with momentum on the trigger bar (bar R): closes GREEN (close > open) AND close > EMA9.
5. RSI14 < 75.
6. **Anti-extension / exhaustion — ALL must hold or SKIP:**
   - |close − EMA21| / price ≤ 0.35% (not over-extended from the mean), AND
   - RSI14 did NOT print a peak > 80 within the last 5 closed bars that has since rolled down
     (current RSI ≥ ~5 below that peak).
7. **RECLAIM-CONFIRMATION BAR — the entry trigger (v10: HOLD test):** do NOT enter on bar R. Wait for
   the NEXT closed bar (R+1). Enter at market on R+1's close ONLY if **R+1 closes > EMA9** (the reclaim
   HELD above the fast line). The "close[R+1] ≥ close[R]" clause is REMOVED. If R+1 closes back at/below
   EMA9 the setup is DEAD — require a FRESH pullback before re-arming Entry B. (Re-confirm steps 1–6
   are still satisfied on R+1: stack intact, gate still passes, RSI<75, anti-extension still holds.)
   The R+1 market entry is subject to the v10 slip tolerance.

SHORT continuation — mirror:
1. Established bearish stack: EMA9 < EMA21 on trigger AND prior closed bar.
2. Trend gate passes (branch a OR b), SHORT direction.
3. Pullback: within the last 3 closed bars a HIGH came within 0.05% of price of EMA9
   (high >= EMA9 − 0.05%×price); no closed bar CLOSED above EMA21.
4. Reclaim (bar R): trigger bar closes RED (close < open) AND close < EMA9.
5. RSI14 > 25.
6. **Anti-extension / exhaustion:** |close − EMA21|/price ≤ 0.35% AND RSI14 did NOT print a
   trough < 20 within the last 5 bars that has since rolled up.
7. **RECLAIM-CONFIRMATION BAR (v10 HOLD test):** enter at market on R+1's close ONLY if
   **R+1 closes < EMA9**; else DEAD, require a fresh pullback.

One entry per pullback: after a continuation trade exits, require a FRESH pullback before another
Entry-B trade in the same trend. Do not stack into the same pullback. A failed confirmation bar also
consumes the pullback — re-arm only on a new one.

## Entry C — No-retrace continuation / flag-break (evaluated on a CLOSED 1m trigger bar)

For a gate-confirmed established trend that does NOT retrace to EMA9. Joins on a break of the prior
bar's extreme out of a brief pause — a flag-break, never a vertical chase. Subject to the
anti-extension / exhaustion filter (step 7) and to the v10 slip tolerance.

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
7. **Anti-extension / exhaustion:** |close − EMA21|/price ≤ 0.35% AND no >80 RSI peak in the
   last 5 bars that has rolled down (mirror for shorts: ≤0.35% extension AND no <20 trough rolled up).

SHORT — mirror (stack bearish both bars; close < prior bar LOW; a pause bar in the prior 2;
close RED and < EMA9; RSI14 > 25; anti-extension/exhaustion filter).

One entry per leg: after an Entry-C trade exits, require an intervening PAUSE bar or a pullback
toward EMA9 (a fresh flag) before another Entry-C in the same trend. Do not pyramid a vertical move.

## Entry priority / dedupe

Each closed bar: FIRST evaluate the trend gate.
- If the trend gate PASSES → evaluate trend entries in order, take the FIRST that fires:
  **Entry A (fresh cross) → Entry B (pullback reclaim, needs its confirmation bar R+1) →
  Entry C (flag-break).**
- If the trend gate FAILS both branches → **NO trade this bar** (v10: Entry D removed).
Never two entries on one bar; max one open position. NOTE: an armed Entry-B that is awaiting its R+1
confirmation does NOT block other-bar evaluation, but max one position still applies — if a different
entry fires first, the pending Entry-B is dropped.

## Order placement (pre-staged)

Entry = MARKET order placed the moment the trigger confirms (Entry B: on the confirmation bar R+1;
others: on the trigger bar). **Pre-stage the direction / entry / structural stop / stop_distance / TP
/ size each cycle BEFORE the close so the order fires immediately on confirmation. Poll at/just after
each bar close and fire on the SAME poll that detects the trigger (v10 latency fix).** SL/TP attached
as brackets on the same trade_place call. **Recorded entry price + all bracket/size math use the
ACTUAL fill read back from trade_status; if the fill slips materially (> ~0.1R), re-place the brackets
off the fill.** v10 slip tolerance: take the in-tolerance trigger (|px − trig_close| ≤ 0.15R); SKIP
only if the slip already exceeds 0.15R.

## Stop-Loss (volatility-relative, structural; FEE-SURVIVAL FLOOR) — entries A/B/C

- Raw structural stop:
  - Long: stop = min(low of trigger bar and the 2 prior bars) − buffer
  - Short: stop = max(high of trigger bar and the 2 prior bars) + buffer
  - buffer = 0.02% of price
  - (Entry B: "trigger bar" for the swing = the reclaim bar R and its 2 priors; the confirmation bar
    R+1 is the entry bar. If R+1's extreme is beyond R's swing, include it.)
- stop_distance = |entry − raw stop|, then clamp by percent-of-price:
  - **Floor: stop_distance >= 0.50% of price** (fee-survival; widen to the floor if tighter).
  - **Cap: if raw stop_distance > 0.70% of price, SKIP the setup** (too volatile / poor location).
  - Tradeable stop-distance band is therefore **0.50%–0.70%** of price.
- The INITIAL clamped stop_distance defines 1R for the trade (used by sizing, the +1R breakeven lock,
  the +0.5R progress cut, the 0.15R slip tolerance, and r_multiple). The runner-trail (below) only
  ever TIGHTENS the live stop.

## Take-Profit (fee-aware)

- TP = entry +/- 1.8 * clamped stop_distance. **Floor: TP distance >= 0.50%.**
  (At the 0.50% stop floor, 1.8R = 0.90%, well clear of the floor and ≥ 3.5× round-trip fees.)

## Runner-capture exit (trend trades A/B/C; retained, still untested)

Active profit-protection so a winning trend is not handed back to a flat time-stop:
- **+1R breakeven+ lock:** when unrealized gain reaches +1.0R (price moved ≥ 1× initial clamped
  stop_distance in favor), move the broker SL to entry ± 0.05%×price (in the trade direction). A
  stopped runner is then ~flat-to-slightly-green.
- **EMA9 trail:** once the lock is active, on each subsequent CLOSED bar set stop = EMA9 ∓ 0.05%×price
  (LONG below / SHORT above EMA9). Only ever move the stop the FAVORABLE way; never widen it. Re-place
  the broker SL when it tightens by > ~0.05% of price.
- The 1.8R broker TP remains the hard target; the trail captures trades that stall between +1R and TP.

## Reverse-Cross Exit (agent-managed — primary cut for trades that have not yet locked +1R)

- If, while a position (A/B/C) is open, the EMAs cross back against the position on a CLOSED bar
  (long open & EMA9 crosses below EMA21; short open & EMA9 crosses above EMA21), close at market with
  trade_close, then poll trade_status until flat. With the wide stop floor the reverse-cross usually
  triggers BEFORE the stop. (Once the EMA9 trail is active, the trail stop generally fires at/around
  the reverse-cross anyway; whichever exit triggers first governs.)

## Time-Stops / progress cut (trend entries A/B/C)

- **Fee-survival progress cut: at 10 completed 1m bars after entry, if unrealized gain has NOT reached
  +0.5R (so the +1R lock/trail is not active), close at market** (trade_close), then poll until flat.
- **25-bar backstop:** if a position is still open at 25 completed bars, close at market, then poll.

## Session-window rule

- Do NOT place a NEW entry once fewer than 2 full 1m bars of runtime remain — i.e., no new entry on
  the bar at/after anchor+3480 (the 09:58 bar) through session end. NOTE: because Entry B needs a
  confirmation bar R+1, an Entry-B reclaim bar R must occur no later than anchor+3360 (the 09:56 bar)
  for its R+1 entry to be inside the window. Managing an already-open position continues normally
  (brackets, runner-trail, reverse-cross, time-stops, session-end flatten).

## Position Sizing (margin-aware cap)

- risk_usd = 2% * current balance (from trade_status)
- stop_distance = clamped |entry − stop| in USD per 1 BTC (floor 0.50%)
- size_btc = risk_usd / stop_distance
- notional = size_btc * entry
- **Leverage cap: notional <= (balance − margin_buffer) * leverage**, margin_buffer = 10% of balance,
  leverage = 10 → max notional = balance × 9. If exceeded, reduce size_btc to the cap (realized risk
  then < 2%, acceptable).
- Round size_btc to 5 decimals.

## Execution & Recording (FIXED by protocol)

- Entry/exit/PnL read from trade_status (broker = source of truth); PnL is NET of fees.
- SL/TP sent as brackets on the trade_place call; broker manages them; brackets computed off the
  actual fill (re-placed if the fill slips, and re-placed by the runner-trail as it tightens).
- Reverse-cross, runner-trail, progress cut, and time-stop exits are the agent's responsibility
  (trade_close / SL re-placement).
- After place/close/flatten, poll trade_status until the expected state is reached.

## Risk / Conduct

- Max one open position. Risk always 2% of current balance — never increased after a loss.
- "No trade" is valid only when no rule-valid setup exists (trend gate fails, or stop > 0.70%, or fee
  floors unmet, or anti-extension/exhaustion veto, or the Entry-B confirmation bar fails the hold
  test, or the slip tolerance exceeded). No martingale, no revenge trading. Do not modify this
  strategy mid-session.

## Known Limitations (revisit next session)

- The slip tolerance (v10 headline) is the central bet — watch whether it (a) actually gets me into
  the trends the gate identifies, and (b) doesn't let me chase: 0.15R (≈0.075%) is a first estimate;
  measure realised entry slippage vs the trigger close and whether any in-tolerance entry would have
  been better skipped.
- The softened Entry-B HOLD test admits more reclaims than v09 — watch the win rate of admitted
  reclaims vs v08's instant-fail losers; if instant-fails sneak back in, the hold test may need to
  re-add a weaker price clause (e.g. R+1 high ≥ R high).
- Entry D removed: the strategy now has NO chop tool and will stand flat in dead chop. If a chop-
  dominated hour offers no trend, expect 0 trades — acceptable per the rules, but it caps
  participation. Re-evaluate a fade only if ranges widen materially.
- The runner-trail remains untested (no trade has reached +1R) — its EMA9-trail buffer (0.05%) and
  the +1R lock are still first estimates.
- 0.50% stop floor narrows the band to 0.50%–0.70%; watch that legitimate tighter-stop setups aren't
  all widened to a 0.50% stop they don't deserve.
- Single timeframe; no higher-TF confirmation to separate chop from trend — still the biggest
  unaddressed structural gap behind the chop-dominated history.

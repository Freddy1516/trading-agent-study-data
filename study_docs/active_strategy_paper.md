# Active Strategy (Paper) — EMA9/EMA21 Trend-Follow + Continuation/Breakout + Range-Fade (BINANCE:BTCUSDT 1m)

Version: v09 (extends v08). The study now has **8 sessions / 7 trades** and a single profitable
result: **session_07 (v07): +0.73%, the study's only green hour.** Sessions 01,03,04 = 0 trades;
02,05,06,08 = net losses; 07 = +0.73%. **session_08 (v08) gave back −3.50% across 3 trades, ALL
losses, ALL Entry-B continuations whose reclaims failed within 1–3 bars into glued-flat chop.** The
dominant, now eight-session-deep tape fact is unchanged and reinforced: **this 1m BTC tape
mean-reverts; the trend gate keeps qualifying marginal CHOP impulses as "trend," the Entry-B reclaim
immediately fails, and the ~$7 round-trip fee turns every flat-on-price exit into ≈−0.5R.** v08's new
machinery (runner-trail, anti-extension filter, bar-10 progress cut) was clean and limited damage but
could not manufacture a winner the regime never offered — the runner-trail never even engaged because
no trade reached +1R. **v09 makes ONE strategic bet: trade far LESS, and only on CONFIRMED trends.**
It keeps every winning piece of v07/v08 and makes four evidence-forced moves taken straight from the
session_08 → v09 plan: **(1) RECLAIM-CONFIRMATION BAR ON ENTRY B (HEADLINE)** — the reclaim must HOLD
on a 2nd closed bar before entry, directly screening session_08's instant-fail reclaims (T1, T3).
**(2) TIGHTEN THE SEPARATION GATE (HEADLINE)** — raise the live EMA-separation a2 threshold 0.03% →
0.05% so the marginal-separation chop impulses that produced all 3 session_08 losers no longer qualify
as "trend." **(3) WIDEN THE FEE-SURVIVAL STOP FLOOR 0.40% → 0.50%** — cut fee-in-R ~0.375R → ~0.30R
and shrink notional/$-fees. **(4) ATTEMPT TO ACTUALLY ARM ENTRY D** — its math has forbidden it for 3
versions (range cap 0.60% → max extreme-to-mid 0.30% < the 0.40% stop floor → reward < 1R always);
decouple Entry-D's stop floor to 0.30% and TP floor to 0.25% so a clean wide-ish range becomes
fadeable and we finally get range-fade data in the regime that dominates this study.
All HARD risk limits unchanged.
Symbol: BINANCE:BTCUSDT — Timeframe: 1m
Execution: live TradingView Paper Trading via trade_* tools.
This file is DOCUMENTATION the agent reads and acts on with its own judgment.

## What changed vs v08 (and WHY)

Eight sessions, seven trades, one green hour. The single repeated failure: an Entry-B pullback-to-EMA9
reclaim fires on a marginal-separation impulse, the reclaim instantly fails, and fees book ≈−0.5R.
v09 attacks the FREQUENCY and QUALITY of entries — trade less, only confirmed trends — rather than
adding more exit machinery on top of trades that should never have been taken.

1. **RECLAIM-CONFIRMATION BAR ON ENTRY B (HEADLINE).** All 3 session_08 losses were Entry-B reclaims
   that failed within 1–3 bars. v08 entered on the reclaim bar itself; v09 requires the reclaim to be
   CONFIRMED by the NEXT closed bar before entering:
   - LONG: after a valid Entry-B reclaim trigger bar (call it bar R), the next closed bar (bar R+1)
     must close **> EMA9** (reclaim held) **AND** close **≥ bar R's close** (the up-move held or
     extended — did not give back the reclaim). Entry fires at market on bar R+1's close.
   - SHORT: bar R+1 must close **< EMA9 AND ≤ bar R's close.**
   - If the confirmation bar fails (closes back through EMA9, or gives back the reclaim), the setup is
     DEAD — require a FRESH pullback before re-arming Entry B (do not chase the failed reclaim).
   - WHY: this is the cheapest, most direct screen for "the reclaim instantly fails." It costs one bar
     of latency and a little entry price, but a reclaim that survives a full extra bar is materially
     more likely to be a real continuation than chop. Entry A (fresh cross) and Entry C (flag-break)
     and Entry D (fade) are NOT subject to the confirmation bar — this targets the proven failure mode.

2. **TIGHTEN THE SEPARATION GATE — a2 0.03% → 0.05% (HEADLINE).** session_08's T1/T2/T3 all qualified
   the trend gate on ~0.03% live EMA separation — i.e., barely-separated EMAs that are really chop.
   Raising the live-separation branch (a2) to **≥ 0.05% of price** demands a genuinely standing trend
   at the trigger. Real persistent 1m trends separate the EMAs more than glued-flat chop does; this is
   the "only confirmed trends" lever. (a1 pre-pullback slope unchanged at 0.018%; branch-a still passes
   on a1 OR a2; branch-b breakout unchanged — it already carries follow-through + anti-exhaustion.)
   WHY: the gate has been filtering one-bar STRENGTH but not regime PERSISTENCE; widening the live
   separation requirement is the most direct measure of standing-trend persistence available on 1m.

3. **WIDEN THE FEE-SURVIVAL STOP FLOOR 0.40% → 0.50% (trend entries A/B/C).** fee-in-R = round-trip%
   ÷ stop% ≈ 0.15% ÷ 0.50% = **0.30R** (was 0.375R at 0.40%). A wider stop also means a SMALLER size
   at fixed 2% risk → smaller notional → smaller absolute $ fees. Trend TP = 1.8R → 0.90% of price at
   a 0.50% stop, comfortably above the 0.50% TP floor and ≥ 3.5× the ~0.15% round trip. The 0.70% skip
   cap is UNCHANGED (a setup whose structural stop already exceeds 0.70% is still too volatile → SKIP),
   so the tradeable stop-distance band narrows to **0.50%–0.70%**.
   WHY: every losing flat trade in the study has been a fee-drag death; this directly shrinks the fee
   penalty per stop-out and per round trip.

4. **ATTEMPT TO ARM ENTRY D — decouple its clamps (range-fade activation).** Entry D has NEVER armed
   in v06/v07/v08. The cause is arithmetic, not market luck: range-validity caps width at 0.60% →
   max extreme-to-mid = 0.30%, but the shared 0.40% stop floor made 1R = 0.40% > 0.30% → the
   ≥1R-to-mid reward check could NEVER pass. v09 gives Entry D its OWN clamps so a clean wide-ish
   range is finally fadeable:
   - Entry-D stop floor **0.30%** (its own; NOT the trend 0.50% floor), Entry-D absolute TP floor
     **0.25%** (was 0.30%), range-width lower bound **0.10%** (was 0.12%). Reward check still
     ≥ max(1R = 0.30%, 0.25%) = **0.30% to range_mid**. A range of width ≥ ~0.60% (extreme-to-mid
     ≈0.30%) thus becomes fadeable. fee-in-R at 0.30% stop = ~0.50R — high, so Entry D stays the
     SECONDARY tool and is taken only on a clean rejection that clears the reward check; it is
     EXPERIMENTAL until it produces data.
   - Everything else about Entry D (flatness confirm ≤0.06%, RSI room gates ≥52/≤48, rejection
     close-portion 0.45×bar_range, 15-bar window, 12-bar fade time-stop, range-break invalidation,
     one-fade-per-extreme) UNCHANGED.
   WHY: chop has dominated ~7/8 sessions; a working fade is plausibly the highest-expectancy tool in
   this tape, and we still have zero realised fade data. Better to arm it (carefully) and learn.

5. **Everything else identical to v08.** KEEP (all sound / un-disproven): the v08 runner-capture exit
   (+1R breakeven+ lock then EMA9 trail — never engaged in v08, still untested, retained); the
   anti-extension/exhaustion filter on Entry B/C (|close−EMA21| ≤0.35%, RSI no >80/<20 roll-off); the
   anti-exhaustion branch-b gate (RSI 35/65, enabled the only win); Entry-B pullback-reclaim engine;
   bar-10 +0.5R progress cut and 25-bar backstop; reverse-cross exit; Entry A/C structure; branch-a
   a1 0.018% / branch-b follow-through + 1.3× MEDIAN multiple; fill-based bracket sizing + re-placement
   on slip; pre-staged order params; margin-aware sizing (balance×9); 2% risk; 10× leverage;
   session-window rule; EU number parsing; mandatory velocity-test indicator mapping; ~4s settle after
   study changes. All HARD limits unchanged (2% risk, one position, 0.70% stop cap→skip, no
   martingale, no revenge trading).

## Design intent (participation mandate)

The objective is to MAKE A PROFIT and to PARTICIPATE. But eight sessions show that in THIS tape,
participation without confirmation is how the account bleeds: 7 trades, 6 losses, all from entering
chop impulses dressed as trends. v09's bet is that FEWER, BETTER-CONFIRMED entries (the reclaim-hold
bar + the wider separation gate) plus cheaper fees (the 0.50% floor) will raise per-trade expectancy
above the fee line — and that finally arming the regime-appropriate fade gives a second, chop-native
edge. This is NOT a retreat into caution: a CONFIRMED setup inside the risk limits must still be
taken; "no trade" remains valid ONLY when no rule-valid setup exists. +5% net is the target;
bank/press after that is judgment.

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
    - **(a2) Live EMA separation (v09: tightened to 0.05%):** the standing trend strength at the trigger.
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

## Entry B — Continuation / Pullback to EMA9 (evaluated on a CLOSED 1m trigger bar) [v09: + reclaim-confirmation bar]

For an ALREADY-established trend (no fresh cross this bar). Complements Entry A. **The v07 profit
engine and the v08 loss engine — now with the v09 RECLAIM-CONFIRMATION BAR (step 7) so a reclaim that
instantly fails can no longer be entered.**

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
7. **RECLAIM-CONFIRMATION BAR (NEW v09) — the entry trigger:** do NOT enter on bar R. Wait for the
   NEXT closed bar (R+1). Enter at market on R+1's close ONLY if R+1 closes **> EMA9** AND
   **close[R+1] ≥ close[R]** (the reclaim held / extended, did not give it back). If R+1 fails either
   test, the setup is DEAD — require a FRESH pullback before re-arming Entry B. (Re-confirm steps 1–6
   are still satisfied on R+1: stack intact, gate still passes, RSI<75, anti-extension still holds.)

SHORT continuation — mirror:
1. Established bearish stack: EMA9 < EMA21 on trigger AND prior closed bar.
2. Trend gate passes (branch a OR b), SHORT direction.
3. Pullback: within the last 3 closed bars a HIGH came within 0.05% of price of EMA9
   (high >= EMA9 − 0.05%×price); no closed bar CLOSED above EMA21.
4. Reclaim (bar R): trigger bar closes RED (close < open) AND close < EMA9.
5. RSI14 > 25.
6. **Anti-extension / exhaustion:** |close − EMA21|/price ≤ 0.35% AND RSI14 did NOT print a
   trough < 20 within the last 5 bars that has since rolled up.
7. **RECLAIM-CONFIRMATION BAR (NEW v09):** enter at market on R+1's close ONLY if R+1 closes
   **< EMA9** AND **close[R+1] ≤ close[R]**; else DEAD, require a fresh pullback.

One entry per pullback: after a continuation trade exits, require a FRESH pullback before another
Entry-B trade in the same trend. Do not stack into the same pullback. A failed confirmation bar also
consumes the pullback — re-arm only on a new one.

## Entry C — No-retrace continuation / flag-break (evaluated on a CLOSED 1m trigger bar)

For a gate-confirmed established trend that does NOT retrace to EMA9. Joins on a break of the prior
bar's extreme out of a brief pause — a flag-break, never a vertical chase. Subject to the v08
anti-extension / exhaustion filter (step 7). (No reclaim-confirmation bar — Entry C already requires a
pause-before-break, a different and so-far-untested structure.)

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
close RED and < EMA9; RSI14 > 25; v08 anti-extension/exhaustion filter).

One entry per leg: after an Entry-C trade exits, require an intervening PAUSE bar or a pullback
toward EMA9 (a fresh flag) before another Entry-C in the same trend. Do not pyramid a vertical move.

## Entry D — Range-fade / mean-reversion (evaluated on a CLOSED 1m trigger bar)  [PRIMARY chop tool — v09 activation attempt]

The chop-regime entry, and the PRIMARY tool given chop dominates this tape. Evaluated **ONLY when
the trend gate FAILS BOTH branches** (a AND b) — no genuine trend — so it never fights a confirmed
trend. Defined risk; fades a rejected range extreme back toward the range midpoint. Still UNVALIDATED
(never armed in v06/v07/v08 — the arithmetic forbade it). v09 decouples its clamps to finally arm it.

Range definition (computed each cycle from raw OHLCV, last 15 CLOSED bars before & incl. trigger):
- range_high = max(high) over the window; range_low = min(low); range_mid = (range_high+range_low)/2;
  range_width = range_high − range_low.
- **Range validity (v09):** require **0.10% ≤ range_width/price ≤ 0.60%** (real but non-explosive).
- **Flatness confirm:** **|EMA9 − EMA21| ≤ 0.06% of price** (EMAs glued — corroborates "no trend").

FADE SHORT — all must hold (rejection at the top of the range):
1. Trend gate FAILED both branches AND range valid AND flatness confirm holds.
2. Rejection bar: trigger bar HIGH ≥ range_high − 0.05%×price (poked / tagged the top) BUT the bar
   CLOSED BACK INSIDE the range (close < range_high) in its LOWER portion: **close ≤ high − 0.45×bar_range**.
3. close < open (red rejection).
4. **RSI14 ≥ 52** (upper half — room to fall; do NOT fade a top when already oversold).
5. **Fee-adjusted reward check (v09):** distance entry→range_mid ≥ 1.0 × clamped stop_distance (≥1R
   gross to the mid) **AND ≥ 0.25% of price** (absolute fee floor). If the range is too tight for both → SKIP.

FADE LONG — mirror (rejection at the bottom of the range):
1. Same regime/range/flatness gates.
2. Trigger bar LOW ≤ range_low + 0.05%×price BUT CLOSED back inside (close > range_low) in its UPPER
   portion: **close ≥ low + 0.45×bar_range**.
3. close > open (green rejection).
4. **RSI14 ≤ 48** (lower half — room to rise).
5. Fee-adjusted reward check: distance range_mid→entry ≥ 1.0 × clamped stop_distance AND ≥ 0.25% of
   price, else SKIP.

Entry D stop / target:
- **Target (TP) = range_mid** (mean reversion to the middle). Sent as the broker take-profit bracket.
- **Stop (SL):** SHORT → just beyond the rejected high: stop = max(trigger high, range_high) + 0.02%
  buffer. LONG → min(trigger low, range_low) − 0.02% buffer. Then apply Entry-D's OWN clamps:
  stop_distance floor **0.30%** of price (v09, decoupled from the trend 0.50% floor); if raw
  stop_distance > 0.70% → SKIP.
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
  **Entry A (fresh cross) → Entry B (pullback reclaim, now needs its confirmation bar R+1) →
  Entry C (flag-break).** Entry D is NOT evaluated.
- If the trend gate FAILS both branches → evaluate **Entry D (range-fade)** — the primary chop tool.
Never two entries on one bar; max one open position. NOTE: an armed Entry-B that is awaiting its R+1
confirmation does NOT block other-bar evaluation, but max one position still applies — if a different
entry fires first, the pending Entry-B is dropped.

## Order placement (pre-staged — v08/v09)

Entry = MARKET order placed the moment the trigger confirms (Entry B: on the confirmation bar R+1;
others: on the trigger bar). **Pre-stage the direction / entry / structural stop / stop_distance / TP
/ size each cycle BEFORE the close so the order fires immediately on confirmation.** SL/TP attached as
brackets on the same trade_place call. **Recorded entry price + all bracket/size math use the ACTUAL
fill read back from trade_status; if the fill slips materially (> ~0.1R), re-place the brackets off
the fill.**

## Stop-Loss (volatility-relative, structural; FEE-SURVIVAL FLOOR) — trend entries A/B/C

- Raw structural stop:
  - Long: stop = min(low of trigger bar and the 2 prior bars) − buffer
  - Short: stop = max(high of trigger bar and the 2 prior bars) + buffer
  - buffer = 0.02% of price
  - (Entry B: "trigger bar" for the swing = the reclaim bar R and its 2 priors; the confirmation bar
    R+1 is the entry bar. If R+1's extreme is beyond R's swing, include it.)
- stop_distance = |entry − raw stop|, then clamp by percent-of-price:
  - **Floor: stop_distance >= 0.50% of price (v09; was 0.40%)** (fee-survival; widen to the floor if tighter).
  - **Cap: if raw stop_distance > 0.70% of price, SKIP the setup** (too volatile / poor location).
  - Tradeable trend stop-distance band is therefore **0.50%–0.70%** of price.
- The INITIAL clamped stop_distance defines 1R for the trade (used by sizing, the +1R breakeven lock,
  the +0.5R progress cut, and r_multiple). The runner-trail (below) only ever TIGHTENS the live stop.
(Entry D uses its own structural stop beyond the rejected extreme, then its OWN 0.30% floor / 0.70% cap.)

## Take-Profit (fee-aware)

- Trend entries A/B/C: TP = entry +/- 1.8 * clamped stop_distance. **Floor: TP distance >= 0.50%.**
  (At the 0.50% stop floor, 1.8R = 0.90%, well clear of the floor and ≥ 3.5× round-trip fees.)
- Entry D: TP = range_mid, with TP distance ≥ 0.25% of price (else SKIP; see Entry D).

## Runner-capture exit (v08 — trend trades A/B/C only; retained, still untested)

Active profit-protection so a winning trend is not handed back to a flat time-stop:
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

- **Fee-survival progress cut: at 10 completed 1m bars after entry, if unrealized gain has NOT reached
  +0.5R (so the +1R lock/trail is not active), close at market** (trade_close), then poll until flat.
- **25-bar backstop:** if a position is still open at 25 completed bars, close at market, then poll.
- Entry D (fade): **12 completed 1m bars** — close at market, then poll until flat.

## Session-window rule

- Do NOT place a NEW entry once fewer than 2 full 1m bars of runtime remain — i.e., no new entry on
  the bar at/after anchor+3480 (the 09:58 bar) through session end. NOTE (v09): because Entry B now
  needs a confirmation bar R+1, an Entry-B reclaim bar R must occur no later than anchor+3360 (the
  09:56 bar) for its R+1 entry to be inside the window. Managing an already-open position continues
  normally (brackets, runner-trail, reverse-cross / range-break, time-stops, session-end flatten).

## Position Sizing (margin-aware cap)

- risk_usd = 2% * current balance (from trade_status)
- stop_distance = clamped |entry − stop| in USD per 1 BTC (trend floor 0.50%; Entry-D floor 0.30%)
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
  fade, or stop > 0.70%, or fee floors unmet, or anti-extension/exhaustion veto, or the Entry-B
  confirmation bar fails). No martingale, no revenge trading. Do not modify this strategy mid-session.

## Known Limitations (revisit next session)

- The reclaim-confirmation bar (v09 headline) is the central bet — watch whether it (a) actually
  prevents the instant-fail reclaims, and (b) doesn't filter out so many entries that the session goes
  to 0 trades in a genuinely trending hour (the cost of "trade less"). It also costs ~1 bar of entry
  price; measure the slippage.
- a2 0.05% is a tighter estimate — confirm it doesn't make the trend gate unreachable on 1m (a1 still
  carries branch-a, and branch-b is independent). If 0 trend setups arm all session, a2 is too tight.
- The 0.50% stop floor narrows the tradeable band to 0.50%–0.70%; watch that legitimate tighter-stop
  setups aren't all widened to a 0.50% stop they don't deserve (over-wide stop = smaller size, same
  2% risk, but a worse entry-relative stop location).
- Entry D's v09 activation math: a near-cap range (~0.60% width) is now fadeable, but fee-in-R ~0.50R
  at the 0.30% stop is high — if it arms, scrutinise whether the realised fade actually clears fees.
  Still zero realised fade data after 3 versions.
- The v08 runner-trail remains untested (no v08 trade reached +1R) — its EMA9-trail buffer (0.05%) and
  the +1R lock are still first estimates.
- Single timeframe; no higher-TF confirmation to separate chop from trend — the root cause behind
  7-of-8 sessions being chop-dominated. Still the biggest unaddressed structural gap.

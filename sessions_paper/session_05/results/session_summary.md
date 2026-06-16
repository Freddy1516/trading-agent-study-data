# Session 05 — Summary (Paper Track)

- **Session number:** 05 (continuation; fifth paper session)
- **Symbol / timeframe:** BINANCE:BTCUSDT, 1-minute
- **Strategy used:** EMA9/EMA21 Trend-Follow + Continuation/Breakout **v05** (snapshot `../strategy/strategy_v05.md`)
- **Start time:** 09:00 Europe/Berlin — anchor bar unix **1781593200** (= 07:00 UTC, 2026-06-16; = session_04 anchor + 86400)
- **End time:** 10:00 Europe/Berlin — bar unix **1781596800** (anchor+3600)
- **Runtime:** 60 minutes of market/bar time (measured from exchange bar timestamps; OS clock unreliable)
- **Starting balance:** $1000.00 (trade_reset, confirmed via trade_status; 0.075%/side commission, 10:1 leverage, $100 margin buffer)
- **Ending balance:** $982.35 (trade_status; broker = source of truth)

## Session objective result
- **Net P&L:** −$17.65 (**−1.77%**)
- **+5% target:** **MISSED**
- **1 trade taken** (the first realised trade since session_02). Capital mostly preserved; profit objective not met. This is the first paper session in which v05's widened entries actually produced a fill — and the first realised data point for the rebuilt gate.

## Number of trades
- **1 filled** — T1, an Entry-A short. **0 wins / 1 loss**, win rate 0%.
- **R:** avg −0.78R, best −0.78R, worst −0.78R (single trade).
- **Max drawdown:** ≈ −1.77% (intratrade equity low ≈ −1.51% on unrealised −$10.8; the close locked in −1.77% incl. fees).
- **Entry B / Entry C:** still no realised data — neither armed with a gate-pass this session (see Trade review).

## Market conditions
- **A violently whippy opening followed by ~40 min of mean-reverting range chop.** In the first 18 minutes BTC printed FOUR large single-bar impulses, EVERY one of which fully reverted:
  - 09:00–09:02 **−84pt** breakdown (66460→66378) → bounced.
  - 09:07–09:08 **+108pt** rip (66412→66520, incl. a +83 expansion bar) → pulled back.
  - 09:12 **−78pt** breakdown (66460→66381, broke the 66378 low) → bounced (this was T1's entry bar).
  - 09:18 **+64pt** rip (66414→66478) → reverted.
- From ~09:20 to 10:00 the tape settled into a **66300–66478 range** (mostly 66300–66408), with volatility contracting to 5–20pt bars and tiny volume. Every probe of the range extremes (66318/66300 lows; 66426/66478 highs) **reverted within 1–2 bars** — including a 66314-low fakeout at 09:30 (wicked to 66314.7, closed back at 66368) and a 09:40 coil-break up that reversed instantly. No sustained directional leg printed the entire hour.
- Net over the hour: 66432 (09:00 close) → 66362 (10:00) ≈ −0.1%. A textbook mean-reverting / range regime.

## Strategy used
- **v05** = a rebuild of v04's regime gate plus a new entry, to fix the "gate is anti-correlated with the pullback it gates" defect that produced three straight 0-trade sessions:
  1. Gate measured **OFF the trigger bar** — branch-a passes on (a1) EMA21 slope INTO the pullback (3-bar window ending 2 bars before trigger) OR (a2) live EMA9–EMA21 separation ≥ 0.06%.
  2. Dropped branch-b's EMA9-direction sub-test.
  3. Branch-b denominator → MEDIAN range of prior 10 bars, multiple 1.8×→1.5×.
  4. NEW **Entry C** (no-retrace flag-break continuation).
  5. Looser Entry-B EMA9-touch tolerance (0.05% of price).
  - Unchanged: Entry A, fee-survival stop floor 0.35%/0.70% cap, TP 1.8R, reverse-cross exit, 25-bar time-stop, 2% risk, 10× leverage, margin-aware sizing, session-window rule, mandatory velocity-test mapping.

## Trade review
- **T1 — Entry A SHORT, 09:12 trigger / filled 09:13.** Fill 0.08608 BTC @ 66352.41 (29pt better than the 66381.56 trigger close). SL 66613.90 (0.35% fee-survival floor; widened beyond the structural 66502), TP 65963.35 (1.8R). Exited at market on the **reverse-cross** at 09:18 ≈ 66440. **Realised −$17.65 NET (−0.78R).**
  - **Signal quality:** correct by the rules — a fresh EMA9<EMA21 bear cross on a −78pt expansion bar (range 78 ≥ 1.5×median) that BROKE the prior 66378 swing low, with a decisive bottom-third close and RSI 41. Of the day's signals this was the *most* structurally legitimate (a break of structure, not a range oscillation). Taking it was the right call: passing it up would have repeated the over-caution that gave three 0-trade sessions, and the protocol explicitly says to take rule-valid setups.
  - **Outcome:** the −78pt impulse fully reverted within ~5 bars (66381 → 66318 briefly in favour, then +64 back through both EMAs) — the *same single-bar-reversal pattern* that hit every other impulse this hour. The reverse-cross cut it promptly at −0.78R rather than letting it run to the −1R stop. Good management of a losing trade.
  - **Fee drag persists:** ~$8.6 round-trip fees ≈ 0.38R of the 0.78R loss — i.e. the price-only move was only ≈ −0.40R. Even at the widened 0.39% stop, fees are ~half the loss. The fee-survival design works as intended (keeps a stop-out near −1R rather than −2.3R like v02), but fees still dominate small adverse moves.
  - **Sizing nuance:** the better-than-intended fill widened the distance to the fixed stop to 0.39%, so realised price-risk was ~$22.5 vs the intended $20 (2%) budget — a ~0.25% overage from favourable slippage, not oversizing. Recorded honestly; not material.

## Risk review
- **Hard limits respected:** max one position, 2% risk target (actual ~2.25% on T1 due to favourable-fill slippage — a minor, non-deliberate overage to flag), no martingale, **no revenge trade** after the loss (the most important discipline call — I stood flat through 40 min of tempting chop rather than trying to "win it back").
- **Reverse-cross worked as the primary cut:** exited at −0.78R, well inside the −1R catastrophe stop. The wide fee-survival stop never came into play, exactly as designed.
- **Max drawdown ≈ −1.77%** — small, controlled. Capital preservation was fine; the miss was on the profit objective, which in this regime would have required either luck on T1 or trading the chop (negative-EV).
- **Risk grade: clean.** The single loss was a rule-valid entry in a hostile regime, cut correctly. No undisciplined behaviour.

## Weaknesses (exposed this session)
1. **The regime gate still has no "regime-type" filter.** v05's branch-b (the only branch that ever passes on 1m — see #2) fires on exactly the violent single-bar impulses that, in a mean-reverting regime, immediately revert. So the gate's one usable branch is structurally biased toward **buying tops / selling bottoms in chop.** T1 is the proof: a textbook branch-b short that got whipsawed. The gate filters *direction strength of one bar* but not *whether the regime trends or reverts*.
2. **Branch-a thresholds are effectively unreachable on 1m BTC.** a1 (EMA21 slope ≥ 0.03%/3 bars) and a2 (EMA9–EMA21 separation ≥ 0.06%) NEVER passed all session — the 21-period EMA simply doesn't move/separate that much on a 1-minute chart even during real legs (max separation observed ≈ 0.03%). So branch-a is dead weight and branch-b carries 100% of the gate — the opposite of the intended "trend branch primary, breakout branch secondary."
3. **The gate misses steady grinds AND catches reverting spikes — worst of both** (first seen at 09:23: a clean −74pt/3-bar grind down with a valid Entry-C structure, blocked because the bars were 33–41pt, under branch-b's ~52pt, and branch-a was unreachable). So the strategy can only ever take the violent reverting bars, never the calmer real moves.
4. **Feed-burst vs closed-bar timing.** Twice (the 09:01 bear cross, the 09:08 bull-cross/expansion bar) a clean Entry-A signal went stale because the feed advanced 2–3 bars between polls and the trigger bar was already superseded by the time it closed. Tighter polling helps but the structural issue is that expansion-bar triggers are only confirmable after they close, by which point price has often moved on.
5. **Entry B and Entry C STILL have no realised data after five sessions** — neither armed with a simultaneous gate-pass (branch-a never passes; branch-b needs an expansion bar that a *pullback/flag* by definition usually isn't). The v05 decoupling helped conceptually but the unreachable a-branch thresholds neutered it.

## Improvements for the next session (hypotheses to test in v06)
1. **Add a regime classifier and make it gate-direction, not just bar-strength.** Before taking any branch-b breakout, require evidence the regime is *trending not reverting* — e.g. (a) the prior N impulses did NOT fully retrace (track whether the last 1–2 expansion bars held >50% of their range after 2 bars), or (b) require **2 consecutive same-direction closes beyond the trigger** (a follow-through bar) before entering, so a single-bar spike that reverts can't trigger. This directly targets T1's failure mode and the whole session's character.
2. **Recalibrate branch-a to values 1m EMAs actually reach,** or replace it. Measured reality this session: EMA9–EMA21 separation maxed ≈ 0.03% and 3-bar EMA21 slope ≈ 0.02% even on real legs. Lower a2 to ~0.025–0.03% and a1 to ~0.015–0.02%, OR swap to a faster structural trend read (e.g. slope of EMA9, or higher-timeframe 5m EMA stack) so branch-a can actually contribute instead of leaving branch-b to carry everything.
3. **Lower branch-b's multiple and/or anchor it to ATR,** so steady grinds (33–41pt bars vs a ~25–30pt median) can participate, not only violent 78–91pt spikes. Combined with #1 (follow-through requirement), this widens participation without re-admitting the reverting-spike traps.
4. **Consider a range/mean-reversion sub-mode.** In a diagnosed range (which dominated this hour and sessions 02–04), the EV is in *fading the extremes*, not chasing breakouts. A small, optional "fade a rejected range-extreme back toward the mid" entry (with a tight stop beyond the extreme) would have been the profitable read of today's tape. This is a bigger design step — flag for evaluation.
5. **Keep:** the off-trigger-bar gate concept (right idea, wrong thresholds), the fee-survival stop floor + reverse-cross (cut T1 cleanly at −0.78R), margin-aware sizing, session-window rule, velocity-test mapping (re-confirmed REVERSED again this session). And keep **taking the rule-valid setups** — the problem is the gate's regime-blindness, not the decision to participate.

## Strategy changes made before the session (v04 → v05)
1. **Regime gate rebuilt to measure OFF the trigger bar** (branch-a = pre-pullback EMA21 slope OR live EMA separation), fixing v04's gate↔pullback anti-correlation. *(Conceptually correct, but the a-branch thresholds proved unreachable on 1m — never passed; finding for v06.)*
2. **Dropped branch-b's EMA9-direction sub-test.** *(Removed one of the two false vetoes; fine.)*
3. **Branch-b denominator → median (was mean), 1.8×→1.5×.** *(Helped marginally; branch-b passed once, on T1's 78pt bar.)*
4. **Added Entry C (no-retrace flag-break).** *(No fill — never got a simultaneous gate-pass; still unvalidated.)*
5. **Looser Entry-B EMA9-touch tolerance (0.05%).** *(Armed the pullback structure once at 09:05, but the reclaim bar didn't satisfy the gate; no fill.)*

## Headline
A whippy-then-range hour — **$1000.00 → $982.35, −1.77%, +5% target MISSED, 1 trade (0W/1L, −0.78R)** — that finally produced v05's first fill and the first realised data for the rebuilt gate. The session's decisive finding: **the regime gate filters one-bar strength but not regime type**, so its only ever-passing branch (branch-b expansion) fires precisely on the violent single-bar impulses that, in a mean-reverting tape, immediately revert — which is exactly how T1 (a textbook, structure-breaking Entry-A short) got whipsawed for −0.78R (≈0.38R of it fees). Branch-a's slope/separation thresholds proved physically unreachable on 1m (EMAs never separated past ~0.03%), so it contributed nothing and branch-b carried the whole gate. Top v06 fix: add a trend-vs-revert regime classifier and a follow-through (2nd-bar confirmation) requirement so single-bar reverting spikes can't trigger, recalibrate branch-a to values 1m EMAs actually reach, and consider a range-fade sub-mode for the chop regime that has now dominated 4 of 5 sessions. Risk management was clean throughout: one rule-valid entry, cut promptly on the reverse-cross at −0.78R, and a disciplined no-revenge stand-aside through 40 minutes of tempting chop.

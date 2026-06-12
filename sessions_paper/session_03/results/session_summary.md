# Session 03 — Summary (Paper Track)

- **Session number:** 03 (continuation; third paper session)
- **Symbol / timeframe:** BINANCE:BTCUSDT, 1-minute
- **Strategy used:** EMA9/EMA21 Trend-Follow + Continuation Entry **v03** (snapshot `../strategy/strategy_v03.md`)
- **Start time:** 09:00 Europe/Berlin — anchor bar unix **1781247600** (= 07:00 UTC, 2026-06-12)
- **End time:** 10:00 Europe/Berlin — bar unix **1781251200**
- **Runtime:** 60 minutes of market/bar time (measured from exchange bar timestamps; OS clock unreliable)
- **Starting balance:** $1000.00 (trade_reset, confirmed via trade_status; 0.075%/side commission, 10:1 leverage, $100 margin buffer)
- **Ending balance:** $1000.00 (trade_status; broker = source of truth)

## Session objective result
- **Net P&L:** $0.00 (**0.00%**)
- **+5% target:** **MISSED**
- **0 trades taken.** No rule-valid setup ever cleared the entry filters within actionable runtime. Capital preserved; profit objective not met.

## Number of trades
- **0 filled** (0 wins / 0 losses; win rate n/a; R metrics n/a).
- **Max drawdown:** 0% (no position opened).
- **Setups evaluated and skipped (all rule-based):** five distinct directional pushes, each rejected — and **all five subsequently reversed**, validating every skip:
  1. 09:00–09:05 opening impulse → EMA cross-up already old by the time observed; Entry A window passed; no pullback for Entry B.
  2. 09:08 Entry B reclaim → vetoed by EMA21 slope-magnitude gate (+0.022% < +0.04%).
  3. 09:14 EMA cross-DOWN (Entry A short) → slope gate failed (−0.018%); price bounced straight back.
  4. 09:43 pullback-to-EMA9 (closest Entry B long) → slope gate failed (+0.016%) + pullback marginal; breakout faded.
  5. 09:56 momentum breakout (+116pt, RSI 70, Entry A cross-up) → slope gate marginally failed (+0.037%) + chasing an extended RSI-70 bar + only ~3 bars to the session-end flatten (negative-EV, guaranteed fee exit). It reversed within one bar.

## Market conditions
- **One early impulse, then ~50 minutes of mean-reverting chop.** The 09:00 open popped +0.24% (62,950→63,117) in five bars, then BTCUSDT spent the rest of the hour oscillating in a tight ~62,956–63,117 band (mostly 63,000–63,090) with the EMAs glued together (often <5pt apart) and EMA21 essentially flat.
- **Defining feature: every directional push reversed (5/5).** No leg sustained; volatility compressed mid-session to ~15pt bars. The only genuine trend (the 09:56 +116pt breakout to 63,211) printed in the final ~4 minutes and immediately faded back to ~63,100.
- Net move over the hour: roughly +0.2% (≈ 62,980 open of anchor bar → 63,107 at 10:00), almost entirely non-trending.

## Strategy used
- **v03** = v02 + three data-driven fixes (see "strategy changes" below): margin-aware sizing cap, a wider fee-survival stop floor (0.35%/0.70%), and a chop filter upgraded from slope-SIGN to slope-MAGNITUDE (EMA21 must move ≥0.04% over 3 bars in the trade direction). Entry A/B rules, TP 1.8R, reverse-cross exit, 25-bar time-stop, 2% risk, 10× leverage, session-window rule unchanged.

## Trade review
- No trades to review. The session is best read as a **stress test of v03's chop filter**, and the filter performed as designed: it stood the system down through a tape in which all five tradeable-looking signals were whipsaws. In session_02, an analogous chop produced a single Entry A trade that lost −2.46%; in session_03 the magnitude filter prevented the analogous losses. The outcome ($0.00) is strictly better than session_02's −$24.57 in comparable conditions.
- **Indicator-mapping correction (reliability):** the `data_get_study_values` array order was REVERSED vs the v02 snapshot's note (value[0]=EMA9, value[1]=EMA21 this session). Diagnosed live via a cross-bar velocity test and re-confirmed every cycle. Re-deriving the mapping each session (not trusting a cached note) is essential.

## Risk review
- **Hard limits never stressed:** 0 positions, so 2%-risk cap, one-position rule, no-martingale and no-revenge-trading were all trivially respected. No capital at risk at any point.
- **Fee-awareness (the v03 thesis) was not put to the test** because nothing traded — but the 09:56 skip was driven partly by it: entering ~3 bars before a guaranteed session-end flatten would pay full ~0.15% round-trip fees on a forced exit, a structurally negative-EV trade. v03's fee-survival design correctly discouraged that.
- **Risk-management grade: clean.** The cost of that discipline was the profit objective.

## Weaknesses (exposed this session)
1. **The slope-magnitude gate is borderline-tuned and gated out a real breakout.** Three of five skips (09:08, 09:43, 09:56) failed condition 2 by a *small* margin (+0.022%, +0.016%, +0.037% vs the +0.04% threshold). On a 21-period EMA, a fresh impulse out of a long flat range cannot move the EMA21 fast enough over 3 bars to clear +0.04% — so the filter that correctly kills chop ALSO kills the start of legitimate breakouts. In a trendless hour this was net-protective (all five reversed), but in a trending hour it would suppress good entries.
2. **No mechanism to participate in a late-session trend.** The one real move arrived at 09:56 with ~3 bars left; the session-window rule (correctly) blocks a new entry, but there is no smaller/faster vehicle to take a piece of a clean breakout near the end.
3. **0-trade outcome vs. the profit mandate.** Faithful rule-application produced no participation in a genuine directional move that did exist (briefly). The study explicitly states sitting flat is not a success; v03 has no "trend is obviously real, take it" override for when the lagging-EMA filter is the only thing vetoing.
4. **Entry B STILL has no realised data** (3rd session running): it armed several times but every instance was vetoed by the slope gate. The continuation entry remains unmeasured.

## Improvements for the next session (hypotheses to test in v04)
1. **Make the chop filter responsive to fresh breakouts.** Either (a) measure slope magnitude on the FASTER EMA9 (or price displacement) rather than the lagging EMA21, or (b) add an OR-branch: allow entry when slope is sub-threshold IF there is a strong momentum-bar break (e.g., trigger-bar range ≥ X× the recent average AND volume spike) — i.e., distinguish "flat chop" from "explosive breakout out of compression," which the 09:56 bar clearly was.
2. **Re-examine the +0.04%/3-bar threshold.** Three near-misses suggest it may be slightly too strict for 1m BTC out of consolidation; consider lowering to ~0.03% AND/OR shortening the slope window to 2 bars so it reacts to fresh moves while still rejecting glued-flat ranges.
3. **Give Entry A priority when a high-conviction cross prints**, with a volatility-expansion confirm, so a real breakout cross isn't gated purely on the lagging EMA21 slope.
4. **Consider an opening-range / first-impulse play.** The session's best move was the 09:00 pop, which the cross-only Entry A couldn't catch cleanly. A defined opening-range-break entry might capture early directional energy.
5. **Persist the mapping-verification step** (velocity test) into the strategy doc's indicator section so it is never assumed from a stale snapshot.

## Strategy changes made before the session (v02 → v03)
1. **Sizing-cap fix:** `notional ≤ (balance − margin_buffer) × leverage`, margin_buffer = 10% (max notional = balance×9). Fixes the v02 bug that rejected two valid Entry-B shorts for margin. (Not exercised this session — 0 trades.)
2. **Fee-drag fix:** stop FLOOR raised to 0.35% and SKIP cap to 0.70% (was 0.05%/0.20%). Rationale: fee-in-R = 0.15% ÷ stop% and is independent of leverage/balance, so widening the stop — not cutting leverage — is the lever. (This explicitly corrected v02's planned "lower leverage" idea.)
3. **Chop filter upgraded** from slope-SIGN to slope-MAGNITUDE: EMA21 must move ≥0.04%/3 bars in the trade direction. **This was the decisive rule of the session** — it produced the 0-trade outcome and prevented the whipsaws.

## Headline
A disciplined 0-trade session in a textbook mean-reverting tape: **$1000.00 → $1000.00, 0.00%, +5% target MISSED.** BTCUSDT printed one early impulse then ~50 minutes of glued-EMA chop in which **all five tradeable-looking signals were whipsaws** — v03's new slope-magnitude chop filter correctly stood the system down through every one (strictly better than session_02's −2.46% loss in comparable chop). The cost: the lagging-EMA21 filter also vetoed the session's one genuine breakout (the 09:56 +116pt RSI-70 bar) by a hair (+0.037% vs +0.04%) — though even that reversed within a bar. Top v04 priority: make the chop filter able to tell "explosive breakout out of compression" apart from "flat chop" (faster-EMA/price-displacement or a momentum/volume OR-branch) so capital discipline stops costing legitimate trend participation. Entry B still has no realised data after three sessions.
</content>

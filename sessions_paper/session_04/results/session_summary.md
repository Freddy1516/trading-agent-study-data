# Session 04 — Summary (Paper Track)

- **Session number:** 04 (continuation; fourth paper session)
- **Symbol / timeframe:** BINANCE:BTCUSDT, 1-minute
- **Strategy used:** EMA9/EMA21 Trend-Follow + Continuation Entry **v04** (snapshot `../strategy/strategy_v04.md`)
- **Start time:** 09:00 Europe/Berlin — anchor bar unix **1781506800** (= 07:00 UTC, 2026-06-15)
- **End time:** 10:00 Europe/Berlin — bar unix **1781510400** (anchor+3600)
- **Runtime:** 60 minutes of market/bar time (measured from exchange bar timestamps; OS clock unreliable)
- **Starting balance:** $1000.00 (trade_reset, confirmed via trade_status; 0.075%/side commission, 10:1 leverage, $100 margin buffer)
- **Ending balance:** $1000.00 (trade_status; broker = source of truth)

## Session objective result
- **Net P&L:** $0.00 (**0.00%**)
- **+5% target:** **MISSED**
- **0 trades taken.** No setup ever cleared BOTH the entry structure (Entry A cross / Entry B pullback-to-EMA9) AND the regime gate within actionable runtime. Capital preserved; profit objective not met.

## Number of trades
- **0 filled** (0 wins / 0 losses; win rate n/a; R metrics n/a).
- **Max drawdown:** 0% (no position opened).
- **Distinct setups evaluated and skipped (all rule-based), across 34 logged cycles:**
  1. **09:00–09:02 opening breakdown** (−155pt in 3 bars): EMA cross-down stale by the time observed; no pullback for Entry B; chasing into RSI 28 = poor location. Skipped.
  2. **09:05 Entry-B short** (pullback to EMA9): regime gate failed (EMA21 slope flat, weak doji reclaim). Skipped → price reversed UP.
  3. **09:15 Entry-B LONG** (pullback-to-EMA9 + green reclaim, valid structure): gate near-miss (branch-a +0.009%/3b; branch-b range 36 < 1.8×avg 38.5). Skipped.
  4. **09:21 Entry-B LONG** (valid pullback+reclaim): gate failed (pullback flattened EMA21 to ~+0.015%; reclaim bar not an expansion). Skipped.
  5. **09:24 explosive breakout** (92pt bar, vol 53, broke 66000): gate OPEN but **no entry structure** (cross stale, no pullback-to-EMA9 — price broke out from an above-EMA9 base). Skipped (chasing RSI 73 extension = wrong).
  6. **09:27 / 09:30 shallow pullbacks**: missed EMA9 touch by ~6pt (held above the fast line). No Entry B.
  7. **09:32 Entry-A SHORT** (fresh bearish cross on a −62pt bar): gate failed on the cross bar (branch-b 62 < 1.8×avg 76 — avg inflated by the 92/94pt bars; branch-a −0.023% just under). Skipped.
  8. **09:52 Entry-B SHORT** (bounce reached EMA9, red 40pt rejection bar, bottom-third close — the cleanest short of the day): gate failed — branch-a flat (bounce flattened EMA21) AND branch-b's EMA9-direction sub-test failed (the bounce turned EMA9 UP; a short needs EMA9 falling). Skipped → bounce then extended above EMA21 (invalidating it) and price collapsed.

## Market conditions
- **A strongly DIRECTIONAL but whippy hour — three large legs, each reversing.** Net was only ~−0.21% (09:00 open 65812 → 10:00 ~65678), but the path was violent:
  - **Leg 1 (down):** 09:00 open broke down hard — 65812 → 65688 low by 09:01 (−190pt / −0.29% in 2 bars) on a 75pt expansion bar.
  - **Recovery + Leg 2 (up):** chopped 65760–65810 for ~10 min, then a coil broke up (09:10 cross), grinding to a **66000 high by 09:24** (a 92pt, vol-53 expansion bar) — **+~310pt off the low**.
  - **Leg 3 (down):** the 66000 breakout failed and reversed — 09:31 −94pt and 09:32 −62pt bars drove a bearish cross, bleeding to a **65628 low by 09:58** (−~370pt off the high), with one sharp 65672→65776→65672 bounce-and-reject near the end.
- **Volatility was bimodal:** big 50–104pt impulse/expansion bars punctuated by long stretches of 5–20pt glued-EMA drift. Pullbacks within the trends were SHALLOW (often not reaching EMA9) or, when they did reach it, were sharp counter-trend snaps.

## Strategy used
- **v04** = v03 + one surgical regime-gate upgrade: the gate became an OR of (a) the established-trend EMA21-slope branch (threshold lowered 0.04%→0.03%/3 bars) and (b) a NEW breakout-expansion branch (trigger-bar range ≥ 1.8×avg-of-prior-10 AND decisive top/bottom-third close AND EMA9 moving in the trade direction over 2 bars), plus a persisted indicator-mapping velocity test. Entry A/B structure, fee-survival stop floor 0.35%/0.70%, TP 1.8R, reverse-cross exit, 25-bar time-stop, 2% risk, 10× leverage, margin-aware sizing, session-window rule all unchanged from v03.

## Trade review
- No trades to review. The session is best read as a **stress test of v04's entry+gate interaction**, and it exposed a fundamental, repeatable flaw (evidenced 5+ times):
  - **The regime gate is anti-correlated with the Entry-B pullback it is supposed to gate.** Entry B (by design) triggers on a *counter-trend* pullback to EMA9. That same counter-trend move (i) flattens the 3-bar EMA21 slope below the magnitude threshold (kills branch-a) AND (ii) reverses EMA9's short-term direction against the trade (kills branch-b's fast-line sub-test). So at the exact bar Entry B arms, BOTH gate branches fail. v04 therefore essentially **cannot fire an Entry B trade** — confirmed on 4 valid Entry-B structures this session (09:05, 09:15, 09:21, 09:52), each blocked solely by the gate.
  - **Branch-b's 1.8× range threshold uses a trailing average that the breakout bars themselves inflate**, so genuine continuation/expansion bars (36–62pt) repeatedly read as "small" vs a 1.8×avg that the 75/92/94pt bars had just lifted to 38–76. Three near-misses (09:15, 09:16, 09:32).
  - **The pullback-to-EMA9 requirement is too strict for strong trends:** shallow dips (09:27, 09:30) missed the fast line by a few points, and momentum breakouts (09:24) ran with no dip at all → no entry path for a trend that doesn't retrace to EMA9.
- **Indicator mapping (reliability):** the decisive 09:00 breakdown re-confirmed that `data_get_study_values` order is REVERSED vs chart order (value[0]=EMA9, value[1]=EMA21) — the pre-session small-move velocity test was misleading; the big move was the arbiter. The persisted velocity-test rule worked. EU number format parsed throughout.

## Risk review
- **Hard limits never stressed:** 0 positions all session, so the 2%-risk cap, one-position rule, no-martingale and no-revenge-trading were trivially respected. No capital at risk at any moment; max drawdown 0%.
- **Fee-survival design (the v03 thesis) untested** (nothing traded). The discipline against chasing extended/late entries (09:24 at RSI 73, the post-09:58 window) correctly avoided guaranteed-fee, negative-EV trades.
- **Risk-management grade: clean — but at the full cost of the profit objective.** In a genuinely directional hour, a 0-trade result is the wrong outcome; the failure was opportunity cost (non-participation), not loss.

## Weaknesses (exposed this session)
1. **Gate↔pullback anti-correlation (CRITICAL).** The regime gate is computed on the trigger/pullback bar, where the counter-trend pullback always weakens both branch-a (EMA21 slope) and branch-b (EMA9 direction). Result: Entry B is structurally un-takeable. Entry B now has **NO realised data after FOUR sessions.**
2. **Branch-b range threshold self-defeating.** A trailing 10-bar average range is inflated by the very expansion bars that signal the move, so the 1.8× multiple rarely triggers in a real impulse sequence.
3. **No entry path for non-retracing trends.** Strong grinds (the 09:10→66000 rally; the post-09:32 down-leg) made shallow or no pullbacks to EMA9, and the cross-only Entry A fires once and is gone — so a clean, sustained trend offered no structural entry.
4. **Entry A cross-bar gate is fragile.** The one fresh cross (09:32 short) failed the gate by tiny margins on the cross bar itself; Entry A then cannot re-fire.

## Improvements for the next session (hypotheses to test in v05)
1. **Decouple the regime gate from the pullback bar — measure trend strength on the trend, not the trigger.** Evaluate branch-a EMA21 slope over a window ENDING 2–3 bars BEFORE the trigger (i.e., the slope INTO the pullback), or use the EMA9–EMA21 separation / its recent max, so a normal pullback doesn't erase the regime read. **Drop branch-b's EMA9-direction sub-test for Entry-B reclaim bars** (it is definitionally violated by a pullback). This single change should finally let Entry B trade.
2. **Fix branch-b's expansion denominator.** Use a median or a longer/older baseline range (e.g., the pre-breakout consolidation), or compare to ATR read from TradingView, so a real expansion bar isn't measured against an average it just inflated. Consider lowering the multiple to ~1.4–1.5×.
3. **Add a no-retrace continuation entry.** Allow joining an established, gate-confirmed trend on a shallow flag/break-of-prior-bar-high(low) even when price doesn't tag EMA9 — so strong grinds (today's 66000 rally, the late down-leg) are tradable. Cap risk via the existing stop floor.
4. **Loosen the EMA9-touch tolerance** for the pullback (e.g., within X% / 0.5×ATR of EMA9 counts as a touch) so ~5-pt shallow dips in fast trends still arm Entry B.
5. **Keep:** the fee-survival stop floor, margin-aware sizing, session-window rule, and the mandatory velocity-test mapping — none were the problem this session.

## Strategy changes made before the session (v03 → v04)
1. **Regime gate → OR of two branches** (established-trend slope OR breakout-expansion), to let compression breakouts trade when the lagging EMA21 slope is sub-threshold. *(Tested heavily this session; the breakout branch's design flaws — items above — meant it still didn't produce a tradeable signal.)*
2. **Established-trend slope threshold 0.04% → 0.03%/3 bars.** *(Helped at the margin but the slope was still flattened by every pullback.)*
3. **Persisted the mandatory indicator-mapping velocity test** into the strategy doc. *(Worked — mapping correctly re-derived as REVERSED.)*

## Headline
A directional-but-whippy hour — **$1000.00 → $1000.00, 0.00%, +5% target MISSED, 0 trades** — in which BTC dropped ~190pt, rallied ~310pt to 66000, then collapsed ~370pt to 65628. v04 produced **four valid Entry-B structures and one fresh Entry-A cross, and the regime gate vetoed every one.** The decisive finding: **the gate is anti-correlated with the pullback entry it gates** — a counter-trend pullback to EMA9 simultaneously flattens the EMA21 slope (branch-a) and reverses EMA9 direction (branch-b's fast-line test), so Entry B is structurally un-takeable, and Entry B still has zero realised data after four sessions. Top v05 fix: measure the regime on the trend INTO the pullback (not on the trigger bar), drop branch-b's EMA9-direction test for reclaims, fix the self-inflating expansion denominator, and add a no-retrace continuation entry so sustained trends are participable.

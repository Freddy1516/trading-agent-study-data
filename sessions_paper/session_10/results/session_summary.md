# Session 10 — Summary (Live Paper Trading, BINANCE:BTCUSDT 1m)

- **Session number:** 10
- **Date:** 2026-06-23 (Europe/Berlin)
- **Strategy version:** v10 (snapshot: strategy/strategy_v10.md)
- **Start time:** 09:00 Berlin — anchor bar unix 1782198000 (09:00 open 62,936.01)
- **End time:** 10:00 Berlin — anchor+3600 = 1782201600
- **Runtime:** 60 minutes of market/bar time (measured from the 09:00 open bar via exchange bar timestamps; OS clock not used)
- **Starting balance:** $1000.00 (trade_reset; confirmed via trade_status)
- **Ending balance:** $994.56 (trade_status, NET of fees)

## Session objective result
- **Net P&L: −$5.44 = −0.54%.** **Target +5%: MISSED.**
- Account never traded green on a closing basis after the entry fee; intratrade equity low ≈ $993.3 (≈ −0.67%).

## Trades
- **Count: 1** (T1). Wins: 0. Losses: 1. **Win rate: 0%.**
- **Avg R: −0.28. Best: −0.28R. Worst: −0.28R.**
- **Max drawdown: ≈ −0.67%** (intratrade equity trough while T1 open; closed −0.54%).

| # | Dir | Entry (fill) | Exit | SL / TP | Size | Risk | P&L | R | Exit reason |
|---|-----|-------------|------|---------|------|------|-----|---|-------------|
| T1 | long (Entry B) | 63,043.46 | ~63,052 | 62,737 / 63,619 | 0.06344 BTC | $19.44 (1.94%) | −$5.44 | −0.28R | bar-10 progress cut |

## Market conditions
A two-regime hour, both hostile to a 1m fee-paying trend system:
1. **Open (09:00–09:06): dead-flat coil** — glued EMAs (separation collapsed to +0.0013%), 62,888–63,008, volume drying to ~1.5 BTC/bar. No trend, correctly no trades.
2. **One short trend leg (09:07–09:09): the coil broke up** — 62,934 → 63,095 (+161pt / +0.26%) on a volume spike (19.7 → 99 BTC). This was the **only genuine directional move of the session, and it was a SINGLE leg** — it topped at 63,095 (09:09) and never made a higher high thereafter.
3. **Rollover + ~50 min of mean-reverting whipsaw (09:10–10:00):** the leg faded back to chop, then the tape oscillated 62,872 ↔ 62,996 for the rest of the hour — every dip to the 62,874–62,888 shelf bought back, two violent single-bar spike-reversals (63,040 / 62,874), EMAs glued (sep mostly −0.005% to −0.03%, never reaching the 0.05% gate).

## Strategy used
v10 (EMA9/EMA21 trend-follow + continuation/breakout). Three v10 changes vs v09: (1) execution-latency slip tolerance (≤0.15R), (2) softened Entry-B confirmation to a pure HOLD test (R+1 close beyond EMA9), (3) Entry D (range-fade) removed.

## Trade review
**T1 — Entry B long, the session's one valid setup.** The coil broke up (09:07), the gate began to pass (branch-b then a1 slope), price pulled back to EMA9 (09:10), reclaimed green (R=09:11, 63,017), and held the reclaim on the confirmation bar (R+1=09:12, close 63,030 > EMA9 63,009 → v10 HOLD test passed). I entered at market on the 09:13 poll at **63,043.46** — a +13.5pt slip from the 63,030 trigger, **inside the 0.15R tolerance**, so per v10 I took it rather than passing (the exact fix for v09's "missed the trend live"). Risk held at **1.94%** (SL 62,737 kept to preserve OCO; under the 2% cap). The trade poked to a high of 63,095 (+51pt = **+0.17R**), never tagged +0.5R (63,196), stalled and faded; at 10 completed bars the **bar-10 progress cut** closed it at ~63,052 — gross price ≈ +$0.6 but the ~$6 round-trip commission made it **−$5.44 = −0.28R**. After my exit price kept dropping (to 62,990s/62,930s), confirming the cut was correct.
- **Root cause of the loss:** the entry was structurally **late in a one-leg trend**. The big move (62,934→63,095) mostly happened *before* the Entry-B reclaim+confirmation completed; by my 63,043 fill the leg's high (63,095) was only +52pt away and there was no second leg. The continuation framework assumes legs extend — this leg didn't. Fee-drag on a non-extending leg = a small scratch loss.

## Risk review
Clean and disciplined throughout. One position max; risk 1.94% (never increased); no martingale; no revenge trading. The bar-10 progress cut fired exactly on schedule and exited near flat-on-price before any reversal. The v10/v09 filter stack performed strongly on the **defensive** side — it correctly produced **NO TRADE** on every whipsaw the chop threw: the 09:04/09:09 vertical (Entry C pause-before-break guard), the 09:31 single-bar cross (follow-through filter), the 09:32 oversold flush short (anti-exhaustion RSI<35), and **three** chop pullback-shorts at 09:35/09:46/09:48 (the Entry-B confirmation bar — each reclaim reverted above EMA9 within a bar). Not one of these whipsaws was traded.

## Evidence on v10's three changes
1. **Slip tolerance (HEADLINE) — VALIDATED.** It got me into the one real trend (v09 would have passed on the drift). Execution was the fix it was meant to be; the loss was not an execution failure.
2. **Softened Entry-B HOLD test — no harm, still protective.** The winner's R+1 (63,030 ≥ 63,017) would have passed the old rule too, so the softening wasn't decisively tested on the entry side; but the three later chop shorts all *failed* even the softened test (reclaims reverted), so no instant-fail leaked through. No false-negative cost observed.
3. **Entry D removal — VINDICATED.** Chop ranges were ~0.19% wide (62,872–62,996) — exactly the sub-fee ranges Entry D could never profit from. Standing flat in chop was correct; no fade opportunity was missed.

## Weaknesses
- **The core structural problem is now sharp: the 0.50% fee-survival stop floor demands a ~+0.9% move to TP / +0.5% to +1R, but this 1m tape's trends are a SINGLE ~0.25% leg that stalls.** Even a correctly-identified, well-executed trend entry (T1) cannot reach its targets, so it books a fee-drag scratch (−0.28R). 9 of 10 sessions are chop/whipsaw-dominated; the one trend was one leg.
- **Continuation entries arrive late.** The pullback→reclaim→confirmation sequence (3+ bars) means entry lands near the leg's exhaustion in a tape where legs don't extend. The confirmation bar that protects against chop also guarantees a late trend entry.
- **Single timeframe.** No higher-TF context to tell a one-leg 1m pop from a sustained trend — the unaddressed root cause across all 10 sessions.

## Improvements for next session (v11)
1. **HEADLINE — make a caught leg bookable as a WIN before it stalls.** Add a fast partial/scratch: scale out (or fully exit) a fraction at a modest fixed gain (~+0.35–0.45% ≈ +0.7–0.9R at the 0.50% floor) and/or move to true breakeven+fees earlier (bar ~5 instead of bar 10) — so the one short leg the tape offers yields a small green instead of a −0.28R fee scratch. The 1.8R TP is unreachable on these legs and should be supplemented, not relied on.
2. **Add higher-TF (5m) trend context** to distinguish a sustained trend from a one-leg pop — only take continuation entries when the 5m stack/slope agrees; otherwise treat the 1m "trend" as a fade-prone blip. This is the long-deferred structural fix and is now the highest-value lever.
3. **Re-examine the late-entry problem:** consider allowing the earlier, faster trigger (Entry A on the fresh cross, or Entry C flag-break earlier in the leg) to fire with the slip tolerance, so entry isn't always at the leg's tail — paired with #1's fast partial to manage the lower-confirmation risk.
4. **Keep (worked):** the slip tolerance (got me in), the softened-but-still-protective Entry-B hold test, Entry-D removal, the full anti-chop filter stack (screened ~6 whipsaws cleanly), the 0.50% floor + fill-based sizing holding exactly ≤2% risk, the bar-10 progress cut (exited the scratch before it reversed), and the velocity-test indicator mapping.

## Strategy changes made before the session
v10 from v09 (documented in changelog before monitoring): (1) execution-latency slip tolerance ≤0.15R for single-trigger/confirmation entries; (2) softened the Entry-B confirmation bar to a pure HOLD test (R+1 must close beyond EMA9; dropped the "≥/≤ R close" clause); (3) removed Entry D (range-fade) after 4 versions of never arming + conclusive fee arithmetic. All hard risk limits unchanged.

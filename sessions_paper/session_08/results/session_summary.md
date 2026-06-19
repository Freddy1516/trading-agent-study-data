# Session 08 — Summary (BINANCE:BTCUSDT 1m, strategy v08)

- **Session number:** 08
- **Date:** 2026-06-19
- **Start time:** 09:00 Europe/Berlin (anchor bar 1781852400; O 62894.09 / C 62906.58)
- **End time:** 10:00 Europe/Berlin (bar 1781856000)
- **Runtime:** 60 minutes of market/bar time (measured from the exchange bar clock, not the OS clock)
- **Starting balance:** $1000.00 (trade_reset, USD, 0.075%/side commission, 10:1; confirmed via trade_status)
- **Ending balance:** $965.04 (broker, net of fees)

## Session objective result
- **Net P&L: −$34.96 (−3.50%).** Target +5%: **MISSED.** The account never traded green — every position lost.
- Max drawdown ≈ −3.5% (the closing balance was the session low; intratrade equity low ~$965–966 during T3).

## Trades (3 — all losses)
| # | Dir | Entry(fill) | Stop | TP | Exit | P&L | R | Exit reason |
|---|-----|-------------|------|----|----|-----|---|-------------|
| T1 | long | 62875.09 | 62654.95 | 63359.51 | ~62851 | −$9.38 | −0.54R | reverse_cross |
| T2 | short | 62771.15 | 62980.67 | 62278.09 | ~62783 | −$8.28 | −0.50R | time_stop (bar-10 progress cut) |
| T3 | short | 62528.40 | 62784.73 | 62084.34 | ~62655 | −$17.30 | −0.86R | reverse_cross |

- Wins 0 / Losses 3 / Win rate 0%. Avg R −0.63; best −0.50R; worst −0.86R.
- Cumulative realized −$34.96 (broker), all NET of fees.

## Market conditions
A violently mean-reverting, then whipsawing, hour with NO sustained trend that the system could ride. BTC opened ~62906, and over the hour produced: (a) a small up-leg into the open that immediately reverted (chopped T1), (b) ~25 min of glued-EMA chop in a ~62510–62830 band (chopped T2), (c) one genuine impulsive breakdown 09:33–09:38 (−166pt to 62504, the only real trend move) that ran vertically without a pullback then (d) fully reversed +148pt to 62685, then (e) reverted again to close ~62630. Net BTC −0.44% over the hour but via large two-way swings. EMAs were glued/near-crossing for most of the session (separation oscillated ±0.12%), the textbook chop/transition regime this study has documented across ~7 of 8 sessions.

## Strategy used
v08 (snapshot: strategy/strategy_v08.md) — EMA9/EMA21 trend-follow with Entry A/B/C + Entry D range-fade, plus the four v08 additions: runner-capture exit (breakeven+ at +1R, trail beyond EMA9), anti-extension/exhaustion filter on Entry B/C, fee-survival progress cut (+0.5R-by-bar-10), and pre-staged order params. Indicators read live, velocity-tested (EMA9=study[0], EMA21=study[1] this session). All HARD limits respected.

## Trade review
- **T1 (long, −0.54R):** A textbook Entry-B pullback-to-EMA9 reclaim on the 09:00 bar (the v07-winning pattern), in a fresh bullish stack (sep +0.053%, RSI 66.8), 2.2:1 R:R after a favorable fill. The reclaim FAILED within 3 bars — price fell back below EMA9 and decayed into glued-flat chop. Reverse-cross confirmed on the 09:10 closed bar; cut at bar 9 (~flat on price) for −0.54R, ~$7.5 of which was round-trip fees. Holding for confirmation (vs dumping at the 62809 low) was correct — it avoided selling the low.
- **T2 (short, −0.50R):** Entry-B short continuation on the 09:18–09:19 breakdown (gate a2 −0.048%, RSI 34.5). Flagged at entry as mirroring the sessions-05/06 losing pattern (shorting a flush into a reverting tape); the v08 anti-extension gate cleared it (only 0.11% below EMA21). It chopped 62724–62829 for 10 bars (3 failed down-legs), never reached +0.5R; the bar-10 progress cut closed it ~flat on price = −0.50R (fee-drag again).
- **T3 (short, −0.86R):** The BEST-located setup of the session — a clean EMA9-rejection (09:45 bar poked above EMA9 to 62578 then closed red below it) in a downtrend with RSI recovered to 35. It chopped flat at EMA9 for ~5 bars, then 09:50–09:51 RIPPED +148pt through BOTH EMAs (full bullish reversal). Cut on the confirming reverse-cross/thesis-break at ~62655 — well inside the wide 0.40%-floor stop — limiting the loss to −0.86R. Even good location couldn't beat the regime reversal.
- **The one real trend move (the −166pt 09:33–09:38 breakdown) was correctly NOT chased** (I was paced past the 62670 trigger; entering 75–140pt later into RSI 26 would have been the documented losing chase) — and it then fully reversed anyway, so even catching it cleanly would have required near-perfect exit timing.

## Risk review
- All HARD limits respected: max one position at all times; no martingale (size stayed 2%-targeted every trade); no revenge trading (each entry was independently rule-valid; sizing never increased after a loss). Stop cap (0.70%) never breached; fee-survival 0.40% floor applied on all three.
- T1/T2 fills slipped FAVORABLY and were kept (risk <2%). T3's favorable 6pt slip pushed implied risk to 2.05% with the pre-set SL, but the slip (0.025R) was below rule #4's 0.1R re-placement threshold so brackets were kept; effective risk was bounded far tighter by the reverse-cross.
- Max DD ≈ −3.5%, i.e., the full session loss; the account was never green. Losses were cut promptly and near −0.5R on T1/T2; only T3 reached −0.86R (a fast reversal), still well inside its stop.
- Process discipline: velocity-test indicator mapping done; one valid setup (the vertical breakdown) correctly skipped to avoid chasing; stood down in the final minutes when no rule-valid setup existed and runtime was too short.

## Weaknesses (what hurt)
1. **Fee-drag on flat trades remains THE dominant killer.** T1 and T2 were ~flat on price; ~$7.4 round-trip fees turned each into ≈−0.5R. This is the recurring study theme (sessions 02, 06, 07, 08). With ~$5k notional, the round trip is ~0.37R minimum, so any non-winner is ≤ −0.4R by construction.
2. **The trend gate keeps qualifying CHOP as "trend."** All three entries fired on marginal-separation impulses (a2 −0.048% to −0.096%) that were really chop/whipsaw legs, not sustained trends — and all three reclaims/continuations immediately failed/reverted. The gate filters one-bar strength, not regime persistence.
3. **The structural-stop → 0.40%-floor mismatch.** All three trades had tiny structural stops (0.04–0.13%) widened to the 0.40% floor, so entries sat at tight structure but risked 0.40% with TPs 0.72% away that chop never reached. The floor protects against fees but creates wide-risk/low-hit-rate trades in chop.
4. **The v08 additions had no positive trades to act on.** The runner-trail never engaged (no trade reached +1R); the progress cut and reverse-cross all fired on losers (they limited damage but couldn't create wins). The anti-extension filter passed T2/T3 (both lost), so it didn't screen this session's losers.
5. **Execution latency** caused me to be paced past the one real trend trigger (62670 breakdown). Pre-staging helped on entries I did take, but the ~1-bar pacing granularity missed a single-bar trigger.

## Improvements for next session (v09 hypotheses)
1. **HEADLINE — tighten the regime filter to trade LESS, only on confirmed trends.** Raise the a2 separation threshold and/or require a CONFIRMATION (e.g., branch-a AND a prior real impulse leg, or a 2nd continuation bar before entering an Entry-B reclaim) so the system stops trading marginal-separation chop impulses that revert and fee-bleed. Trading 3× in a chop hour and losing all 3 to fees is the core failure.
2. **Attack absolute fee drag.** Fee-in-R = fee%/stop% is size-independent, so the levers are (a) WIDER stop floor (e.g., 0.50%) to push fee-in-R from ~0.37R toward ~0.30R, or (b) require a higher minimum reward (TP ≥ ~3.5–4× round trip) so only trades with real room are taken. Consider reducing notional to shrink absolute $ losses even if R is unchanged.
3. **Add a reclaim-confirmation to Entry B** (the reclaim bar must be followed by a 2nd bar that does not give back the reclaim, or close beyond the prior bar's extreme) — T1 and T3 both reclaimed then immediately failed; a 1-bar confirmation would have skipped both at the cost of a slightly worse entry.
4. **Keep (worked):** reverse-cross + bar-10 progress cut as exits (cut losers near −0.5R, prevented 25-bar bleed); the no-chase discipline (correctly skipped the vertical breakdown); fill-based bracket handling; velocity-test mapping; standing down when no valid setup + insufficient runtime.
5. **Still unresolved:** Entry D never armed for a 3rd straight version (its 0.30% TP floor structurally can't be met in this tape's sub-0.30%-half-width ranges — consider lowering it or making Entry D the primary chop tool with a different target). Single timeframe; no higher-TF trend confirmation to distinguish chop from trend.

## Strategy changes made before the session (v07 → v08)
Per the documented v08 plan: (1) runner-capture exit (breakeven+ at +1R, trail beyond EMA9) — to capture the runner v07's T1 handed back; (2) anti-extension/exhaustion filter on Entry B/C (skip if >0.35% from EMA21 or RSI rolled off >80/<20); (3) fee-survival progress cut (cut a trend trade that hasn't reached +0.5R by bar 10); (4) pre-staged order params to cut entry latency. All v07-winning pieces kept (anti-exhaustion gate, Entry-B engine, 0.40% stop floor + TP floors, fill-based brackets, Entry D, margin-aware sizing, session-window rule, velocity-test mapping). All HARD limits unchanged. NET this session: the additions limited damage on losers but the regime gave no winners to capitalize on — the core fee-drag-in-chop problem (untouched by v08) dominated.

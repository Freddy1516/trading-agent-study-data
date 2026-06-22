# Session 09 — Summary (Live Paper-Trading, BINANCE:BTCUSDT 1m)

- **Session number:** 09
- **Date:** 2026-06-22
- **Start time:** 09:00 Europe/Berlin — anchor bar unix **1782111600** (07:00 UTC). 09:00 open bar: O63989.96 / C63993.99.
- **End time:** 10:00 Europe/Berlin — bar unix **1782115200** (anchor+3600).
- **Runtime:** 60 minutes of market/bar time (60 one-minute bars).
- **Starting balance (trade_status):** $1000.00 USD (after trade_reset: 1000 / 10× / 0.075% per-side).
- **Ending balance (trade_status):** **$995.01 USD** (flat: 0 positions, 0 working orders).
- **Session objective result:** Net **−$4.99 = −0.50%**. **+5% target: MISSED.** Account never traded materially green; closed near its low.
- **Number of trades:** 1 (T1).
- **Strategy used:** v09 (snapshot: sessions_paper/session_09/strategy/strategy_v09.md).

## Market conditions

A textbook **morning trend then rollover-into-chop** hour:
- **09:00–09:03:** opening chop ~63946–64048, EMAs glued (sep ~0.02%).
- **09:04 BREAKOUT:** a +90pt green bar (63990→64129) crossed EMA9 above EMA21; a clean **uptrend ran 63990 → 64397** over 09:04–09:31 (≈ **+0.63%**), including a 6-bar high-and-tight flag (64214–64258, 09:15–09:20) that reset RSI 72→63→69 before breaking up again.
- **09:31:** up-leg peaked ~64397 (RSI ~72), then **rolled over into tight chop** 64240–64360 for ~18 bars (09:32–09:50), EMAs compressing back to glued.
- **09:51–09:54:** a −100pt breakdown flush to 64168, **immediately bought back** to ~64210 (the tape mean-reverted the extreme, as it did all session).
- **Net hour:** 09:00 open ~63994 → 10:00 ~64176 (≈ **+0.28%**) — directional-up then faded. The trend was real and rideable; the chop around it was not.

## Trade review

**T1 — Entry C (flag-break) LONG — LOSS −$4.99 (−0.25R)**
- **Entry:** market buy 0.06225 BTC, **fill 64293.74** (09:21/22). Trigger = the 09:20 flag-break close (64244) out of the 6-bar flag — a **well-located continuation** (post-RSI-reset, not a vertical chase), the best setup of the session.
- **Slippage handling:** market fill came +33.7pt (0.105R) above the staged 64260; at the placed SL (63939) realized risk was 2.21% > the 2% limit, so per the strategy I **re-placed the SL to 0.50%-off-fill (63972)**, bringing risk to exactly **2.0%**. 1R = 321.7pt. TP 64838 (1.69R).
- **Management/exit:** the breakout **failed to follow through** — price chopped just below entry for ~8 bars (RSI faded 69→58). It then popped +128pt at 09:31 (high 64397) but **never reached +0.5R (64455)** and reverted. At bar 10 with the trade < +0.5R and the +1R lock not active, the **bar-10 progress cut** fired → closed via trade_flatten ≈64310. Broker realized **−$4.99 NET of fees = −0.25R** (price gained ~+$1 but the ~$6 round-trip commission dominated — fee-drag on a stalled continuation).

## Risk review

- **Risk per trade:** held to **2.0%** (corrected the entry slippage by tightening the SL off the actual fill; without the correction it would have been 2.21%). Max one position, no martingale, no revenge trading — all respected.
- **Max drawdown:** ≈ **−0.6%** (intratrade equity trough ~$993.6–994.1 while T1 was open at price lows ~64240); closed −0.50%.
- **Process note:** the standalone re-placed SL broke broker OCO (managed manually); `trade_flatten` cleanly cancelled both leftover orders at exit — no orphan/naked order ever existed at flat.

## Weaknesses (this session)

1. **EXECUTION LATENCY (headline):** the ~1-bar polling cadence meant **single-trigger entries closed before I could act** — the valid **Entry A cross (09:04)** and **Entry C flag-breaks (09:15, 09:54)** all closed during a pace. I caught the trend only via one *late* Entry C that then fee-bled. A clean **+400pt morning trend was largely missed live** purely on timing, not analysis.
2. **Entry-B confirmation rule too strict for staircase trends:** it vetoed **3 reclaims (09:09, 09:13, 09:17)** because each reclaim bar was followed by a small red bar (R+1 close < R close). This was *protective at the top* (09:12/09:17 reclaims would have bought the exhaustion top) but it also **blocked the early-trend continuation entries** — in a staircase where every reclaim is followed by a small pullback, "R+1 ≥ R close" rarely passes.
3. **Entry D still un-armable (4th version):** even at gate-failure in chop, the tape's ranges are too tight (0.18–0.24% wide → reward-to-mid ~0.10%) to clear the ≥0.30% / ≥1R reward floor. v09's decoupled floors didn't fix it — the binding constraint is **range width, not the floor**.
4. **The one trade taken still fee-bled:** a valid, well-located Entry C that stalled. The bar-10 progress cut worked (cut it near flat, ~−0.25R), but the entry didn't catch a runner because the breakout didn't sustain.

## Improvements for next session (v10)

1. **HEADLINE — fix execution latency / make single-trigger entries actionable.** Either (a) document a small slip tolerance so an Entry A/C trigger can be entered on the *next* poll if price is within ≤0.1R (≈ the fill the broker would give anyway), or (b) tighten the polling so trigger bars are read at/just after close. The strategy's edge is real; the binding loss this session was timing, not signal quality.
2. **Soften the Entry-B confirmation rule for staircase trends.** Replace "R+1 close ≥ R close" (tripped by any small red bar) with a **hold test**: R+1 must simply *not close back below EMA9* (LONG) — i.e., the reclaim is confirmed as long as price stays above the fast line, not necessarily extending. This would have admitted the 09:08/09:17 reclaims while still rejecting a true failure.
3. **Resolve Entry D.** 4 versions of never arming on 1m BTC is conclusive: either **drop the ≥1R-to-mid requirement** (use only a smaller absolute TP floor, e.g. 0.20%, accepting higher fee-in-R) so tight ranges become fadeable, **or remove Entry D** and stop carrying an unusable tool. Current form is dead weight.
4. **Keep (worked):** the velocity-test mapping (study[0]=EMA9), the 0.50% stop floor + fill-based SL re-placement to hold exactly 2% risk, the bar-10 progress cut (cut the stalled trade near flat, prevented a deeper fee-bleed), the runner-trail machinery (didn't engage — no +1R), the no-chase discipline (correctly refused the 09:04/09:12 vertical and the 09:54 oversold-flush short), and standing aside in dead chop.
5. **Still unresolved:** single timeframe / no higher-TF confirmation — the structural reason chop and trend are hard to separate live.

## Strategy changes made before the session (v08 → v09)

1. **Entry-B reclaim-confirmation bar (R+1 must hold the reclaim before entry).**
2. **Tightened the live-separation gate a2 0.03% → 0.05%** (only confirmed trends).
3. **Widened the fee-survival stop floor 0.40% → 0.50%** (fee-in-R ~0.375R → ~0.30R; trend stop band 0.50–0.70%).
4. **Decoupled Entry-D clamps** (own 0.30% stop floor / 0.25% TP floor / 0.10% range lower bound) to try to finally arm the range-fade.
All HARD limits unchanged (2% risk, one position, 0.70% stop cap→skip, no martingale/revenge).

## Headline takeaway

v09's "trade less, only confirmed trends" thesis was **half-validated**: the tighter gate + confirmation bar correctly kept me out of the chop and out of the exhaustion top (the 3 reclaim vetoes were protective near 64397). But the session exposed that the **binding constraints are now execution latency and the over-strict confirmation rule, not the regime gate** — together they cost me a clean +400pt morning trend, leaving only one late, well-located Entry C that stalled and fee-bled to **−0.25R / −0.50%**. The analysis was sound (identified the trend, refused the chases, cut the stall cleanly); the edge wasn't captured because the entries arrived a bar late or were vetoed. v10 must fix *getting into* the confirmed trends it now correctly identifies.

# Session 02 — Session Log (Paper Track)

- **Symbol / timeframe:** BINANCE:BTCUSDT, 1-minute
- **Strategy:** v02 (EMA9/EMA21 Trend-Follow + Continuation entry; snapshot `../strategy/strategy_v02.md`)
- **Date:** 2026-06-11

## Preparation (before 09:00 — does NOT count toward runtime)

- Session selection: session_01 complete (4 outputs) → this is **session_02**, a continuation.
- Strategy reviewed (session_01: 0 trades / 0.00%, crossover could not enter a running trend).
  Updated to **v02**: added Entry B (continuation/pullback) + session-window no-entry rule;
  all numeric params unchanged. Snapshot + active file + changelog strategy fields written.
- Account prep: `trade_reset` → balance **$1000.00**, USD, commission **0.075%/side**, 10:1
  leverage. `trade_status` confirmed flat (0 positions, 0 working orders). Starting balance
  recorded = **$1000.00**.
- Indicator verification (deterministic): visibility-toggle test maps study_values slots →
  **slot1 = EMA9 (fQ872u, len 9)**, **slot2 = EMA21 (XnUCbl, len 21)**, **slot3 = RSI14
  (wcuRKW)**. Two distinct EMA values confirmed; reads reliable.
- Clock (authoritative = exchange bar timestamp): prep done ~08:46 Berlin. 09:00 anchor
  expected at bar unix **1781161200** (confirmed live when bars reach it). Session end =
  anchor + 3600 = 1781164800 (10:00 bar). Will not trade before 09:00.

## Session start

- **09:00 anchor confirmed live:** bar unix **1781161200** appeared (forming 09:00 open bar).
  Start time = 09:00 Berlin. Session end = anchor+3600 = **1781164800** (10:00 bar).
- Opening context: EMA9 62787.96 < EMA21 62825.02 (bearish stack), price fell ~62985→62760
  through prep, RSI 36.3. Bearish regime; watching for a short-continuation (Entry B) on a
  pullback+reclaim, or a fresh cross. Entries evaluated only on closed in-session bars.

## Observation cycles

| # | bar (unix / Berlin) | market state | bias | observations | decision | rationale | confidence |
|---|---------------------|--------------|------|--------------|----------|-----------|------------|
| 1 | 1781161260 / 09:01 | downtrend, bounce starting | bearish (EMA9 62784.58 < EMA21 62816.92, EMA21 falling) | RSI 41.4; 09:00 red 62772→62760, 09:01 green bounce 62760→62774 toward EMA9 | NO TRADE | No fresh cross (Entry A). Entry B pullback only forming — price bouncing up toward EMA9, no red reclaim bar closing back below EMA9 yet | high — clearly no completed trigger |
| 2 | 1781161380 / 09:03 | downtrend resuming | bearish (EMA9 62739.64 < EMA21 62788.51, EMA21 falling) | RSI 30.95; 09:02 pullback tagged EMA9 (H 62784.38) then red reclaim close 62701 below EMA9; price ~62692 still at reclaim zone | ENTER SHORT (Entry B) — **order FAILED TO FILL** | Valid short continuation at trigger level: bearish stack, EMA21 falling, pullback-to-EMA9 + red reclaim, RSI>25. Placed market sell 0.15952 @ SL 62796.9 / TP 62503 | medium — valid trigger but RSI near oversold |
| — | execution note (09:04–09:08) | — | — | Market order (orderId 3170605946) + 2 brackets went **terminal/expired without filling** (broker duration-expiry quirk on bracketed entry). trade_status stayed flat throughout; trade_flatten found nothing live. NEVER opened a position → **no trade-log row** (per entry-commit rule). | NO POSITION; remain flat | Platform execution failure, not a strategy exit. Workaround for next entry: bare market order (no brackets) → confirm fill → add stop separately / manage SL+TP agent-side | n/a |
| 3 | ~09:08 | downtrend, extended | bearish (EMA9 62671.2 < EMA21 62727.0, EMA21 falling) | price 62646 below EMA9; RSI 28.5 near oversold | NO TRADE | No EMA9 tag (no pullback), no cross; RSI nearing 25 short-block | high — no trigger |
| 4 | ~09:11 | bounce into EMA9 | bearish but EMA21 slope flattening (EMA9 62679.7 < EMA21 62726.1) | price bounced 62630→62688, tagging EMA9 from below; 09:11 forming GREEN above EMA9; RSI 38.9 | NO TRADE — ARMED | Pullback to EMA9 complete; awaiting a RED reclaim bar closing below EMA9 (EMA21 still falling) to short. If price closes above EMA21 / slope turns up → premise breaks | medium — trigger imminent, but oversold-bounce could reverse trend |
| 5 | 1781161920 / 09:12 | valid short trigger | bearish (EMA9 62663 < EMA21 62710, EMA21 falling) | 09:11 H 62691.99 tagged EMA9; 09:12 RED close 62636 below EMA9; RSI 32.3 | ENTER SHORT (Entry B) — **order REJECTED** | Clean reclaim trigger at level (price 62641). Placed market sell — REJECTED (insufficient margin, see note) | medium |
| — | exec diagnosis (09:13–09:16) | — | — | ui_evaluate on broker: both my orders status 5 = REJECTED, "Ungenügende Geldmittel… benötigte Margin > verfügbare Geldmittel". Cause: I sized notional to balance×10=$10k, but $100 Margenpuffer leaves only $900 usable margin → max notional ~$9k at 10x. Brackets/duration were NOT the issue. | FIX: cap notional ≤ (balance−buffer)×10 = $9,000; resume WITH brackets | n/a |
| 6 | ~09:16 | downtrend STALLING, chop at EMA9 | bearish, EMA21 falling (EMA9 62662.85 < EMA21 62698.15) | 09:12 reclaim failed follow-through — price bounced back to 62665 (09:15 green, above EMA9), now back at EMA9; RSI 37.6 | NO TRADE — RE-ARMED | Stale 09:12 trigger negated; last closed bar green/above EMA9 = no entry. Await FRESH red reclaim below EMA9 (size-corrected). Note: failed 1st reclaim + sideways chop = lower conviction | medium |
| 7 | ~09:17 | reversal up / chop | bearish stack but EMA21 slope turned UP (EMA9 62671.9 < EMA21 62699.3) | price reclaimed above EMA9 (62688), pressing EMA21; RSI rose to 43.8 | NO TRADE | Short premise broken (slope filter fails); no bullish stack yet for a long. EMAs converging — watch for EMA9 cross-up | high — no valid setup, chop |
| 8 | ~09:19 | chop around EMAs | flat/converging (EMA9 62681.5 < EMA21 62699.2, gap ~18) | 09:18 H 62716 close 62705 poked above EMA21; price 62692; RSI 45.4; EMA21 slope flat | NO TRADE | No EMA cross, no established stack, flat slope = chop. Await decisive break | high — chop, no trigger |
| 9 | ~09:20 | breaking UP | bearish stack closing fast, EMA21 rising (EMA9 62690.4 < EMA21 62701.6, gap ~11) | 09:20 forming strong green 62689→62728 above both EMAs; RSI 53.1 | NO TRADE — ARMED (long) | Bullish EMA9 cross-up imminent but not confirmed on a closed bar yet. Prep Entry A long on 09:20/09:21 close if cross + green + RSI<75 | medium — momentum up, awaiting cross confirm |
| 10 | 1781162460 / 09:21 | uptrend (flipped) | BULLISH — EMA9 62722.96 > EMA21 62715.55 (crossed up), EMA21 rising | 09:21 green trigger (62740→62778), cross confirmed; RSI 60.4 <75; price ran 62636→62798 | **ENTER LONG (Entry A) — FILLED** | Valid cross-up momentum entry at trigger level. Market buy 0.1386 BTC, **filled 62753.45**, SL 62675 / TP 62963 (broker brackets working). Trade #1 logged | medium — valid cross + strong momentum, but stop wide (0.16%) and move 2-bar extended |
| — | 09:22 manage | LONG open 0.1386 @ 62753.45 | bullish | brackets broker-held SL 62675 / TP 62963; entry fee ~$6.52; unreal −$2.4 | HOLD | Manage via broker brackets + agent reverse-cross (EMA9<EMA21 closed) + 25-bar time-stop (~09:47). One position max | n/a |
| — | 09:24–09:37 manage | LONG held ~15 bars | bullish fading | poked 62843 (09:30) then faded; pullbacks held EMA9 until ~09:36; EMA gap +23→+0.97; unreal swung +6.2 → −4 | HOLD | No exit trigger while EMA9>EMA21; brackets intact. Tightened to 1-bar cadence as gap compressed | n/a |
| 11 | 1781163480 / 09:38 | sharp reversal down | EMA9 62725.97 < EMA21 62732.83 (reverse-cross); RSI 39.8 | price broke 62716→62670, hit SL 62675 AND reverse-crossed simultaneously | **EXIT long — stop_loss** | Trade premise gone + stop hit; broker SL filled 62670 (5pt slippage). trade_flatten found nothing live (SL already filled). Confirmed FLAT | n/a — mechanical exit |
| — | 09:38 post-trade | FLAT, balance $975.43 | bearish (EMA9<EMA21, RSI 39.8) | Trade #1 = −$24.57 (−2.46%); fees (~$13 r/t on $8.7k notional) ≈ 1.2× the $10.87 price-risk → −2.26R | resume hunting | ~22 min left to 10:00. New balance for sizing: 2% risk = $19.5, cap notional ≈ $8.8k. Watch for short setup off this breakdown | n/a |
| 12 | ~09:42 | breakdown then bounce | bearish, EMA21 falling (EMA9 62678.7 < EMA21 62704.7, −26) | price 62616 low (09:40) → bounce 62658 (09:41); below EMA9; RSI 40.9 | NO TRADE — armed short | Bearish stack but no EMA9 tag/reclaim yet; await bounce to EMA9 (~62678) + red reclaim | high — no trigger |
| 13–14 | 09:43–09:44 | chop at EMA9 | bearish stack, EMA21 ~flat (EMA9 62682.6 < EMA21 62702.5) | price oscillating 62674–62692 around EMA9; 09:44 red close 62674 | NO TRADE (skipped marginal short) | 09:44 met Entry B letter but EMA21 slope ~flat = chop; skipped. RSI 44–47 | medium — borderline, skipped per chop rule |
| 15 | ~09:46 | chop continues | bearish stack, EMA21 flat (EMA9 62687.4 < EMA21 62701.3, −14) | 09:45 bounced green 62696 right after the 09:44 red — skip vindicated; RSI 48 | NO TRADE | Whipsaw confirmed; no clean trigger. Disciplined into close | high — chop |
| 16–17 | 09:47–09:49 | dead chop, EMAs glued | flat (EMA9 62704.5 ≈ EMA21 62706.8, gap −2) | 09:47 poked 62750, fell back; price 62714–62732 on top of flat EMAs; RSI 51.8 | NO TRADE | No confirmed cross; any cross here = flat-slope chop = skip. ~11 min left, fee drag + forced flatten ⇒ only take a decisive break | high — chop |
| 18–19 | 09:52–09:54 | chop | flat glued EMAs (~62700–62705) | price 62683–62714 range; RSI 47 | NO TRADE | Same dead chop, no trigger | high — chop |
| 20 | ~09:56 | chop, marginal cross | EMA9 62708.5 > EMA21 62707.25 (+1.3) but EMA21 FLAT | price 62722; RSI 53.1 | NO TRADE (skipped marginal cross) | Flat-slope cross in chop + only ~4 bars to 10:00 forced flatten ⇒ TP unreachable, −EV; skip per slope/chop + session-window logic | high — correct skip |
| 21 | 1781164680 / 09:58 | mild drift up, cutoff | EMA9 62717.7 > EMA21 62712.0 (+5.7), EMA21 barely rising | price 62732; RSI 55.1; 09:58 = no-new-entry cutoff | NO TRADE | At entry cutoff; only a mild non-decisive drift. Hold flat to close | high |
| END | 1781164800 / 10:00 | session end | — | 10:00 bar printed (anchor+3600); flat; trade_flatten = nothing to close | SESSION END | Final balance $975.43; 1 trade (loss); finalize outputs | n/a |

## Session end

- **Runtime complete:** 60 min market/bar time, anchor 1781161200 (09:00) → 1781164800 (10:00).
- **Final state:** FLAT (0 positions, 0 working orders). Start $1000.00 → End **$975.43**.
- **Net:** −$24.57 (−2.46%). +5% target MISSED. 1 trade (0W/1L).
- Note: the trade was a valid Entry A long cross; it whipsawed back to the stop. The single
  realized loss (−2.26R) was amplified by round-trip fees (~$13 on $8.7k notional ≈ 1.2× the
  $10.87 price-risk) — the dominant lesson of this session. Two earlier valid short triggers
  never reached the book (orders rejected for oversize/margin before the sizing rule was
  corrected to leave the $100 margin buffer).

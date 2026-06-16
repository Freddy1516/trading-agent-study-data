# Session 05 — Session Log (Paper Track)

- **Symbol / timeframe:** BINANCE:BTCUSDT, 1m
- **Strategy:** v05 (snapshot `../strategy/strategy_v05.md`)
- **Date:** 2026-06-16
- **09:00 anchor bar (unix):** 1781593200 (= 07:00 UTC = 09:00 Europe/Berlin; = session_04 anchor 1781506800 + 86400)
- **Session end bar (anchor+3600):** 1781596800 (the 10:00 bar)
- **Starting balance:** $1000.00 (trade_reset, confirmed via trade_status; commission 0.075%/side, 10× leverage, $100 margin buffer)
- **Clock:** exchange BAR TIMESTAMP only (OS clock unreliable). True Berlin = 09:00 + (bar_unix − 1781593200)/60.

## Indicator mapping (velocity test — MANDATORY, done pre-09:00)

Entity-length mapping (chart order): study[0]=XnUCbl=length 21, study[1]=fQ872u=length 9, study[2]=RSI.
BUT `data_get_study_values` array order is REVERSED vs entity order (as in sessions 03 & 04) — confirmed by velocity test across 3 reads while price rose:

| Line | Read1 (bar …600) | Read2 (bar …660) | Read3 (…660 upd) |
|---|---|---|---|
| val0 (study[0]) | 66458.20 | 66470.59 (+12.39) | 66477.38 (+6.79) |
| val1 (study[1]) | 66415.86 | 66425.56 (+9.70) | 66428.65 (+3.09) |

val0 moves MORE per bar → val0 = **EMA9** (faster); val1 = **EMA21**; val2 = RSI14. val0 is also closest to live price. **LOCKED: val0=EMA9, val1=EMA21, val2=RSI.** EU number format ("66.477,38"=66477.38).

## Preparation summary (all done before 09:00)
- Session selection: sessions 01–04 complete → this is session_05 (continuation).
- Strategy review → v05 built (gate rebuild off-trigger-bar; Entry C added; median expansion denom; looser EMA9 touch). Snapshot saved; active strategy synced; changelog strategy fields written.
- Account: was flat; trade_reset to $1000 USD / 0.075% commission; trade_status confirmed $1000.00 flat.
- Indicators: 3 studies present (EMA9, EMA21, RSI14); mapping locked via velocity test above. Reads reliable.

---

## Observation cycles

| # | bar_unix | berlin | market state | bias | observations | decision | rationale | confidence |
|---|---|---|---|---|---|---|---|---|
| prep | 1781592660 | ~08:51 | mild up-drift; EMA9 66477 > EMA21 66429 (sep 0.073%); RSI 71; price ~66536 | bullish stack | pre-gate; not yet 09:00 | WAIT for 09:00 gate | no trading before anchor bar 1781593200 | high — protocol gate |
| 1 | 1781593200 | 09:00 | SESSION START. −84pt drop at 08:57 then −14pt red 09:00 bar; price 66432 below both EMAs; EMA9 66459.91 > EMA21 66452.95 but sep collapsed 0.073%→0.01%; RSI 48.5 | bullish stack collapsing → bear-cross brewing | 09:00 bar red, closed below EMA21; EMAs converging | NO TRADE | A: no cross yet. B-long: trend broke (close<EMA21, red). C: not a flag break. Shorts: stack still bullish. No valid setup | high — clearly no entry |
| 2 | 1781593320 | 09:02 | 3 red bars 66432→66405→66379 (−81pt); BEAR CROSS printed (~09:01): EMA9 66428.33 < EMA21 66438.55; RSI 41; price below both EMAs | bearish (fresh reversal) | gate branch-b PASSES on 09:02 (range 32.9 ≥1.5×median, bottom-third close); a1/a2 fail (sep −0.015%, pre-trend was UP) | NO TRADE (wait for continuation trigger) | Entry-A cross bar (~09:01) stale/missed in feed burst; chasing 09:02 low 3 bars in = poor location (RSI 41, −81pt extended). Take continuation: B-short (bounce→EMA9 reject) or C-short (pause→break 66378.91) | medium — clear bias, but waiting for clean trigger |
| 3 | 1781593500 | 09:05 | bounce off 66379 low: 3 green bars to 66428 high; EMA9 66422.19 > price; EMA21 66433.82; bearish stack intact (no close > EMA21); RSI 47 | bearish, pullback to EMA9 | 09:05 high 66428 TAGGED EMA9 (66422) → B-short pullback condition met; but trigger bar is GREEN (the bounce), no reclaim yet | NO TRADE (armed) | Entry B short needs next RED bar closing < EMA9 + gate (branch-b expansion). Wait for rejection | medium-high — clean continuation setup forming |
| 4 | 1781593620 | 09:07 | DEAD FLAT: 09:06 & 09:07 are ~0-range dojis at 66412.63 (vol 1.7/1.2); EMA9 66418.75, EMA21 66430.14; RSI frozen 47 | bearish stack, momentum stalled | bounce stalled just below EMA9; no rejection bar, no expansion | NO TRADE | flat dojis can't satisfy B-short (need red expansion-rejection per branch b). Watch for red expansion-down OR break up through EMAs | high — clearly no trigger in dead tape |
| 5 | 1781593740 | 09:09 | UPSIDE break: 09:08 +83 green expansion bar 66436→66519 (range 91, top-third) = BULL CROSS; 09:09 red pullback −31 to 66488; EMA9 66458.85 > EMA21 66448.42; RSI 58.5; price above EMAs | bullish (fresh cross) | clean 09:08 Entry-A long (entry~66518) printed but went stale (was forming when read, closed+next bar printed before actionable). Now pullback to EMA9 (09:09 low 66460≈EMA9) = Entry B long ARMED | NO TRADE (armed for B-long) | a1/a2 gate fail (sep 0.016%, slope 0.012-0.023% — EMA21 too slow on 1m); only branch-b viable → need green reclaim bar, range ≥~38pt (1.5×median 25.3), top-third, close>EMA9. Poll fast to catch it | medium-high — strong bull setup, gate is the constraint |
| 6 | 1781593860 | 09:11 | CHOP around EMAs: 09:10 green +10 (range 14, fails branch-b); 09:11 red −38 to 66460 (=EMA9); EMA9 66460.68/EMA21 66450.30 glued 10pt; RSI 52.8; price oscillating 66460-66518 | neutral-bullish (stack barely) | both prior impulses (−84, +83) were single bars that round-tripped; no sustained move; 09:10 too small, 09:11 = red pullback | NO TRADE | INSIGHT: branch-b spikes here are reversion traps (would've bought top/sold bottom); edge = wait for SUSTAINED multi-bar move w/ building EMA sep, not a single spike | high — no clean trigger, correctly standing aside in chop |
| 7 | 1781593920 | 09:12 | BEAR CROSS: 09:12 −78 red expansion bar 66460→66381.56 (range 78), BROKE prior 66378 swing low; EMA9 66430.63 < EMA21 66437.66; RSI 41; price below EMAs | bearish (breakdown) | Entry A SHORT valid on 09:12 (most-recent closed bar, FRESH): cross-down ✓, branch-b ✓ (78≥38, bottom-third), red+close<EMA9 ✓, RSI 41>25 ✓ | **ENTER SHORT — T1** | Rule-valid gate-confirmed signal that BROKE structure (not a range oscillation). Protocol: take valid setups, don't skip out of caution. Filled 0.08608 @66352.41, SL 66613.9, TP 65963.35 | medium — valid signal but whippy tape; reverse-cross will cut fast if it bounces |
| 8a | 1781594160 | 09:16 | held short; price dipped to 66318.6 (+34 favor) then bounced to 66400; EMA9 66407<EMA21 66420 (stack intact, widening to −20); unrealized −5 | bearish (holding) | no reverse-cross; thesis intact | HOLD T1 | mechanical: hold until reverse-cross/bracket/time-stop | medium |
| 8b | 1781594280 | 09:18 | **whipsaw**: 09:18 +64 green expansion bar 66414→66477.89 retook both EMAs; EMA9 66419.90 vs EMA21 66425.89 (gap −6, crossing); RSI 57; unrealized −10.8 | bearish thesis INVALIDATED | reverse-cross confirming on decisive bullish expansion bar; price 126pt offside, running toward stop | **CLOSE T1** (reverse_cross) | cut the failed short promptly rather than let it run to the −1R stop; broker realized −17.65 NET (−0.78R). Same single-bar-impulse reversal as the prior 2 moves | high — clear invalidation |
| 9 | 1781594280 | 09:18 | FLAT. Bal $982.35 (−1.77%). Price 66478, back above EMAs; EMA9≈EMA21 (crossing up→ turning bullish); RSI 57 | turning bullish | post-loss; tape is whippy (3 single-bar impulses all reversed) | NO TRADE (reset) | NO revenge trade. Wait for a genuinely valid + SUSTAINED setup. Risk now 2%×982=$19.65 | high — disciplined reset |
| 10 | 1781594460 | 09:21 | +64 spike (09:18) REVERTED too: 09:19 −37, 09:20 −40 back to 66400; EMA9 66415.35 < EMA21 66422.49 (glued 7pt); price below EMAs; RSI 46.8; range-bound 66318-66478 | CHOP / no trend | regime = mean-reverting: ALL 4 impulses this hr fully reverted; branch-b fires on the reverting spikes (= traps) | NO TRADE | stand aside; only a SUSTAINED multi-bar trend w/ EMA sep ≥0.06% justifies entry. Forcing chop = fee bleed | high — clearly chop, discipline holds |
| 11 | 1781594580 | 09:23 | steady grind down: 09:22 −41, 09:23 −33 to 66327 (−74/3bars); EMA9 66389.09<EMA21 66408.79 (gap −20); RSI 38.7; nearing range low 66318 | bearish | Entry-C short structure VALID (breaks prior low, pause bar present, red, RSI>25) BUT gate fails all: branch-b 32.6<~52, a2 −0.03%, a1 −0.01% | NO TRADE | FINDING: gate misses steady grinds (a-branches too strict for 1m) AND catches only reverting spikes (b) → worst of both. Watch break of 66318 on expansion | medium-high — bias clear, gate blocks |
| 12 | 1781594700 | 09:25 | 66327 low HELD (no break of 66318), bounced to 66388 then drifted; EMA9 66392<EMA21 66407; RSI 46.6 | chop / range | range 66318-66478 intact; revert again | NO TRADE | only a range breakout on expansion qualifies | high — chop |
| 13 | 1781594760 | 09:26 | thin drift: 09:25 −16, 09:26 doji at 66370; vol collapsed to ~1.3; EMA9 66385.21<EMA21 66402.55 (gap −17); RSI 44.3 | dead chop | low-volume range drift; no expansion, no trend | NO TRADE | stand aside; ~33 min left | high — clearly no trigger |
| 14 | 1781594940 | 09:30 | HALFWAY. slow thin bleed: 09:28 −14, 09:29 −17 to 66338 (vol <1); EMA9 66367.62<EMA21 66389.40 (gap widening −22, sep 0.033%); RSI 40.5; above 66318 low | bearish drift | persistent slow down-drift but no expansion; a2 0.033%<0.06%, branch-b n/a (tiny bars) | NO TRADE | watch for sep→0.06% or break of 66318 on expansion → Entry C short | high — no trigger, gate not met |
| 15 | 1781595000 | 09:31 | 66318 low FAKEOUT: 09:30 wicked to 66314.70 (broke low) then snapped back to close 66367.99 (+30, vol 12.8); EMA9 66367.76<EMA21 66385.69 (gap −18); RSI 45.9 | chop / range holds | downside stop-run rejected; a short on the break = trapped again | NO TRADE | every range-extreme probe reverts; classic mean-reversion. Stand aside | high — fakeout correctly avoided |
| 16 | 1781595240 | 09:34 | 09:32 +40 bounce then pinned at 66392 (mid-range); EMA9 66378.81<EMA21 66386.76 (converging, gap −8); RSI 50.2 neutral | chop / neutral | dead-center range, EMAs near neutral cross, no expansion | NO TRADE | persistent mean-reversion; ~26 min left, no valid setup | high — clearly no trigger |
| 17 | 1781595540 | 09:39 | 09:35-39 tight coil 66362-66408 narrowing to 66375-66380; EMA9 66379.16≈EMA21 66383.83 (gap −4.7); bars ~6-10pt, vol<1; RSI 48.3 | chop / coiling | extreme volatility contraction, EMAs nearly touching, no direction | NO TRADE | coil can precede a break — watch for expansion either way; ~21 min left | high — no trigger |
| 18 | 1781595600 | 09:40 | coil broke UP +39 to 66426 (09:40) then INSTANT reverse −62 to 66356 (09:41); another failed break; EMA9≈EMA21 (gap −2.5); RSI 45.7 | chop | every break reverts in 1-2 bars | NO TRADE | no sustained move all session; stand aside | high — chop |
| 19 | 1781595840 | 09:45 | slow grind to 66320 = 3rd test of range lows (66314-18); 09:43 −18, 09:44 small; EMA9 66354.35<EMA21 66370.00 (gap −15.6); RSI 39.3 | bearish drift | small bars (5-18pt) → no branch-b; a2 0.024%, a1 ~−0.02% → gate fails | NO TRADE | decisive expansion break of 66314 → Entry C short; else stand aside; ~15 min left | high — gate not met |
| 20 | 1781596020 | 09:47 | marginal new low 66300.1 (09:46) bounced to 66349 (09:47 +40); range lows 66300-18 keep holding; EMA9 66340<EMA21 66358 (gap −18); RSI 46.9 | chop | another revert off lows; no expansion | NO TRADE | range-bound, mean-reverting; ~12 min left | high — chop |
| 21 | 1781596140 | 09:50 | back at lows 66308; oscillating 66300-66349; EMA9 66332.59<EMA21 66351.74 (gap −19); RSI 40.2 | bearish-leaning chop | no expansion break all session; ~10 bars to close | NO TRADE | winding down; only a decisive expansion break would qualify before 09:58 window close | high — no trigger |
| 22 | 1781596800 | 10:00 | SESSION END. 09:51-10:00 stayed dead chop 66300-66383, EMAs flat (~66355), RSI ~48; never broke out | neutral chop | entry window (09:58) passed with no valid setup; flat all the way | FLATTEN + FINALIZE | trade_flatten (no-op, already flat); confirmed 0 positions/0 orders; final balance $982.35 (−1.77%) | high — session over |

## Session end
- End bar: 1781596800 (10:00 Berlin) = anchor+3600. Runtime 60 min market/bar time.
- trade_flatten → no-op (already flat after T1's reverse-cross exit). trade_status: 0 positions, 0 working orders.
- **Start $1000.00 → End $982.35. Net −$17.65 (−1.77%). +5% target MISSED. 1 trade (0W/1L), −0.78R.**
- Market: a violently whippy, then chop-bound mean-reverting hour. Four single-bar impulses (−84↑, +108↓, −78↑, +64↓) in the first 18 min, ALL fully reverted, then ~40 min of range chop (66300–66478) with every range-extreme probe bouncing. No sustained trend printed all session.
- T1 (the only trade): rule-valid Entry-A short on the 09:12 bear-cross + branch-b expansion bar that broke structure; whipsawed back within ~5 bars (the same single-bar-reversal pattern), exited on the reverse-cross for −0.78R (of which ~0.38R was fees).
- Discipline: every other "signal" the eye saw was a reverting spike that would have lost; standing aside was correct. No revenge trade after the loss.

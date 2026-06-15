# Session 04 — Live Log (Paper Track)

- **Symbol / timeframe:** BINANCE:BTCUSDT, 1m
- **Strategy:** v04 (snapshot `../strategy/strategy_v04.md`)
- **Start balance:** $1000.00 (trade_reset confirmed via trade_status; 0.075%/side commission, 10:1 leverage, $100 margin buffer)
- **09:00 anchor (planned):** bar unix 1781506800 (= 07:00 UTC 2026-06-15 = 09:00 Europe/Berlin). Session ends at anchor+3600 = 1781510400 (10:00 bar).
- **Indicator mapping (velocity-confirmed):** study_values[0]=EMA21 (entity XnUCbl), [1]=EMA9 (entity fQ872u), [2]=RSI14. EU number format (`65.818,86`=65818.86).

Cycle format: timestamp (bar) | market state | bias | observations | decision | rationale | confidence

---

## Preparation (before 09:00)

- Launched + CDP health-checked; chart BINANCE:BTCUSDT 1m confirmed.
- Reviewed sessions 01–03; authored v04 (regime gate = established-trend OR breakout-expansion branch; slope threshold 0.04%→0.03%; persisted mapping velocity test). Snapshot + changelog strategy fields written.
- Account reset to $1000.00, flat, confirmed.
- Indicators verified: EMA9/EMA21/RSI14 present; mapping confirmed via live velocity test (EMA9 moved −6.16 vs EMA21 −3.49 across two reads).
- At ~08:45 Berlin: EMA21≈65815, EMA9≈65838 (bullish stack, converging), price ≈65810, RSI≈41. Waiting for the 09:00 anchor bar before any decision/trade.

---

## Monitoring cycles (from 09:00)

**Cycle 1 — 09:00 open (anchor bar 1781506800 forming)**
- Market state: price drifted DOWN into the open — 65867 (08:57)→65822→65812→~65800 (forming). Tight, fading.
- Bias: stack still bullish (EMA9 65842.2 > EMA21 65834.2) but gap narrowed to ~8pt; price below both EMAs, RSI 39.4 → bearish momentum building; potential bearish cross brewing.
- Observations: no closed trigger bar yet at/after 09:00; EMAs not yet crossed.
- Decision: NO TRADE — wait for 09:00 bar to close.
- Rationale: trigger logic requires a CLOSED bar; the open bar is still forming. Watching for a bearish EMA9×EMA21 cross-down.
- Confidence: high (that waiting is correct — no trigger exists yet).

**⚠ MAPPING CORRECTION (recorded live at 09:02):** the decisive 09:00 breakdown proved study_values are REVERSED vs chart order. value[0]=EMA9 (dropped −54.5 over the crash, sits nearer price), value[1]=EMA21 (dropped −28.5, lags higher). All cycles from here use **value[0]=EMA9, value[1]=EMA21**. (Cycle 1's "bullish stack" note used the wrong orientation; with the correct mapping the open was already a hair bearish, consistent with price below both EMAs + RSI<40.)

**Cycle 2 — 09:02 (closed bars 09:00 + 09:01)**
- Market state: HARD breakdown at the open — 09:00 bar 65812→65737 (−75pt red expansion bar, closed on low, range ~0.114%); 09:01 65737→65704; ~155pt / −0.24% in 3 bars. 09:02 forming small (65704→65706).
- Bias: bearish. EMA9 65779.7 < EMA21 65813.7 (gap 34pt); RSI 27.9 (approaching oversold).
- Observations: EMA cross-down already 2 bars old (not fresh → Entry A window passed). Price 73pt below EMA9 — NO pullback to the fast line yet → Entry B short not armed. Move is vertical and extended into oversold.
- Decision: NO TRADE — hunt a continuation SHORT on a pullback to EMA9.
- Rationale: chasing a 2-bar-old vertical breakdown at RSI 27.9 is poor location (bounce risk); strategy requires either a fresh cross (stale) or a pullback-to-EMA9 reclaim (not present). Stand down, stay ready to short a retrace.
- Confidence: medium-high (clear bearish bias; just need better location).

**Cycle 3 — 09:05 (closed bars through 09:04)**
- Market state: relief bounce off the 65688 low — 09:02 65704→65746 (green), 09:03 →65750, 09:04 →65782.45 (green); price retraced UP into EMA9.
- Bias: still bearish. EMA9 65781.0 < EMA21 65806.2 (gap 25). RSI 44.2 (recovered from 27.9 → relief bounce, not a reversal yet).
- Observations: PULLBACK-to-EMA9 satisfied (09:04 high 65782.45 ≥ EMA9 65781; no closed bar closed above EMA21 65806). BUT no red reclaim trigger yet (09:04 closed green). Regime gate borderline: EMA21 fell only ~7.5pt/3bars (~−0.011%, under −0.03% branch-a gate); branch-b N/A (green bars). EMA21 track: 65813.7 (09:02) → 65806.2 (09:05).
- Decision: NO TRADE — Entry B short armed, awaiting a RED bar closing < EMA9 AND a passing regime gate.
- Rationale: trigger (red reclaim) absent; and the bounce has flattened EMA21 below the slope gate. If price rejects EMA9 and rolls over, EMA21 slope should re-steepen — re-evaluate at the trigger bar.
- Confidence: medium (bias bearish, but the gate may veto if the slope stays flat — this is the chop-guard working).

**Cycle 4 — 09:06 (closed bar 09:05)**
- Market state: 09:05 = weak red doji (65782→65778, range 30, high 65790/low 65760), closed barely under EMA9. 09:06 forming green back to 65786. Price oscillating 65760–65790 on the EMAs.
- Bias: bearish stack intact (EMA9 65781.4 < EMA21 65804.1, gap 23) but momentum stalling; RSI 45.2 (neutralizing).
- Observations: Entry-B short red trigger marginally present on 09:05 BUT regime gate FAILS both branches — branch-a EMA21 slope ~−0.015%/3bars (< −0.03% gate, EMA21 flattening: 65813.7→65806.2→65804.1); branch-b fails (range 30 < ~49 expansion threshold; close not in bottom third). Post-drop chop forming around EMA9.
- Decision: NO TRADE — gate veto.
- Rationale: this is the v04 gate doing its job — a weak doji on a flat EMA21 is not a decisive continuation. Need either a strong red rejection (down-expansion → branch b) or a re-steepening EMA21.
- Confidence: medium-high (correct to skip a doji into flattening EMAs).

**Cycle 5 — 09:08 (closed bars 09:06–09:07)**
- Market state: grind UP continues — 65778→65783→65793→~65800 (forming), testing EMA21 65802.6. Full retrace of the 09:00 drop.
- Bias: still technically bearish stack (EMA9 65786.7 < EMA21 65802.6) but gap compressed to 16pt and closing; EMAs coiling; RSI 48 (neutral).
- Observations: no Entry-B short (pullback became a full retrace; shorting now would fight the grind). No bullish cross yet. Coil tightening near EMA21 — a cross-up or an EMA21 rejection is the next catalyst.
- Decision: NO TRADE.
- Rationale: EMAs converging into a coil; no fresh cross, gate still flat. Wait for resolution — Entry A long on a cross-up w/ momentum + gate, or short on a decisive EMA21 rejection.
- Confidence: medium-high (skipping the coil is correct).

**Cycle 6 — 09:10 (closed bars 09:08–09:09)**
- Market state: EMA21 rejection — 09:08 spiked to 65810 (closed AT 65810, just above EMA21) then 09:09/09:10 red back to ~65789. Tight range 65760–65810 holding.
- Bias: bearish stack but barely (EMA9 65791.5 < EMA21 65802.4, gap 11); EMA21 flat (65804.1→65802.4/4 bars ≈ 0 slope); RSI 46. = CHOP.
- Observations: Entry-B short invalid (09:08 CLOSED above EMA21 → contaminates the no-close-above-EMA21 condition) AND gate flat. No cross. Glued EMAs.
- Decision: NO TRADE — chop, gate veto.
- Rationale: post-drop consolidation; both branches fail. Forcing a trade here = over-trading. Wait for a branch-b expansion breakout or a re-trending stack.
- Confidence: high (unambiguous chop).

**Cycle 7 — 09:12 (closed bars 09:10–09:11) — BULLISH CROSS forming**
- Market state: coil broke UP. 09:10 green expansion bar 65805→65843 (range 57pt, closed on high, vol 14.5); 09:11 pushed to 65868 then closed 65836 (red). Price 65836.
- Bias: flipping bullish — EMA9 65814.4 > EMA21 65812.3 (fresh cross, gap +2); EMA21 turning up (65802.4→65812.3); RSI 54.6.
- Observations: most recent CLOSED bar (09:11) is RED → no valid Entry-A long trigger. Gate borderline: branch-a slope +0.015%/3b (<0.03%); branch-b breakout bar 57.1pt < 1.8×avg 60.6 → marginal miss. Price extended +82pt/2 bars.
- Decision: NO TRADE this cycle — evaluate the 09:12 bar on close.
- Rationale: respect the trigger (need a green bar closing >EMA9 with a passing gate); won't chase a 2-bar pop on a failing gate. If 09:12 is a green expansion bar + cross holds + gate passes → take Entry A long.
- Confidence: medium (real breakout attempt, but borderline gate + extension argue for one bar's confirmation).

**Cycle 8 — 09:14 (closed bars 09:12–09:13)** [terse — no setup]
- Market: breakout STALLED — 09:12 red(5pt), 09:13 green(4pt), flat at 65833. No follow-through after the 65868 pop.
- Bias: mildly bullish (EMA9 65820.7 > EMA21 65815.6, gap +5) but weak; RSI 54.
- Decision: NO TRADE. Gate fails (slope +0.012%/3b; no expansion bar). Entry A long never confirmed (09:11–13 were red/doji, no momentum). Watching for a green expansion break of 65868.
- Confidence: high (no valid trigger; correct to wait).

**Cycle 9 — 09:16 (closed bars 09:14–09:15) — Entry B long structure valid, gate vetoes**
- Market: uptrend developing. 09:14 dip to 65816.57 (touched EMA9 = pullback); 09:15 green reclaim 65816→65852 (range 36, closed on high); 09:16 forming green 65861. Higher highs.
- Bias: bullish — EMA9 65831.8 > EMA21 65821.6 (gap +10, widening); EMA21 turning up; RSI 58.8 rising.
- Observations: Entry-B LONG structure VALID (pullback-to-EMA9 09:14 + green reclaim 09:15, stack intact). BUT regime gate FAILS: branch-a slope +0.009%/3b (<0.03%); branch-b 09:15 range 36 < 1.8×avg(21.4)=38.5 (=1.68×, near-miss). THIRD breakout bar this session vetoed at 1.5–1.7× → 1.8× threshold likely too strict for this tape (v05 note).
- Decision: NO TRADE this cycle — re-evaluate 09:16 on close; if it's a qualifying green expansion bar (≥1.8×) the pullback is still fresh → take Entry B long.
- Rationale: must respect the fixed gate (no mid-session loosening); but actively trying to participate in this real-looking uptrend on the next qualifying bar.
- Confidence: medium (uptrend looks real now; gate just under — one more bar to confirm).

**Cycle 10 — 09:17 (closed bars 09:16) — uptrend strengthening, still gated out**
- Market: uptrend continuing, HHs 65852→65882→65888. 09:16 green (65852→65874, range 30, closed near high). Price 65877 forming.
- Bias: bullish, momentum building. EMA9 65842.9 > EMA21 65827.7 (gap +15); RSI 61.3.
- Observations: 09:16 fails gate (range 30 < 1.8×avg 39.5; branch-a +0.018%/3b <0.03%). Price extended +60pt from the 09:14 EMA9 pullback → won't chase. EMA21 slope accelerating toward the gate.
- Decision: NO TRADE — wait for a fresh pullback-to-EMA9 reclaim with branch-a slope cleared (≈1 more trend bar), or a ≥1.8× expansion bar.
- Rationale: respect the fixed gate; position to JOIN this uptrend on the next valid pullback rather than chase extension.
- Confidence: medium-high (clear plan; gate honestly applied).

**Cycle 11 — 09:19 (closed bars 09:17–09:18) — trend extended, no pullback to enter on**
- Market: uptrend accelerating, HHs 65888→65908→65913. 09:18 green (range 34). Price 65913.
- Bias: bullish/strong. EMA9 65865 > EMA21 65841 (gap +24); RSI 66.9 (nearing overbought).
- Observations: NO valid trigger — Entry A stale, Entry B can't arm (no pullback to EMA9 since 09:14; price +48pt above EMA9), branch-b 34<39.8. branch-a slope +0.024%/3b (almost at 0.03%).
- Decision: NO TRADE — refuse to chase extension at RSI 67; wait for a pullback-to-EMA9 reclaim (gate will be cleared by then).
- Rationale: strategy is pullback/cross based; a runaway grind offers no structural entry without chasing. Discipline > FOMO.
- Confidence: high (chasing here is the wrong trade; waiting is correct).

**Cycle 12 — 09:21 (closed bar 09:20) — VALID Entry B structure, gate vetoes (key finding)**
- Market: pullback then reclaim. 09:20 red dip to 65858 (touched EMA9 ~65866); 09:21 green reclaim to 65883.
- Bias: bullish (EMA9 65865.9 > EMA21 65845.1, gap +21); RSI 59.3 (reset from 67).
- Observations: Entry-B LONG STRUCTURE VALID (pullback-to-EMA9 09:20 + green reclaim 09:21, stack intact, no close below EMA21). Gate FAILS: pullback flattened EMA21 → branch-a slope ~+0.015%/3b (<0.03%); 09:21 range ~22 << 1.8×avg 39.6. 
- Decision: NO TRADE — gate veto. Per protocol cannot override the gate mid-session (= prohibited strategy modification).
- Rationale: this is the 4th valid-looking long this session blocked only by the regime gate; the gate is honestly mis-calibrated for this moderate grind, but the rule stands for this session. HEADLINE v05 fix.
- Confidence: high (rule-correct skip; flagged for redesign).

**Cycle 13 — 09:23 (closed bars 09:21–09:22)** [terse — no setup]
- Market: weak reclaim stalled at ~65875 (small green bars, no expansion); back to low-vol drift just above EMAs.
- Bias: bullish but fading momentum (EMA9 65867.3 > EMA21 65849.2, gap +18); RSI 58.
- Decision: NO TRADE — gate fails (slope +0.013%/3b; no expansion). 
- Confidence: high (drift, no trigger).

**Cycle 14 — 09:25 (closed bars 09:23–09:24) — EXPLOSIVE breakout; gate opens but no structure yet**
- Market: momentum breakout. 09:23 green to 65908; 09:24 BIG green 65908→65985.66 (range 92pt, vol 53.5, broke 66000). Price ~65988.
- Bias: strongly bullish. EMA9 65914.6 > EMA21 65875.5 (gap +39, widening fast); RSI 73.4.
- Observations: branch-a slope FINALLY clears (~+0.037%/3b) and 09:24 is a clean branch-b expansion bar → gate now OPEN. BUT no valid entry STRUCTURE: Entry A cross stale; Entry B fails (lows 09:22–24 all above rising EMA9 → no pullback-to-EMA9). Breakout from an above-EMA9 base = no entry path. Price extended +125pt, RSI 73.
- Decision: NO TRADE — won't chase; wait for a pullback-to-EMA9 reclaim (gate now passes → clean Entry B long if RSI<75).
- Rationale: structure matters even with the gate open; the disciplined entry is the post-breakout pullback, not the extension.
- Confidence: high (waiting for the pullback is the correct, highest-prob entry).

**Cycle 15 — 09:27 (closed bars 09:25–09:26) — pullback developing toward EMA9**
- Market: healthy pullback after the breakout — 65985→65965→65957→65940 (forming). Cooling.
- Bias: bullish intact (EMA9 65923.5 > EMA21 65886.4, gap +37); RSI 62 (cooled from 73).
- Observations: lows (65965/65957/65939) still just above EMA9 65923 — no touch yet. branch-a slope re-flattened to ~+0.017%/3b by the pullback → for a gate-passing Entry B, the RECLAIM bar must itself be a ≥1.8× green expansion bar (branch-b).
- Decision: NO TRADE yet — wait for a dip touching EMA9 + a strong green reclaim (Entry B, branch-b gate). Order pre-planned: ~0.086 BTC, 0.35% stop (~231pt), TP 1.8R.
- Rationale: this is the cleanest valid setup of the session if the reclaim is decisive; structure+gate would both pass.
- Confidence: medium-high (well-positioned; needs a decisive reclaim bar).

**Cycle 16 — 09:28 (closed bar 09:27) — pullback too shallow (no EMA9 touch)**
- Market: shallow dip then resume — 09:27 low 65929.24 (EMA9 ~65923, missed touch by ~6pt), closed green 65964; 09:28 up to 65976.
- Bias: bullish, trend resuming (EMA9 65937.8 > EMA21 65896.5, gap +41); RSI 68.5.
- Observations: Entry B FAILS — no bar dipped ≤ EMA9 in the last 3 (shallow pullback held above the fast line). Gate would pass on slope soon if trend holds, but no structure.
- Decision: NO TRADE — rule-correct (no EMA9 touch). Keep hunting a deeper pullback + decisive reclaim before the 09:58 cutoff.
- Confidence: high (correct skip; strong-trend shallow pullbacks are the recurring blocker).

**Cycle 17 — 09:30 (closed bars 09:28–09:29)** [terse — no setup]
- Market: tight consolidation at highs 65958–65990, holding breakout gains, just above rising EMA9.
- Bias: bullish (EMA9 65944.8 > EMA21 65907, gap +38); RSI 64.
- Decision: NO TRADE — no EMA9 touch (shallow), branch-a slope +0.016%/3b. EMA9 rising into price → a small dip may soon arm Entry B.
- Confidence: high (consolidation, no trigger).

**Cycle 18 — 09:31 (closed bar 09:30; 09:31 big red breaking down) — SHORT setting up**
- Market: highs consolidation resolved DOWN hard. 09:30 red to 65923 (touched EMA9, closed red below it); 09:31 BIG red 65923→65841 (range 94pt, closed on low, vol 15.2). RSI crashed 64→42. Price 65841.
- Bias: flipping bearish — EMA9 65918.5 > EMA21 65898.1 but gap collapsing (+41→+20); cross-down imminent if selling continues.
- Observations: NO valid short yet (stack still bullish — no cross, no established bearish stack). branch-b would pass on these 94pt bars. No long missed (09:30 closed red below EMA9, no reclaim).
- Decision: NO TRADE this cycle — watch for the bearish cross-down → Entry A short (red bar, close<EMA9, gate via branch-b). Pre-planned: 0.087 BTC, stop ~66070 (0.35%), TP ~65426.
- Rationale: a momentum breakdown (94pt, RSI 42) is a legitimate short per the profit mandate once the cross confirms; don't pre-empt the cross.
- Confidence: medium-high (valid short likely within 1–2 bars; mindful this session has V-reversed twice).

**Cycle 19 — 09:33 (closed bars 09:31–09:32) — bearish cross confirmed; Entry A missed gate, hunting Entry B short**
- Market: strong breakdown — 09:31 −94pt, 09:32 −62pt (both closed on lows). Price 65780. RSI 35.
- Bias: bearish — EMA9 65869.6 < EMA21 65878.2 (fresh cross-down on 09:32, gap −8.5).
- Observations: Entry A short on the 09:32 cross bar FAILED the gate (branch-b 62<76 with avg inflated by 92/94pt bars; branch-a then −0.023% <0.03% mag). Entry A now past. BUT branch-a slope has since steepened to −0.044%/3b (gate OPEN). Price 90pt below EMA9 → no Entry B structure yet (need a bounce to EMA9 + red reclaim).
- Decision: NO TRADE — won't short the extension at RSI 35; wait for a pullback-to-EMA9 red reclaim → Entry B short (gate passes on slope). Pre-plan ~0.087 BTC, 0.35% stop, TP 1.8R.
- Rationale: sell the retrace, not the hole; structure required even with the gate open.
- Confidence: medium-high (gate now open; need the bounce for location).

**Cycle 20 — 09:35 (closed bars 09:33–09:34)** [terse — no setup]
- Market: consolidating LOW at ~65750–65788 (no bounce to EMA9). 
- Bias: bearish (EMA9 65838.2 < EMA21 65861.6, gap −23, widening); RSI 35.5; gate open (slope steep).
- Decision: NO TRADE — no Entry B structure (highs 65788/65785 far below EMA9 65838; no pullback to short into). Same no-retrace problem, mirrored down.
- Confidence: high (no structure; correct skip).

**Cycle 21 — 09:36 (closed bars 09:35)** [terse — no setup]
- Market: slow bleed lower at the lows (65785→65768), no bounce.
- Bias: bearish (EMA9 65823.3 < EMA21 65852.6, gap −29); RSI 34.
- Decision: NO TRADE — no pullback to EMA9 (price 55pt below). EMA9 falling toward price → convergence may arm a short in a few bars.
- Confidence: high (no structure).

**Cycle 22 — 09:38 (closed bars 09:36–09:37)** [terse — no setup]
- Market: persistent slow downtrend, no retrace (65754→65744).
- Bias: bearish (EMA9 65794.2 < EMA21 65833.4, gap −39); RSI 31.
- Decision: NO TRADE — no bounce to EMA9 (price ~50pt below). Trend won't retrace → no Entry B; Entry A cross already gone. ~20 min to 09:58 cutoff.
- Confidence: high (no structure; v04 structurally locked out of no-retrace trends — key finding).

**Cycle 23 — 09:39 (closed bar 09:38)** [terse — no setup]
- Market: downtrend grinding (~65740), tiny bounce to 65743 only. EMA9 65783.3 < EMA21 65824.8 (gap −41); RSI 32.
- Decision: NO TRADE — no pullback to EMA9 (40pt below). 21 min to cutoff.
- Confidence: high.

**Cycle 24 — 09:41 (closed bars 09:39–09:40)** [terse — no setup]
- Market: ranging 65738–65760 at lows; EMA9 65771.8 descending toward range top; EMA21 65812.2 (gap −40); RSI 34.
- Decision: NO TRADE — bounces (65759) still short of EMA9. Convergence ongoing; pop-into-EMA9 + red reject would arm short. 19 min to cutoff.
- Confidence: high.

**Cycle 25 — 09:42 (closed bar 09:41)** [terse — no setup]
- Market: volatility collapse, price pinned 65745 (doji bars). EMA9 65766.4 descending (gap to price ~21pt), EMA21 65806.1, RSI 34.
- Decision: NO TRADE — flat below EMA9, no touch. EMA9 nearing price; ~16 bars to cutoff.
- Confidence: high.

**Cycle 26 — 09:44 (closed bar 09:43)** [terse — no setup]
- Market: drifted to new lows 65729, flat; EMA9 65752.9 (gap to price ~24pt), EMA21 65792.7, RSI 31 (oversold).
- Decision: NO TRADE — no EMA9 touch. EMA9 falling into flat price → may meet ~09:46; an uptick then arms a short. ~14 bars to cutoff.
- Confidence: high.

**Cycle 27 — 09:45 (closed bar 09:44) — near-miss + gate re-flattens**
- Market: 09:44 bounced to 65751.51 (EMA9 ~65752, missed touch by ~1pt), 09:45 faded red to 65727. Price 65727.
- Bias: bearish (EMA9 65750.7 < EMA21 65788.3, gap −38); RSI 33.7.
- Observations: pullback ~1pt short of EMA9 AGAIN; and branch-a slope re-flattened to ~−0.018%/3b (<0.03% mag) during the low-vol grind → gate would fail even with a touch (same anti-correlation as the long side).
- Decision: NO TRADE — gate fails + no clean touch. ~13 bars to cutoff.
- Confidence: high (rule-correct; the pullback↔slope anti-correlation is the core v04 defect).

**Cycle 28 — 09:47 (closed bars 09:45–09:46)** [terse — no setup]
- Market: slow bleed 65723→65718→65723; EMA9 65739.7 (price ~17pt below), EMA21 65776.4 (gap −37), RSI 34; branch-a slope ~−0.012%/3b (flat).
- Decision: NO TRADE — no EMA9 touch, gate fails. ~11 bars to cutoff.
- Confidence: high.

**Cycle 29 — 09:49 (closed bars 09:47–09:48)** [terse — no setup]
- Market: new lows 65706 (RSI 30.5, oversold); EMA9 65727.6 (price ~22pt below), EMA21 65764.1 (gap −37). No retrace to EMA9.
- Decision: NO TRADE — no touch, slope flat. ~9 bars to cutoff.
- Confidence: high.

**Cycle 30 — 09:50 (closed bar 09:49) — down-leg resumes, still no structure**
- Market: downtrend accelerated 65706→65665, RSI 25 (extreme). EMA9 65713 (price ~48pt below), EMA21 65754 (gap −41). branch-a slope re-steepened to ~−0.034%/3b (gate passes).
- Decision: NO TRADE — gate open but NO Entry B structure (no bounce to EMA9; price 48pt below). Entry A long-gone. ~8 bars to cutoff.
- Confidence: high (no structure; momentum down-leg with no retrace = no v04 entry).

**Cycle 31 — 09:52 (closed bar 09:51) — SHORT setup armed (bounce reached EMA9)**
- Market: oversold bounce 65672→65724.75 (09:51 green, closed on high, vol 16.4). Price 65724.75.
- Bias: bearish (EMA9 65718.1 < EMA21 65749.5, gap −31); RSI 41 (reset from 25).
- Observations: Entry-B SHORT pullback condition NOW SATISFIED (09:51 high 65724.75 ≥ EMA9; no close above EMA21). Need a RED trigger bar closing < EMA9. Gate: branch-a flat (~−0.015%, bounce flattened it) → trigger must be a ≥1.8× red expansion bar (branch-b) to qualify.
- Decision: NO TRADE yet — armed; await a red rejection bar (ideally an expansion bar) before the 09:58 cutoff. Order pre-planned (~0.087 BTC, 0.35% stop, may be flattened at 10:00).
- Rationale: textbook retrace-to-EMA9 short in a bearish stack; needs the rejection trigger + gate.
- Confidence: medium-high (best short location of the session; needs a decisive red bar + gate).

**Cycle 32 — 09:53 (closed bar 09:52) — trigger fired, gate vetoes → CORE v04 FLAW exposed**
- Market: 09:52 red rejection bar (poked EMA21 65751 then closed 65713.18, range 40, bottom-third close, below EMA9). 09:53 bouncing again (65731).
- Bias: bearish stack (EMA9 65718.9 < EMA21 65746.9, gap −28); RSI 43.8.
- Observations: Entry-B SHORT trigger present (red, close<EMA9, valid pullback). Gate FAILS both branches: branch-a slope ~−0.011% (bounce flattened EMA21); branch-b range/close PASS (40≥35.4, bottom third) but EMA9-direction FAILS (bounce turned EMA9 UP 65713→65719; short needs EMA9 falling).
- Decision: NO TRADE — gate veto (rule-bound).
- Rationale (KEY FINDING): the counter-trend pullback that ARMS Entry B simultaneously (a) flattens the EMA21 slope and (b) reverses EMA9 direction — so branch-a AND branch-b's fast-line test are BOTH violated exactly when Entry B triggers. The regime gate is anti-correlated with the pullback entry → v04 cannot fire Entry B. Top v05 fix: measure regime on the trend BEFORE the pullback (longer lookback / stack-based), and drop/relax branch-b's EMA9-direction test for pullback reclaims.
- Confidence: high (rule-correct skip; flaw now conclusively evidenced 5×).

**Cycle 33 — 09:55 (closed bars 09:53–09:54) — short invalidated by deep bounce**
- Market: bounce extended to 65776 (09:54 closed ABOVE EMA21 65749) → invalidates Entry-B short; 09:55 faded to 65739.
- Bias: neutralizing — EMA9 65733.4 < EMA21 65749.3 but gap collapsing (−16); RSI 46.
- Decision: NO TRADE — short invalidated (close above EMA21), no fresh cross for a long, ~3 bars to 09:58 cutoff; a late entry pre-10:00-flatten is negative-EV.
- Confidence: high.

**Cycle 34 — 09:57 (closed bars 09:55–09:56) — bounce slammed; session-window closing**
- Market: 09:55 big red 104pt (65776→65672, closed on low), 09:56 red to 65665. Downtrend resumed, new lows.
- Bias: bearish (EMA9 65700.2 < EMA21 65729.7, gap −29); RSI 36.8.
- Decision: NO TRADE — at the 09:58 new-entry cutoff; no setup (no pullback to EMA9, no cross). Running to 10:00 flat.
- Confidence: high. **Session tracking 0 trades, account flat at $1000.00.**

---

## SESSION END — 10:00 (anchor+3600 = bar 1781510400)

- Latest bar 1781510400 reached anchor+3600 → 60 min market/bar time complete.
- 09:58 cutoff bar (65669→65637, new low 65628) and 09:59 (bounce to 65675): no entry — correct (no structure, past cutoff). 10:00 forming ~65678.
- trade_flatten → nothing to cancel/close (flat all session). trade_status: balance $1000.00, equity $1000.00, realized P&L $0.00, 0 positions, 0 orders.
- **RESULT: 0 trades. $1000.00 → $1000.00. Net 0.00%. +5% target MISSED.**
- Risk: hard limits never stressed (no capital at risk). All 34 no-trade decisions were rule-bound (regime gate veto and/or missing pullback-to-EMA9 structure).
- Headline: a strongly DIRECTIONAL hour (−0.21% net but a ~−245pt drop, +325pt rally to 66000, then −335pt collapse) in which v04 took 0 trades — every valid-looking entry was blocked by the regime gate, which is anti-correlated with the pullback entry it gates (the counter-trend pullback flattens EMA21 slope AND reverses EMA9 direction at the trigger). See summary for the v05 redesign.


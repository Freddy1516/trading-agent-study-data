# Session 01 — Session Log (BINANCE:BTCUSDT 1m)

Strategy: EMA9/EMA21 Crossover Trend-Follow v01 (paper track, fresh baseline)
Execution: live TradingView Paper Trading via trade_* tools (broker = source of truth).
Starting balance: $1000.00 | Risk/trade: 2% | Leverage: 10x | Commission: 0.075%/side | Max 1 position
Timestamps from exchange bar time (BTCUSDT 1m). The OS clock is unreliable in this environment.

## Time anchor
- 09:00 Europe/Berlin open bar = unix **1781074800** (07:00 UTC).
- Session runtime = 60 bar-minutes → ends when the latest bar reaches 1781074800 + 3600 = **1781078400** (10:00 Berlin bar).
- No market analysis / trades before the 09:00 anchor bar closes.

## Indicator read mapping (reliability resolved during prep)
- `data_get_study_values` collapses the two same-named "Moving Average Exponential" studies and omits the RSI pane, so it is NOT used for reads.
- Authoritative read = `ui_evaluate` against the chart model, mapping by ENTITY ID and reading the plotted series per bar:
  - EMA9  = entity `fQ872u`, series col [1]
  - EMA21 = entity `XnUCbl`, series col [1]
  - RSI14 = entity `wcuRKW`, series col [1]
  - History: `source.data().valueAt(index)` → `[time, value]`; join by bar time.
- Verified prep read: EMA9 > EMA21 (distinct values), RSI ~61 — reads clean.

---

### Prep — Account & setup (before 09:00, does not count toward runtime)
- Account flat at start; trade_reset → balance 1000.00 USD, commission 0.075%, leverage 10:1. Confirmed via trade_status.
- Strategy v01 adopted as-is and snapshotted to sessions_paper/session_01/strategy/strategy_v01.md.
- Changelog strategy fields written (study_docs/strategy_changelog_paper.md), results fields left for session end.
- Indicators added/verified (EMA9/EMA21/RSI14); reliability issue with same-named EMAs + RSI pane resolved via entity-scoped series reader.
- Market at prep (~08:46 Berlin): price ~61,410; EMA9 61407.6 > EMA21 61373.0 (bullish, EMA21 rising); RSI ~61.6. No fresh cross — waiting for the 09:00 gate.

---

## SESSION START — 09:00 Berlin = bar 1781074800. Runtime ends at 1781078400 (10:00).

### Cycle 0 — bar 1781074800 (09:00) closed — NO TRADE
- Market state: BTCUSDT 1m ~61,477. 09:00 bar small green (O 61472.89 / C 61477.34 / H 61477.34 / L 61460.60). Last ~hour chopped 61,430–61,520; no clear push.
- Indicators (live, by entity): EMA9 61469.66 | EMA21 61447.93 | RSI 53.83.
- Bias: weakly BULLISH stack (EMA9 > EMA21) but CONVERGING — separation fell from ~38 (08:55) to ~22 (09:00); EMA9 flat-to-down while EMA21 still rising. RSI cooled 60→54.
- Observations: no cross event. EMA9 has sat above EMA21 since well before the open, so there is no fresh cross-up to trade. EMAs pinching → a bearish cross could trigger soon if EMA9 keeps sliding.
- Decision: NO TRADE — strategy fires only on the bar where the cross occurs; none present.
- Rationale: entry rule #1 (cross) not met for either direction.
- Confidence: high — "no cross = no signal" is unambiguous.

### Cycle 1 — bars 1781074860–1781074920 (09:01–09:02) closed — NO TRADE
- EMA9 dipped to within +17.8 of EMA21 (09:01) then turned back up (+18.4 at 09:02; forming +22.5). RSI 53→52.7→58. Pinch resolved bullishly, no cross. EMA9 never reached EMA21. No signal. Confidence: high.

### Cycle 2 — bars 1781074980–1781075040 (09:03–09:04) closed — NO TRADE
- Bullish continuation: EMA9 61470→61487→61498 (forming 61510), EMA21 rising too, separation ~30 and widening. RSI 63–66. EMA9 firmly above EMA21; no cross. Mid-trend, no fresh entry. Confidence: high.

### Cycle 3 — bars 1781075100–1781075160 (09:05–09:06) closed — NO TRADE
- Uptrend persists but EMA9 flattening (~61504), EMA21 ~61477, sep ~28. RSI 58–62. No cross. No signal. Confidence: high.

### Cycle 4 — bars 1781075220–1781075340 (09:07–09:09) closed — NO TRADE
- Slow grind up continues: EMA9 61512→61525 (forming 61533), EMA21 61483→61500, sep ~31 steady. RSI 60–64. No cross; EMA9 firmly above EMA21. No signal. Confidence: high.

### Cycle 5 — bars 1781075400–1781075460 (09:10–09:11) closed — NO TRADE
- EMA9 61534→61539 (forming 61547), EMA21 ~61506, sep ~33. RSI 62–64. Smooth uptrend, no cross. Signal needs EMA9 to fall ~33 into EMA21 — not imminent. Confidence: high.

### Cycle 6 — bars 1781075520–1781075580 (09:12–09:13) closed — NO TRADE
- EMA9 ~61545→61541 (small wobble, forming 61549), EMA21 ~61512–61515, sep ~30. RSI dipped 55 then back to 62. Bullish, no cross. No signal. Confidence: high.

### Cycle 7 — bars 1781075640–1781075760 (09:14–09:16) closed — NO TRADE
- Uptrend re-accelerating: EMA9 61549→61568 (forming 61578), EMA21 ~61533, sep widening to ~35. RSI 62–66. No cross (gap widening). No signal. Confidence: high.

### Cycle 8 — bars 1781075820–1781075940 (09:17–09:19) closed — NO TRADE
- Strong trend: EMA9 61586→61614 (forming 61625), EMA21 ~61565, sep ~49 and widening. RSI 70–71 (elevated, <75). No cross. Crossover system arrived mid-trend → no entry event. Confidence: high.

### Cycle 9 — bars 1781076000–1781076060 (09:20–09:21) closed — NO TRADE
- EMA9 61631→61640 (forming 61643) decelerating, EMA21 ~61586, sep ~53. RSI peaked ~74 then cooled to 65–68. No cross (gap wide). No signal. Confidence: high.

### Cycle 10 — bars 1781076120–1781076240 (09:22–09:24) closed — NO TRADE
- EMA9 up to 61656 then ticking down (forming 61652), EMA21 ~61610, sep ~42. RSI cooled to 58 on forming bar — possible momentum top. No cross (gap wide). No signal. Confidence: high.

### Cycle 11 — bars 1781076300–1781076420 (09:25–09:27) closed — NO TRADE (watch)
- Pullback developing: EMA9 rolling over 61652→61646 (forming 61641); EMA21 still creeping up ~61615. Sep compressing 42→26. RSI 57→54. First path toward a bearish cross, BUT still +26 apart (no cross) and short slope-filter needs EMA21 to turn down (still rising). No signal yet; tightened polling to ~1 bar. Confidence: high.

### Cycle 12 — bars 1781076480–1781076540 (09:28–09:29) closed — NO TRADE
- Pullback stalled: EMA9 flat ~61646, EMA21 rising ~61622, sep ~24. RSI ~58. Convergence now only via EMA21 rising into a flat EMA9 — such a cross (EMA21 rising) would FAIL the short slope-filter anyway. A valid short needs a genuine selloff turning EMA21 down. No signal. Confidence: high.

### Cycle 13 — bars 1781076600–1781076660 (09:30–09:31) closed — NO TRADE (cross imminent)
- Genuine selloff starting: EMA9 61646→61640→61632 (forming 61621); EMA21 now TURNING DOWN 61620→61618 (forming 61614) → short slope-filter PASSES. Sep collapsed 26→14 (forming ~6.5). RSI 58→52→49 (forming 45). Bearish cross imminent but NOT yet confirmed on a closed bar (last close EMA9 61632 > EMA21 61618). Tightened to ~1-bar polling to catch the trigger. Confidence: high (no trade until the cross closes).

### Cycle 14 — bars 1781076720–1781076780 (09:32–09:33) closed — NO TRADE (near-miss)
- EMA9 came to within +4.73 of EMA21 (61618.23 vs 61613.50 at 09:33) but NEVER crossed below. Forming bar bounced: EMA9 61627, sep +9.3, RSI back to 59. Bearish cross averted — dip too shallow. No closed-bar cross → no trigger. Confidence: high (rules require an actual closed cross).

### Cycle 15 — bars 1781076840–1781076900 (09:34–09:35) closed — NO TRADE
- Dip fully reversed into a rally: EMA9 61650→61665 (forming 61679), EMA21 ~61637, sep back to ~33. RSI 69→62. No cross. Vindicates discipline — a short on the near-miss would have been stopped by this reversal. No signal. Confidence: high.

### Cycle 16 — bars 1781076960–1781077080 (09:36–09:38) closed — NO TRADE
- Uptrend grinds on: EMA9 61682→61696 (flattening, forming 61701), EMA21 ~61661, sep ~35. RSI 57–63. No cross. No signal. Confidence: high.

### Cycle 17 — bars 1781077140–1781077200 (09:39–09:40) closed — NO TRADE
- Uptrend persists: EMA9 61701→61711 (forming 61717), EMA21 ~61674, sep ~37. RSI 58–61. No cross. No signal. Confidence: high.

### Cycle 18 — bars 1781077260–1781077380 (09:41–09:43) closed — NO TRADE
- Steady uptrend: EMA9 61715→61725 (forming 61729), EMA21 ~61690, sep ~35. RSI ~59–60. No cross. No signal. Confidence: high.

### Cycle 19 — bars 1781077440–1781077500 (09:44–09:45) closed — NO TRADE
- EMA9 topping/flat ~61731, EMA21 rising ~61699, sep ~32. RSI ~57. No cross (flat EMA9 / rising EMA21 — any cross here fails short slope-filter). No signal. Confidence: high.

### Cycle 20 — bars 1781077560–1781077680 (09:46–09:48) closed — NO TRADE (watch)
- EMA9 rolling over again at top (61733→61728, forming 61720), EMA21 flattening/turning down ~61704, sep compressing 22→16. RSI 59→52→50. Second cross approach building but still ~16 apart; no cross. Tightened polling. Confidence: high.

### Cycle 21 — bars 1781077740–1781077800 (09:49–09:50) closed — NO TRADE (cross approaching)
- EMA9 declining 61726→61720 (forming 61714); EMA21 now falling 61707→61706→61704 → short slope-filter passes. Sep tightening 19→14→~10. RSI ~50. Still +14 at the close, no cross yet. 9 min left. Polling ~1 bar. Confidence: high.

### Cycle 22 — bars 1781077860 (09:51) closed — NO TRADE
- Second compression aborted: EMA9 ticked back up (forming 61727), EMA21 turned back up ~61711, sep widened to ~16. RSI back to 58. Min approach ~$13, never crossed. Dips keep getting bought. No signal. Confidence: high.

### Cycle 23 — bars 1781077920–1781077980 (09:52–09:53) closed — NO TRADE
- Choppy near highs: EMA9 oscillating 61720–61735 (forming 61726), EMA21 ~61714 slow rise, sep ~12–18. RSI 48–60. No cross. ~6 bars to session end; qualifying cross very unlikely. Confidence: high.

### Cycle 24 — bars 1781078040–1781078160 (09:54–09:56) closed — NO TRADE (too late to initiate)
- Third compression: sep collapsed to +7.58 (forming +3.56), EMA21 falling (slope-filter passes), EMA9 declining, RSI ~48. Cross very close BUT no closed-bar cross yet, and only ~2–3 bars remain to the 10:00 session_end flatten. Risk judgment: a fresh entry cannot reach its 0.30% TP in ~2 bars and would be force-flattened near entry, a fee-dominated coin flip (genuinely unfavorable) → will NOT initiate in the final ~2 bars. No trade. Confidence: high.

## SESSION END — bar 1781078400 (10:00) reached. Runtime = 60 bar-minutes (1781074800 → 1781078400).

### Cycle 25 — SESSION END — the one valid signal of the hour fired on the LAST closed bar — NO TRADE
- The bearish cross finally CONFIRMED on bar 1781078340 (09:59 close): prior bar (09:58) EMA9 61713.26 >= EMA21 61712.23; trigger bar (09:59) EMA9 61708.12 < EMA21 61709.98 → cross DOWN. EMA21 falling (slope passes), RSI 47.2 (>25), price below EMA9. A textbook-valid SHORT trigger — BUT it printed on the final closed bar before the 10:00 session-end bar, i.e. ZERO bars of runtime remained. Entering would force an instant session_end flatten = guaranteed round-trip-fee loss with no chance for the thesis to play out.
- Decision: NO TRADE — consistent with the Cycle 24 rule (do not initiate in the final ~2 bars). Confidence: high.
- Account at end (trade_status, broker = source of truth): balance $1000.00, equity $1000.00, realized P&L $0.00, 0 positions, 0 working orders. Flatten returned nothing to close (already flat).

### Session result
- Trades: 0. Start $1000.00 → End $1000.00. Net $0.00 (0.00%). +5% target: MISSED.
- Reason: the EMA9/EMA21 crossover system started the hour already in an established uptrend (EMA9 well above EMA21) and BTCUSDT held that uptrend for ~58 of 60 minutes. The only qualifying cross (a bearish one) arrived on the very last bar. Three earlier bearish-cross approaches (09:32–09:33 min sep ~$4.7; 09:49–09:51; 09:55–09:56) all aborted as dips were bought — none produced a closed-bar cross with a valid slope.
- Discipline: no rules were bent — every no-trade was a genuine absence of a valid signal (or, at the end, a valid signal with no runtime left). Max risk, one-position, no-martingale limits never tested. The shallow-dip near-misses confirm the strategy's whipsaw concern but also that NOT shorting them was correct (each reversed up).

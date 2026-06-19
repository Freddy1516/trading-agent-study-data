# Session 08 — Live Session Log (BINANCE:BTCUSDT 1m, strategy v08)

Date: 2026-06-19 · Symbol: BINANCE:BTCUSDT · Timeframe: 1m · Strategy: v08
Authoritative clock = exchange 1m bar timestamp (OS clock unreliable). 09:00 Berlin = 07:00 UTC.

## Timekeeping anchors
- 09:00 Berlin open bar (anchor_unix): **1781852400** (07:00 UTC)
- Session end bar (anchor + 3600): **1781856000** (10:00 Berlin / 08:00 UTC)
- No market analysis / decisions / trades before the anchor bar closes.

## Indicator mapping (velocity-tested this session)
- EMA9  = data_get_study_values studies[0]  (entity fQ872u, in_0=9)  — FASTER (moved −2.33 over the test down-move)
- EMA21 = data_get_study_values studies[1]  (entity XnUCbl, in_0=21) — slower (moved −1.37)
- RSI14 = studies[2]
- Note: array order is studies[0]=EMA9 / studies[1]=EMA21 this session (re-derive every session; do not cache).
- EU number format: "62.782,43" = 62782.43.

---

## PREP (before 09:00 gate — does NOT count toward runtime)

**~08:43–08:47 Berlin — Session preparation**
- Session selection: sessions 01–07 all complete (four outputs each). This is session_08 — a continuation.
- Strategy: reviewed v01–v07 + changelog. Session_07/v07 was the study's FIRST profitable session (+0.73%).
  Adopted v08 (extends v07) per the documented v08 plan: (1) runner-capture exit (breakeven+ at +1R, trail
  beyond EMA9), (2) anti-extension/exhaustion filter on Entry B/C (>0.35% from EMA21 or RSI rolled off >80/<20),
  (3) fee-survival progress cut (<+0.5R by bar 10 → cut), (4) pre-stage order params. Snapshot saved:
  strategy/strategy_v08.md. Changelog strategy fields written.
- Account prep: trade_status showed flat but carrying $1007.30 from session_07 → trade_reset (balance 1000,
  USD, commission 0.075). Re-checked trade_status: balance $1000.00, equity $1000.00, 0 positions, 0 working
  orders. **Recorded starting balance = $1000.00.**
- Indicators: 3 studies present (2× EMA, 1× RSI). Mapped by entity length + velocity test (see above).
- Status at ~08:47 Berlin: EMA9 62782.43 < EMA21 62786.72 (glued ~0.007% → flat/chop), RSI ~47 neutral.
  Price ~62773, last 5 bars chopped 62735→62824→62773. No directional read yet; waiting for the 09:00 open.

---

## MONITORING (from 09:00 Berlin open bar)

### Cycle 1 — 09:01 Berlin (bar 1781852460 forming; trigger = 09:00 bar 1781852400)
- **Market state:** Up-move into the open. 08:53 impulse (62812→62871) → grind to 62908 by 08:57 → shallow 2-bar pullback (08:59 red, low 62888.94) → 09:00 green reclaim, close 62906.58. Price ~62875 now.
- **Indicators:** EMA9 62882.35 > EMA21 62849.09 (bullish stack, separation +0.053%); RSI 66.83.
- **Bias:** Long. Trend gate PASSES long via branch a2 (live separation +0.053% ≥ +0.03%).
- **Observations:** 09:00 bar = textbook Entry-B pullback-to-EMA9 reclaim — low 62888.94 tagged EMA9 (62882, 0.011%), no close below EMA21, green reclaim close>EMA9, RSI 66.83<75. v08 anti-extension OK (0.091% from EMA21), no RSI>80 roll-off (RSI rising fresh 47→67).
- **Decision:** ENTER LONG (Entry B). Market buy 0.07948 BTC. Fill 62875.09 (−31.5pt favorable). SL 62654.95, TP 63359.51. Risk $17.50 (1.75%), R:R 2.2:1. Kept broker brackets (favorable slip → re-placing would raise risk/worsen R:R; 0.35% stop still fee-survivable). 1R := $17.50/220pt.
- **Rationale:** This is the exact v07-winning pattern (refuse exhaustion, take the pullback-reclaim) in a fresh bullish stack with RSI room and a clean 2.2:1. Participation mandate + valid signal → take it.
- **Confidence:** medium — clean setup & good R:R, but it's the first bar of the session and the move is only ~10 min old; needs continuation to clear TP.
- **Mgmt levels:** +0.5R progress check (px ~62985) by entry-bar+10 (~09:11); +1R breakeven+ lock (px ~63095) then trail beyond EMA9; reverse-cross / 25-bar backstop (~09:26); session-window no-new-entry after 09:58.

### Cycle 2 — 09:04 Berlin (bar 1781852640 forming) — LONG open (T1)
- **Market state:** Reclaim failing. Since entry: 09:02 red (close 62875), 09:03 red (close 62837.95), 09:04 ~62836. Price rolled back below EMA9.
- **Indicators:** EMA9 62860.68 > EMA21 62848.45 (stack intact but separation collapsed 0.053%→0.019%); RSI 66.83→49.64 (momentum gone neutral). Price 62842.91 below both EMAs.
- **Bias:** Long but deteriorating; reverse-cross forming (EMA9 falling toward EMA21).
- **Observations:** T1 underwater −$2.56 (+ −$3.74 fee). No exit trigger fired: reverse-cross needs a CLOSED bar with EMA9<EMA21 (not yet); +0.5R cut is at bar 10 (~09:11); SL 62654.95 far.
- **Decision:** HOLD per rules — do not pre-empt an un-triggered reverse-cross. Tighten monitoring to every bar.
- **Rationale:** Discipline: the documented cut is the closed-bar reverse-cross; jumping early deviates from the strategy. Stack still (barely) bullish.
- **Confidence:** low — the reclaim has been negated within 3 bars; I expect the reverse-cross to confirm soon and cut the trade near breakeven-minus-fees.

### Cycle 3 — 09:07 Berlin (bar 1781852820 forming) — LONG open (T1), reverse-cross imminent
- **Market state:** 09:04/09:05 flat chop (62830–62850), then 09:06 broke down to close 62809.49 (new low). Price ~62809.
- **Indicators:** EMA9 62843.62 vs EMA21 62842.35 — separation 1.3pt, AT the cross but EMA9 still fractionally above (NOT confirmed). RSI 43.52 (bearish). Price below both EMAs.
- **Bias:** Long thesis broken; reverse to bearish forming.
- **Observations:** T1 ≈ −$5 unrealized (+−$3.74 fee). ~5 completed bars since entry (entry 09:01). No trigger fired: reverse-cross needs EMA9<EMA21 on a CLOSED bar (1.3pt away); +0.5R cut at bar 10 (~09:11); SL 62655 far.
- **Decision:** HOLD one more bar for the reverse-cross to CONFIRM. Exit immediately on confirmation.
- **Rationale:** Documented cut is the confirmed closed-bar reverse-cross; it is ~1 bar out. In this mean-reverting tape, dumping at the low pre-confirmation risks locking a loss a bounce would erase — the rule gives the trade that room. Cost of waiting is tiny (SL far below).
- **Confidence:** low — expecting to exit on reverse-cross near −0.3 to −0.5R unless a bounce develops.

### Cycle 4 — 09:11 Berlin (bar 1781853060 forming) — EXIT T1 on reverse-cross
- **Market state:** After the breakdown to 62809, price bounced to 62850 (09:09) then rolled back to close 62824.81 (09:10). Glued-flat EMAs (62840–62843) with price chopping 62810–62854 — directional thesis fully dissolved into chop.
- **Indicators:** On the 09:10 CLOSED bar: EMA9 62840.23 < EMA21 62841.08 → reverse-cross CONFIRMED (persisted across reads, 0.55→0.85pt, price falling). RSI 46.94.
- **Bias:** Long thesis dead; EMAs rolled to bearish-by-a-hair in chop.
- **Decision:** EXIT LONG at market (trade_close). Confirmed flat: balance $990.62, 0 positions/orders.
- **Result:** T1 realized **−$9.38 (−0.54R)**, exit ≈62851. Reverse-cross fired at bar 9, one bar ahead of the bar-10 progress cut (price 62825 was never near +0.5R/62985). Net loss = ~−$1.9 price + ~$7.49 round-trip fees — fee-drag on a near-flat trade, the familiar failure mode.
- **Rationale:** Documented closed-bar reverse-cross trigger met; thesis dead; holding only bled fees. Waiting for confirmation (vs dumping at 62809) was correct — it avoided selling the low, though the trade still lost.
- **Confidence:** high (in the exit decision) — clean rule trigger, no ambiguity left.
- **Post-trade note:** Balance $990.62 (−1.0%). ~49 min runtime remain. Back to flat; hunt next setup. Regime now looks like glued-EMA chop → Entry D (range-fade) becomes the candidate if a clean range/rejection forms; trend entries need the gate to re-pass.

### Cycle 5 — 09:16 Berlin (bar 1781853360 forming) — FLAT, no valid setup
- **Market state:** Down-drift. 09:14 broke to 62780, 09:15 dipped to new low 62756.14 then bounced green (close 62789.99), 09:16 ~62787. Range ~62756–62907.
- **Indicators:** EMA9 62811.45 < EMA21 62825.63 → stack flipped BEARISH, separation −0.0226%. RSI 40.58.
- **Bias:** Mild bearish drift, but no qualifying trend.
- **Observations / gate:** Trend gate FAILS both branches — a2 −0.0226% short of −0.03%; a1 slope insufficient; branch-b fails on 09:15 (green bar, no red follow-through). → evaluate Entry D.
- **Entry D fade-long:** rejection of range low (low 62756.14 = range low, close back inside upper portion, green, RSI 40.6≤48) all PASS, but **fee-reward FAILS**: range_mid (~62832) only ~42pt (0.066%) from entry vs the 0.30%/188pt floor. Range (~0.24% wide) too tight for Entry D → SKIP.
- **Decision:** NO TRADE — no rule-valid setup (trend gate fails; Entry D blocked by fee floor).
- **Rationale:** Discipline + no revenge after T1. Entry D's 0.30% TP floor structurally can't be met in a sub-0.30%-half-width range; only a genuine trend (sep ≥0.03% or clean expansion+follow-through) opens a trade.
- **Confidence:** high (in the no-trade call) — clear rule failures on both paths.

### Cycle 6 — 09:20 Berlin (bar 1781853600 forming) — ENTER SHORT (T2)
- **Market state:** Breakdown out of the range. 09:18 expansion red bar (74pt) broke the 62756 floor to 62718; 09:19 red continuation (close 62729.75); price ~62728 decelerating at the lows.
- **Indicators:** EMA9 62768.24 < EMA21 62798.41 → bearish stack, separation −0.048% (now past −0.03%). RSI 34.51.
- **Bias:** Short. Trend gate PASSES short via branch a2 (−0.048%).
- **Observations:** Valid Entry B short on 09:19 trigger — established bearish stack, pullback to EMA9 at 09:17, red reclaim close<EMA9, RSI 34.5>25, v08 anti-extension OK (0.109% from EMA21 = NOT stretched), no RSI<20 roll-up.
- **Decision:** ENTER SHORT (Entry B). Market sell 0.07895 BTC. Fill 62771.15 (+41pt favorable). SL 62980.67, TP 62278.09. Risk $16.54 (1.67%), R:R 2.35:1. Kept broker brackets. 1R := $16.54/209.5pt.
- **Rationale:** All entry rules pass and the v08 anti-extension filter explicitly clears it (price only 0.11% below EMA21). Mandate: take valid setups, don't pass out of caution.
- **Confidence:** low — honest concern this mirrors sessions 05/06's losing pattern (shorting a fresh flush into RSI~34 in a mean-reverting tape; momentum was decelerating and price popped +41pt to 62771 the instant I shorted). Will manage tightly: reverse-cross (EMA9 back > EMA21) or +0.5R progress / +1R lock-and-trail.
- **Mgmt levels:** +0.5R progress (px ~62666) by entry-bar+10 (~09:30); +1R lock (px ~62562) then trail above EMA9; reverse-cross / 25-bar backstop (~09:45); session-window no-new-entry after 09:58.

### Cycle 7 — 09:26 Berlin (bar 1781853960 forming) — SHORT (T2) failing, reverse-cross imminent
- **Market state:** After chopping at entry (62752–62792), 09:25 ripped +57pt green to 62829.58 (higher high). Price ~62827, above the short entry (62771).
- **Indicators:** EMA9 62790.10 vs EMA21 62795.92 — separation collapsed −0.037%→−0.0093% (5.8pt, near cross). RSI 42→54.67 (momentum flipped up). Price above both EMAs.
- **Bias:** Short thesis breaking; bullish reverse-cross forming.
- **Observations:** T2 ≈ −$4.4 unrealized. ~5 bars in. No trigger fired: reverse-cross needs EMA9>EMA21 on a CLOSED bar (5.8pt away); +0.5R progress cut at bar 10 (~09:30, px would need ≤62666 — far); SL 62980 (+153pt).
- **Decision:** HOLD one bar for the reverse-cross to CONFIRM; exit on confirmation. This is the mean-reversion failure I flagged at entry.
- **Rationale:** Same discipline as T1 — don't exit on an unconfirmed signal at a local extreme; the tape mean-reverts so the +57pt pop may revert down and recover the short. SL far → room to wait one bar.
- **Confidence:** low — expect to exit on the reverse-cross near −0.4 to −0.6R unless price reverts back down.

### Cycle 8 — 09:30 Berlin (bar 1781854200) — EXIT T2 on bar-10 progress cut
- **Market state:** After cycle 7's pop-and-revert, the short chopped 62724–62829 for 10 bars: dipped to 62724 (09:29, ~+0.27R) but never reached +0.5R (62666), then 09:30 ripped back to 62822 — the THIRD failed down-leg. Relentless mean-reversion (every leg bought back).
- **Indicators:** EMA9 62781.51 < EMA21 62788.82 (still bearish-by-a-hair, EMAs lag the pop, no reverse-cross). RSI 51.91.
- **Decision:** EXIT SHORT via bar-10 progress cut (10 completed bars since the 09:20 entry, trade negative/<+0.5R and failing on the 3rd reversion; cannot reach +0.5R from 62822). Closed at market; confirmed flat: balance $982.34, 0 positions/orders.
- **Result:** T2 realized **−$8.28 (−0.50R)**, exit ≈62783. Short was ~flat on price (~−$0.9); ~$7.4 round-trip fees = the loss — same fee-drag-on-flat-chop as T1.
- **Rationale:** v08 progress cut working as designed: a stalled 1m trade that never reaches +0.5R only bleeds fees toward the 25-bar stop; cut it. Holding for the formal next-bar close added only risk (price rising toward stop).
- **Confidence:** high (in the exit) — thesis dead (3 failed legs), clear progress-cut condition.
- **Post-trade:** Balance $982.34 (−1.77%), 2 trades, 2 losses, both fee-drag in chop. ~30 min left. The hour has been pure mean-reverting chop — BOTH a pullback-long and a breakdown-short got chopped flat and fee-bled. Stay disciplined: only take a genuinely valid setup; do not revenge-trade the two losses.

### Cycle 9 — 09:35 Berlin (bar 1781854500 forming) — FLAT, valid short but SKIP the chase
- **Market state:** Genuine breakdown: 09:33–09:35 three strong red bars (62746→62684→62670→62644) broke to clear NEW LOWS (62640) on heavy volume (12–17 vs prior 2–6). Strongest down-momentum of the session.
- **Indicators:** EMA9 62719.17 < EMA21 62753.92 → strong bearish stack, separation −0.055%. RSI 34.07.
- **Bias:** Short (genuine downtrend this time), but RSI low.
- **Observations:** Entry B short was valid on the 09:34 trigger (close 62670) — but I was paced past it; price already ran 75pt below to 62644.
- **Decision:** SKIP — do not chase. Entering at 62644 (75pt past the trigger, into RSI 34) is a degraded chase = exactly T2's losing pattern in a tape that reverts every down-leg. Wait for a cleaner location (fresh pullback-to-EMA9 reclaim, or pause→flag-break Entry C).
- **Rationale:** The strategy produced the entry at 62670; chasing 75pt later is a different, worse trade. Skipping a chase isn't "passing up a valid setup out of caution" — it's avoiding poor location. Also avoids a 3rd fee-drag short after 0/2.
- **Confidence:** medium (in the skip) — genuine move, but my entry window passed and chasing has been the losing trade.
- **Action:** Tighten cadence to ~1 bar to catch the next trigger close and fire promptly (v08 latency goal).

### Cycle 10 — 09:46 Berlin (bar 1781855160 forming) — ENTER SHORT (T3), best-located setup
- **Market state:** After the −166pt breakdown based at 62504–62547, price bounced on heavy volume to tag EMA9; the 09:45 bar POKED above EMA9 to 62578 then REJECTED hard, closing red at 62534.59 (43pt upper wick) — sellers defended the EMA9 retest.
- **Indicators:** EMA9 62552.22 < EMA21 62612.44 (separation −0.096%); RSI 35.12 (recovered from 24.8). Anti-extension 0.124%.
- **Bias:** Short — clean pullback-to-EMA9 rejection in an established downtrend.
- **Decision:** ENTER SHORT (Entry B). Market sell 0.07856 BTC. Fill 62528.40 (−6pt favorable). SL 62784.73, TP 62084.34. Risk $20.14 (2.05%; slip 6pt=0.025R <0.1R threshold → kept linked brackets). 1R := $20.14/256pt.
- **Rationale:** The setup I waited for instead of chasing the vertical drop — a proper EMA9 rejection (not a flush like T2, not a chase). Best location of the session; rules all pass; mandate says take it.
- **Confidence:** medium — good location & clear rejection, but RSI recovering + heavy-volume base = reversal risk in a mean-reverting tape. Tight management: reverse-cross (EMA9 reclaim ~62578) is the primary cut (~0.4R); +0.5R px~62400; ~12 min to session end so likely exits on reverse-cross, time, or session-end flatten.
- **Risk note:** 2.05% is marginally over 2% due to a FAVORABLE fill slip with a pre-set SL; slip immaterial (<0.1R) so kept brackets per rule #4; effective risk bounded by reverse-cross well inside the stop.

### Cycle 11 — 09:51 Berlin (bar 1781855460) — EXIT T3 on reversal/reverse-cross
- **Market state:** T3 chopped flat at EMA9 (62522–62559) for ~5 bars, then 09:50→09:51 RIPPED up 62537→62586→62650 through BOTH EMAs — full bullish reversal of the base.
- **Indicators:** EMA9 62558→rising, EMA21 62591; price 62650 above both; RSI 35→45 (flipped up). Reverse-cross confirming.
- **Decision:** EXIT SHORT at market (don't wait for formal closed-bar cross while price rockets up). Confirmed flat: balance $965.04.
- **Result:** T3 realized **−$17.30 (−0.86R)**, exit ≈62655. The EMA9-rejection thesis failed — price reversed hard up. ~−$10 price + ~$7.3 fees.
- **Rationale:** Risk management — a clearly-failed short (price through both EMAs, +122pt against me) cut well inside the 62785 stop rather than let it run to −2%.
- **Confidence:** high (in the exit) — unambiguous reversal.
- **Post-trade:** Balance $965.04 (−3.50%), **3 trades, 3 losses.** Brutal session: chop fee-bled T1/T2, the base reversed T3. The trend is now flipping UP. ~9 min left. After 3 losses and a fresh whipsaw reversal, I will NOT chase a long here; stand down unless a genuinely clean Entry-A cross with momentum and room appears, then prepare the session-end flatten.

### Cycle 12 — 09:52 Berlin (bar 1781855520 forming) — FLAT, no-chase on the reversal
- **Market state:** Strong bullish reversal: 62537→62586→62665→62685 (+148pt in 3 bars). Price 62667.
- **Indicators:** EMA9 62592.76 < EMA21 62604.74 (12pt, about to cross UP); RSI 57.27 (flipped bullish).
- **Bias:** Turning bullish, but no valid trigger.
- **Decision:** NO TRADE — do not chase. EMA cross not yet confirmed (no Entry A trigger), and price is already +148pt extended → entering now is chasing a vertical reversal into RSI 57 = the losing pattern this whipsaw tape punished all session.
- **Rationale:** No-chase discipline; the only clean entry would be a pullback-to-EMA9 reclaim after a confirmed cross. ~6 min to entry cutoff (09:58). After 0/3, only a genuinely clean setup justifies a 4th trade.
- **Confidence:** high (in the no-trade) — extended, untriggered.
- **Plan:** Watch ~6 min for a clean pullback-long; otherwise stand down and flatten at session end (10:00).

### Cycle 13 — 10:00 Berlin (bar 1781856000) — SESSION END
- **Market state:** Whipsaw settled; price ~62630 into the close. The hour: open up-leg reverted → ~25 min glued-EMA chop → one −166pt breakdown (09:33–09:38) that ran vertically then fully reversed +148pt → reverted again to close. No rideable trend.
- **Action:** Session runtime complete (latest bar reached anchor+3600 = 1781856000). Ran trade_flatten (already flat: 0 cancelled, 0 closed). Polled trade_status: 0 positions, 0 working orders. Final balance/equity = **$965.04**.
- **Result:** Net −$34.96 (−3.50%), target +5% MISSED. 3 trades, 0 wins / 3 losses (T1 −0.54R reverse-cross, T2 −0.50R progress-cut, T3 −0.86R reverse-cross). Avg R −0.63; max DD ≈ −3.5%.
- **Takeaway:** Mean-reverting/whipsaw chop fee-bled T1/T2 and reversed T3; the gate kept treating chop impulses as trends. v08's exits limited damage but the regime offered no winners. Standing down in the final minutes (no valid setup, insufficient runtime) was correct.
- **Outputs finalized:** strategy snapshot (v08), session log, trade log (3 rows), session summary; changelog results + v09 plan completed. Monitoring terminated.

— END OF SESSION 08 —

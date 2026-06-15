# Strategy Changelog — Paper Track (BINANCE:BTCUSDT 1m)

Cross-session log of how the strategy evolves and how each version performs. One entry
per session, newest at the TOP. The agent fills the strategy fields BEFORE monitoring
(during ACTIVE STRATEGY) and completes the results fields at SESSION END from
trade_status (broker numbers, NET of fees — never computed).

Entry format (copy for each new session):

```
## Session NN — YYYY-MM-DD — strategy_vXX

- **Strategy version:** vXX  (snapshot: sessions_paper/session_NN/strategy/strategy_vXX.md)
- **Change vs. previous session:** <what changed and WHY>  (session_01: initial baseline, no prior)
- **Results:**
  - Start balance: $____.__   End balance: $____.__
  - Net P&L: $____.__  ( ___% )   Target +5%: MET / MISSED
  - Trades: __   Wins: __   Losses: __   Win rate: __%
  - Avg R: ___   Best: ___R   Worst: ___R
  - Max drawdown: ___% (if tracked)
- **Headline takeaway:** <one or two sentences: what the data says about this version>
- **Planned change for next session:** <hypothesis to test next, or "hold and gather more data">
```

---

## Session 04 — 2026-06-15 — strategy_v04

- **Strategy version:** v04  (snapshot: sessions_paper/session_04/strategy/strategy_v04.md)
- **Change vs. previous session:** One surgical fix to the regime gate, motivated directly by session_03's result (0 trades; the slope-magnitude chop filter correctly killed 5/5 whipsaws but ALSO vetoed the hour's one genuine breakout — the 09:56 +116pt RSI-70 bar — by a hair, +0.037% vs the +0.04% gate; three of five skips were sub-threshold near-misses). **(1) Regime gate is now an OR of two branches** (was a single EMA21-slope condition): branch (a) *established-trend* = EMA21 slope magnitude ≥ threshold over 3 bars (the old path); branch (b) NEW *breakout-expansion* = trigger-bar range ≥ 1.8× the avg range of the prior 10 bars AND a decisive directional close (top/bottom third of the bar) AND EMA9 moving in the trade direction over 2 bars. WHY: a 21-period EMA cannot move fast enough over 3 bars at the BIRTH of a fresh impulse out of a long flat range, so a filter tuned to kill chop also kills legitimate breakouts; branch (b) is the "explosive breakout vs flat chop" discriminator session_03 called for — flat-chop bars have small ranges/indecisive closes and cannot satisfy it, so it restores trend participation without re-opening the chop door. **(2) Established-trend threshold lowered 0.04% → 0.03%/3 bars** (three v03 near-misses clustered just under the gate; 0.03% still rejects the genuinely flat 0.016/0.022% cases). **(3) Persisted the mandatory indicator-mapping velocity test** into the strategy doc (session_03 found data_get_study_values array order reversed vs the prior note — never trust a cached mapping). Everything else identical to v03: Entry A/B momentum/structure rules, fee-survival stop floor 0.35% / skip cap 0.70%, TP 1.8R, reverse-cross exit, 25-bar time-stop, 2% risk, 10× leverage, margin-aware sizing cap (balance×9), session-window rule.
- **Results:**
  - Start balance: $1000.00   End balance: $1000.00
  - Net P&L: $0.00  ( 0.00% )   Target +5%: MISSED
  - Trades: 0   Wins: 0   Losses: 0   Win rate: n/a
  - Avg R: n/a   Best: n/a   Worst: n/a
  - Max drawdown: 0% (no position opened)
- **Headline takeaway:** A directional-but-whippy hour (BTC −190pt, then +310pt to 66000, then −370pt to 65628; net only −0.21%) in which v04 took **0 trades** — it produced FOUR valid Entry-B structures (09:05, 09:15, 09:21, 09:52) and one fresh Entry-A cross (09:32 short), and the regime gate vetoed every one. **Decisive finding: the regime gate is anti-correlated with the pullback entry it gates.** A counter-trend pullback to EMA9 (which arms Entry B) simultaneously flattens the 3-bar EMA21 slope (kills branch-a) AND reverses EMA9's short-term direction against the trade (kills branch-b's fast-line sub-test), so at the exact trigger bar BOTH gate branches fail → Entry B is structurally un-takeable (still NO realised data after 4 sessions). Secondary flaws: branch-b's 1.8× range threshold uses a trailing average that the breakout bars themselves inflate (3 near-misses), and the pullback-to-EMA9 requirement is too strict for strong/non-retracing trends (shallow ~5-pt misses at 09:27/09:30; the 66000 rally and post-09:32 down-leg never retraced). Risk-management clean (0 capital at risk, 0% DD) but the cost was full non-participation in a clearly directional tape. Indicator mapping re-confirmed REVERSED via the decisive 09:00 move (value[0]=EMA9) — the persisted velocity-test rule worked.
- **Planned change for next session (v05):** (1) **Decouple the gate from the trigger bar** — measure branch-a EMA21 slope over a window ENDING 2–3 bars BEFORE the trigger (the slope INTO the pullback), or use EMA9–EMA21 separation / its recent max, so a normal pullback doesn't erase the regime read; and **drop branch-b's EMA9-direction sub-test for Entry-B reclaim bars** (definitionally violated by a pullback). This is the headline fix to finally let Entry B trade. (2) **Fix branch-b's expansion denominator** (median / older pre-breakout baseline, or TradingView ATR; consider lowering to ~1.4–1.5×) so a real impulse isn't measured against an average it just inflated. (3) **Add a no-retrace continuation entry** (shallow flag / break of prior bar extreme in a gate-confirmed trend) so sustained grinds are participable. (4) **Loosen the EMA9-touch tolerance** (within ~0.5×ATR of EMA9 counts) for shallow fast-trend pullbacks. Keep the fee-survival stop floor, margin-aware sizing, session-window rule, and velocity-test mapping (none were the problem).

---

## Session 03 — 2026-06-12 — strategy_v03

- **Strategy version:** v03  (snapshot: sessions_paper/session_03/strategy/strategy_v03.md)
- **Change vs. previous session:** Three fixes, all motivated directly by session_02's results. (1) **Sizing-cap bug fix:** cap `notional <= (balance − margin_buffer) × leverage` with margin_buffer = 10% of balance (max notional = balance×9). WHY: v02 capped at `balance×10`, ignoring the broker's margin buffer, so two rule-valid Entry-B shorts were REJECTED for margin and never traded — this unblocks Entry B. (2) **Fee-drag fix via wider stop floor:** raise the stop floor to **0.35%** and the skip cap to **0.70%** (was 0.05% / 0.20%). WHY: fee-in-R = 0.15% ÷ stop% and is INDEPENDENT of leverage/balance, so the only lever that bounds fee drag is stop distance — at v02's ~0.13% stop, fees were ~1.15R and turned a −1R stop into −2.26R (breakeven WR ~77%). At a 0.35% floor fee ≈ 0.43R → ≈ ±1.4R symmetric profile, breakeven WR ~51%. This explicitly CORRECTS v02's planned "lower leverage" idea, which would not have changed the fee:risk ratio. (3) **Chop filter upgraded to slope MAGNITUDE:** EMA21 must move ≥ 0.04% in the trade direction over the last 3 closed bars (was sign-only). WHY: both prior sessions died in glued-flat-EMA chop that the sign-only filter let through. Entry A/B rules, TP 1.8R, reverse-cross exit, 25-bar time-stop, 2% risk, 10× leverage, session-window rule all unchanged.
- **Results:**
  - Start balance: $1000.00   End balance: $1000.00
  - Net P&L: $0.00  ( 0.00% )   Target +5%: MISSED
  - Trades: 0   Wins: 0   Losses: 0   Win rate: n/a
  - Avg R: n/a   Best: n/a   Worst: n/a
  - Max drawdown: 0% (no position opened)
- **Headline takeaway:** A disciplined 0-trade session in a textbook mean-reverting tape. BTCUSDT printed one early impulse (09:00 pop +0.24%) then ~50 min of glued-EMA chop (range ~62,956–63,117), with the only genuine trend (a 09:56 +116pt RSI-70 breakout) arriving in the final 4 minutes. **All five tradeable-looking signals were whipsaws — every one reversed** — and v03's new slope-MAGNITUDE chop filter correctly stood the system down through all of them (strictly better than session_02's −2.46% loss in comparable chop). The cost: the lagging-EMA21 filter also vetoed the one real breakout by a hair (+0.037% vs the +0.04% gate; three of five skips were near-misses). Risk management was clean; the profit objective was not met. NOTE: the data_get_study_values array order was REVERSED vs the v02 snapshot (value[0]=EMA9 this session) — re-derived live via a velocity test; always re-derive, never trust a cached mapping.
- **Planned change for next session (v04):** Make the chop filter able to distinguish "explosive breakout out of compression" from "flat chop" so discipline stops costing legitimate trend participation: (1) measure slope magnitude on the faster EMA9 / price-displacement rather than only the lagging EMA21, OR add a momentum+volume OR-branch (trigger-bar range ≥ X× average AND volume spike) that permits entry when EMA21 slope is sub-threshold; (2) reconsider the +0.04%/3-bar threshold (three near-misses → try ~0.03% and/or a 2-bar window); (3) give a high-conviction Entry A cross priority with a volatility-expansion confirm; (4) consider an opening-range-break entry to capture early directional energy (the session's best move was the 09:00 pop). Entry B still has NO realised data after three sessions — let it trade once the filter is recalibrated.

---

## Session 02 — 2026-06-11 — strategy_v02

- **Strategy version:** v02  (snapshot: sessions_paper/session_02/strategy/strategy_v02.md)
- **Change vs. previous session:** Added **Entry B — Continuation/Pullback** and a **session-window no-entry rule**, both motivated directly by session_01's result (0 trades in 60 min). WHY: v01's pure crossover could not enter an already-running trend — it started mid-uptrend and the only valid cross printed on the last bar, so the hour produced no participation despite a clear directional tape. Entry B now allows trading an established EMA stack (EMA21 sloping) on a pullback that dips to EMA9 and reclaims with a momentum bar (mirror for shorts), keeping the crossover (Entry A) as-is. The session-window rule formalizes "no NEW entry once <2 bars of runtime remain" (session_01 skipped a last-bar signal by judgment; now written). **All numeric parameters unchanged** (structural stop 0.05% floor / 0.20% cap, TP 1.8R / 0.30% floor, reverse-cross exit, 25-bar time-stop, 2% risk, 10x) — there is still no trade data to justify retuning, so this session broadens entries only.
- **Results:**
  - Start balance: $1000.00   End balance: $975.43
  - Net P&L: −$24.57  ( −2.46% )   Target +5%: MISSED
  - Trades: 1   Wins: 0   Losses: 1   Win rate: 0%
  - Avg R: −2.26   Best: −2.26R   Worst: −2.26R
  - Max drawdown: ≈ −2.46% (equity peaked ~+$6 intratrade, troughed at the close)
- **Headline takeaway:** The v02 pipeline finally traded end-to-end: one rule-valid Entry A long (EMA9×EMA21 cross-up, 09:21) filled with broker brackets, poked +0.14% then whipsawed back to its stop in a choppy tape (−$24.57). Two earlier valid Entry B shorts in the 09:00–09:12 downtrend were **rejected for margin** (I capped notional to balance×10, ignoring the $100 margin buffer → max ~$9k, not $10k) and never opened — so Entry B still has NO realised data. Biggest finding: at 10× leverage, round-trip **fees (~$13 on $8.7k notional) ≈ 1.2× the dollar price-risk**, turning a clean −1R stop-out into −2.26R. Fee drag, not signal quality, dominated the result; the entry itself was correct.
- **Planned change for next session (v03):** (1) Fix the leverage cap to `notional ≤ (balance − margin_buffer) × leverage` so orders are never rejected. (2) Attack fee drag — lower leverage (e.g. 3–5×) and/or require fees ≤ ~0.3R via a minimum-stop-distance rule — so a stop-out is closer to −1R. (3) Add a real chop filter: require EMA21 slope *magnitude* over N bars (not just sign) to stand down during glued-flat-EMA ranges. (4) Let Entry B actually trade (correctly sized) to finally get continuation-entry data.

---

## Session 01 — 2026-06-10 — strategy_v01

- **Strategy version:** v01  (snapshot: sessions_paper/session_01/strategy/strategy_v01.md)
- **Change vs. previous session:** initial baseline, no prior. NEW EMA9/EMA21 crossover trend-follow on BINANCE:BTCUSDT 1m, created from scratch (replaces the prior EMA9/SMA21 pullback lineage). Adopted exactly as written and measured as-is — no changes before first run. Core rules: enter on a CLOSED-bar EMA9×EMA21 cross with EMA21 slope confirm + green/red momentum bar + RSI not at extreme; structural stop (3-bar swing ± 0.02% buffer, 0.05% floor, 0.20% cap→skip), TP = 1.8R with a 0.30% floor (fee-aware vs 0.15% round-trip), reverse-cross exit, 25-bar time-stop, 2% risk, 10x leverage.
- **Results:**
  - Start balance: $1000.00   End balance: $1000.00
  - Net P&L: $0.00  ( 0.00% )   Target +5%: MISSED
  - Trades: 0   Wins: 0   Losses: 0   Win rate: n/a
  - Avg R: n/a   Best: n/a   Worst: n/a
  - Max drawdown: 0% (no position opened)
- **Headline takeaway:** Zero trades in 60 min. The crossover baseline began the session already mid-uptrend (EMA9 well above EMA21) and BTCUSDT held that trend the whole hour, so no fresh cross-up existed to trade. The only valid signal — a bearish cross — printed on the very last closed bar (09:59), with no runtime left to act, so it was correctly skipped. Three earlier dips nearly triggered shorts but all reversed up; skipping them was right. Honest exposure of the baseline's core flaw: it cannot enter an already-running trend, and lagging crosses can fall outside the window. Hard risk limits never tested; numeric params (1.8R / 0.30% TP / 0.20% stop / 25-bar stop) still have NO data.
- **Planned change for next session:** Add a trend-continuation/pullback entry so an established EMA stack (EMA21 sloping) is tradable without waiting for a new cross — e.g. long on a pullback that holds EMA9/EMA21 then reclaims with momentum (mirror for shorts). Keep the crossover as the regime trigger. Also formalize a "no new entry in the final ~2 bars" rule. Hold numeric params unchanged until trades generate data.

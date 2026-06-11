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

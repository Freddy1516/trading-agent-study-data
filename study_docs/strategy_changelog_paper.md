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

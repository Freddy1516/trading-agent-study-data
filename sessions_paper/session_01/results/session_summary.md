# Session 01 — Summary (Paper Track)

- **Session number:** 01 (first paper session — fresh baseline)
- **Symbol / timeframe:** BINANCE:BTCUSDT, 1-minute
- **Strategy used:** EMA9/EMA21 Crossover Trend-Follow v01 (adopted exactly as documented; snapshot in `../strategy/strategy_v01.md`)
- **Start time:** 09:00 Europe/Berlin — anchor bar unix 1781074800
- **End time:** 10:00 Europe/Berlin — bar unix 1781078400
- **Runtime:** 60 minutes of market/bar time (measured from exchange bar timestamps; OS clock unreliable here)
- **Starting balance:** $1000.00 (trade_reset, confirmed via trade_status; 0.075%/side commission, 10:1 leverage)
- **Ending balance:** $1000.00 (trade_status; broker = source of truth)

## Session objective result
- **Net P&L:** $0.00 (**0.00%**)
- **+5% target:** **MISSED**
- The objective is to profit; no profit was made because the strategy produced **no actionable signal** within the session window (see Trade review).

## Number of trades
- **0** (0 wins / 0 losses). The trade log contains the header only.

## Market conditions
- BTCUSDT spent essentially the entire hour in an **established uptrend**. At the 09:00 open EMA9 already sat well above EMA21 (≈ +22) and the spread widened to ~+53 by 09:21 as price climbed from ~61,477 to a ~61,735 high.
- It was a "buy-the-dip" tape: three separate pullbacks compressed the EMAs toward a bearish cross (09:32–09:33 to within ~$4.7; 09:49–09:51; 09:55–09:56) but each was bought back up before a closed-bar cross printed.
- RSI oscillated mostly 45–74, never giving an exhaustion (>75) or oversold (<25) block.
- Net move over the hour: roughly +0.4% (≈ 61,477 → ~61,700), a slow grind, not a clean trending leg with a fresh entry.

## Trade review
- The strategy enters **only on a closed-bar EMA9×EMA21 cross**. The session began mid-trend (EMA9 already above EMA21), so there was no fresh **cross-up** to trade, and a **cross-down** required a real selloff turning EMA21 down.
- The single valid trigger of the whole hour — a bearish cross — confirmed on the **last closed bar (09:59, 1781078340)**: prior bar EMA9 ≥ EMA21, trigger bar EMA9 61708.12 < EMA21 61709.98, EMA21 falling (slope passes), RSI 47.2. It arrived with **zero runtime left**; taking it would have forced an instant session-end flatten = guaranteed ~round-trip-fee loss. Correctly skipped (pre-committed rule, Cycle 24).
- Earlier near-misses were correctly skipped: none was a closed-bar cross, and every one reversed back up — a short there would have been stopped.

## Risk review
- Hard limits (max 2% risk, one position, no martingale, no revenge trading) were **never tested** — no position was opened.
- Capital fully preserved ($1000 → $1000), but per the protocol capital preservation is **not** the objective; this is a flat, target-missed result, not a "win."
- No fees incurred (no fills).

## Weaknesses (of this strategy version, exposed this session)
1. **Mid-trend blind spot:** a pure crossover gives no entry when you arrive after the cross. An already-trending market can yield a full hour of zero trades despite a clear directional bias and a ~+0.4% move that was tradable by other means.
2. **Cross-timing risk:** the only valid signal landed on the final bar — crossovers are lagging, so signals cluster at turns and can fall outside a fixed window.
3. **Whipsaw confirmed in miniature:** three shallow dips nearly triggered shorts; the slope filter + closed-bar requirement saved us, but this shows how noisy a bare 9/21 cross is on 1m.
4. **No way to participate in an existing trend:** no pullback/continuation entry, so strong trends without a fresh cross are entirely missed.

## Improvements for the next session (hypotheses to test)
1. **Add a trend-continuation / pullback entry** alongside the cross: e.g., when already in a confirmed EMA stack with EMA21 sloping, allow a long on a pullback that holds EMA9/EMA21 and reclaims with momentum — so an established trend is tradable without waiting for a new cross.
2. **Consider faster EMA pair or add a "stretch then re-pinch" re-arm** so the system can act on the first pullback rather than only on the cross.
3. **Session-window awareness:** treat signals in the final few bars as no-trade by rule (already applied via judgment) and document it explicitly in the strategy.
4. Gather more sessions before tuning numeric params (1.8R, 0.30% TP floor, 0.20% stop cap, 25-bar time-stop) — none were exercised, so there is still **no data** on their quality.

## Strategy changes made before the session
- **None.** Per protocol, session_01 adopts the documented base strategy exactly as written and measures it as-is. The changelog strategy fields were filled before monitoring; results filled at session end.

## Headline
A 60-minute live paper session on BTCUSDT 1m produced **zero trades and 0.00% P&L**: the EMA9/EMA21 crossover started mid-uptrend and the market held that trend, so no valid cross signal appeared until the final bar (too late to act). The result is an honest exposure of the baseline's main flaw — it cannot enter an already-running trend — and motivates adding a pullback/continuation entry next session.

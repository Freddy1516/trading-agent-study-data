# Active Strategy (Paper) — EMA9/EMA21 Crossover Trend-Follow (BINANCE:BTCUSDT 1m)

Version: v01 (NEW baseline created from scratch — replaces the prior EMA9/SMA21 pullback lineage)
Symbol: BINANCE:BTCUSDT — Timeframe: 1m
Execution: live TradingView Paper Trading via trade_* tools.
This file is DOCUMENTATION the agent reads and acts on with its own judgment.

## Rationale

Fresh baseline for the paper track. Goal is the simplest possible mechanical,
readable, measurable trend-follow system so later sessions have a clean reference to
improve on. It is a dual-EMA crossover: go with the trend the moment the fast EMA
crosses the slow EMA, confirmed by a light trend filter, with a structural stop and a
fixed-R target. Designed FEE-AWARE: with 0.075%/side (~0.15% round-trip) commission,
the target must clear costs to have positive expectancy. Crossovers whipsaw in chop —
the trend-slope filter and the reverse-cross exit exist specifically to limit that
bleed; expect this baseline to be honest but unspectacular until refined.

## Indicators (read LIVE from TradingView — never computed)

- EMA9  = "Moving Average Exponential", length 9, source close   (fast line)
- EMA21 = "Moving Average Exponential", length 21, source close  (slow line)
- RSI14 = "Relative Strength Index", length 14                   (optional sanity check)

Reliability handling (IMPORTANT — two studies share the display name "Moving Average
Exponential"):
- Add both EMAs, then call chart_get_state and capture the distinct ENTITY ID of each
  (fast=9, slow=21). Read their values via data_get_study_values and map by entity ID +
  configured length, NOT by name — same-named studies can otherwise collapse in the
  data window.
- After adding/changing any study, wait ~4s before reading; values populate on a delay.
- Verify ONCE during account prep that the two EMAs return two DISTINCT numeric values
  (fast and slow differ). If they collapse or cannot be read reliably, fix before
  trading (e.g. confirm both are visible, re-read after settle). Do not trade on an
  unreadable indicator.

## Bias / Regime

- Bullish: EMA9 > EMA21 ; Bearish: EMA9 < EMA21
- Trend-slope filter (anti-whipsaw): the slow EMA21 must be sloping in the trade
  direction — EMA21 now > EMA21 one bar ago for longs; EMA21 now < EMA21 one bar ago
  for shorts. A flat/counter slope means chop → no trade.

## Entry (evaluated on a CLOSED 1m trigger bar)

A signal fires only on the bar where the cross actually occurs.

LONG — all must hold:
1. Cross up: on the prior closed bar EMA9 <= EMA21, on the trigger bar EMA9 > EMA21.
2. Trend-slope filter passed (EMA21 rising).
3. Momentum confirm: trigger bar closes GREEN (close > open) AND close > EMA9.
4. RSI14 not overbought (< 75) — skip exhaustion entries.

SHORT — mirror:
1. Cross down: prior bar EMA9 >= EMA21, trigger bar EMA9 < EMA21.
2. Trend-slope filter passed (EMA21 falling).
3. Momentum confirm: trigger bar closes RED (close < open) AND close < EMA9.
4. RSI14 not oversold (> 25).

Entry = MARKET order placed the moment the trigger confirms (fills ≈ trigger close).
SL/TP attached as brackets on the same trade_place call.
One trade per cross: do not re-enter on the same cross after an exit; wait for a fresh
opposite-then-same cross sequence.

## Stop-Loss (volatility-relative, structural)

- Long: stop = min(low of trigger bar and the 2 prior bars) - buffer
- Short: stop = max(high of trigger bar and the 2 prior bars) + buffer
- buffer = 0.02% of price
- Floor: stop_distance >= 0.05% of price (avoid noise stops)
- Cap: if stop_distance > 0.20% of price, SKIP the setup (entry too far from structure / poor R)

## Take-Profit (fee-aware)

- TP = entry +/- R_mult * stop_distance, R_mult = 1.8.
- Floor: TP distance must be >= 0.30% of price (clears ~0.15% round-trip with margin).
  If 1.8R is below that floor, widen TP to the floor.

## Reverse-Cross Exit (agent-managed)

- If, while the position is open, the EMAs cross back against the position on a CLOSED
  bar (long open and EMA9 crosses below EMA21; short open and EMA9 crosses above EMA21),
  close at market with trade_close — the trend premise is gone. Then poll trade_status
  until flat. This is in addition to the broker-held SL/TP brackets.

## Time-Stop

- 25 completed 1m bars after entry. If no bracket and no reverse-cross has exited by
  then, close at market (trade_close), then poll trade_status until flat.

## Position Sizing

- risk_usd = 2% * current balance (from trade_status)
- stop_distance = |entry - stop| in USD (per 1 BTC)
- size_btc = risk_usd / stop_distance
- notional = size_btc * entry ; leverage cap: notional <= balance * 10. If exceeded,
  reduce size_btc to the cap (realized risk then < 2%, acceptable).
- Round size_btc to 5 decimals.

## Execution & Recording (FIXED by protocol)

- Entry/exit/PnL are read from trade_status (broker is source of truth); PnL is NET of fees.
- SL/TP sent as brackets on the trade_place call; broker manages them.
- Reverse-cross and time-stop exits are the agent's responsibility (trade_close), not the broker's.
- After place/close/flatten, poll trade_status until the expected state is reached.

## Risk / Conduct

- Max one open position. Risk always 2% of current balance — never increased after a loss.
- "No trade" is valid; skip flat-slope/chop and poor-R setups. Do not modify this strategy mid-session.

## Known Limitations (revisit next session)

- Bare EMA crossover whips in chop; the slope filter is a first-pass guard, untested on BTCUSDT 1m.
- 1.8R + 0.30% TP floor, 0.20% stop cap, EMA lengths (9/21) and 25-bar time-stop are all first guesses.
- Reverse-cross exit may close winners early during pullbacks; needs win-rate/expectancy data to judge.
- Single timeframe; no higher-TF trend confirmation.

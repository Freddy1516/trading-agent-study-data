# Active Strategy (Paper) — EMA9/EMA21 Trend-Follow + Continuation Entry (BINANCE:BTCUSDT 1m)

Version: v02 (extends v01 — adds a pullback/continuation entry + a final-bars no-entry rule;
all numeric parameters unchanged)
Symbol: BINANCE:BTCUSDT — Timeframe: 1m
Execution: live TradingView Paper Trading via trade_* tools.
This file is DOCUMENTATION the agent reads and acts on with its own judgment.

## What changed vs v01 (and WHY)

v01 produced 0 trades in 60 min: it began mid-uptrend, so there was no fresh cross to
trade, and the only valid cross printed on the last bar. Core flaw: a pure crossover
cannot enter an already-running trend. v02 fixes exactly that, without touching any tuning
number (there is still no trade data to justify retuning):

1. **NEW Entry B — Continuation / Pullback.** Lets an already-established EMA stack be
   traded on a pullback-and-reclaim, so a trend without a fresh cross is no longer a full
   hour of zero participation. The crossover (Entry A) is kept as-is.
2. **NEW Session-window rule.** Formalizes "no NEW entry in the final ~2 bars" — session_01
   skipped a last-bar signal by judgment; now it is a written rule (avoids a forced
   session-end flatten = near-guaranteed round-trip-fee loss).
3. **Everything else identical to v01:** indicators, slope filter, RSI gates, structural
   stop (0.05% floor / 0.20% cap→skip), TP 1.8R / 0.30% floor, reverse-cross exit, 25-bar
   time-stop, 2% risk, 10x leverage. Broadening entries only — tuning held until trades
   generate data.

## Rationale

Simple, readable, mechanical trend-follow. Go with the trend either on a fresh EMA cross
(Entry A) OR on a pullback that holds the stack and reclaims with momentum (Entry B),
confirmed by a light slope filter, with a structural stop and a fixed-R, fee-aware target.
With 0.075%/side (~0.15% round-trip) commission the target must clear costs for positive
expectancy. Expect honest-but-unspectacular until refined.

## Indicators (read LIVE from TradingView — never computed)

- EMA9  = "Moving Average Exponential", length 9, source close   (fast line)
- EMA21 = "Moving Average Exponential", length 21, source close  (slow line)
- RSI14 = "Relative Strength Index", length 14                   (sanity gate)

Reliability handling (two studies share the display name "Moving Average Exponential"):
- Map each EMA by its ENTITY ID + configured length via data_get_indicator, NOT by name.
  data_get_study_values returns the EMAs in chart_get_state order; bind the value series to
  the entity whose `in_0` length matches (9 vs 21). Confirm the two values are distinct.
- This session's mapping (entity IDs are session-specific — re-derive each session):
  fQ872u = EMA9 (length 9, fast); XnUCbl = EMA21 (length 21, slow); wcuRKW = RSI14.
- After adding/changing any study, wait ~4s before reading; values populate on a delay.
- Study values reflect the LIVE (forming) bar. For closed-bar logic, read right after a new
  bar opens (the just-closed bar's value is then effectively fixed) and track the series
  across cycles to get "one bar ago".
- Do not trade on an unreadable indicator — resolve first.

## Bias / Regime

- Bullish: EMA9 > EMA21 ; Bearish: EMA9 < EMA21
- Trend-slope filter (anti-whipsaw): EMA21 must slope in the trade direction — EMA21 now >
  EMA21 one bar ago for longs; EMA21 now < EMA21 one bar ago for shorts. Flat/counter slope
  = chop → no trade.

## Entry A — Crossover (evaluated on a CLOSED 1m trigger bar) [unchanged from v01]

Fires only on the bar where the cross actually occurs.

LONG — all must hold:
1. Cross up: prior closed bar EMA9 <= EMA21, trigger bar EMA9 > EMA21.
2. Trend-slope filter passed (EMA21 rising).
3. Momentum: trigger bar closes GREEN (close > open) AND close > EMA9.
4. RSI14 < 75 (skip exhaustion).

SHORT — mirror:
1. Cross down: prior bar EMA9 >= EMA21, trigger bar EMA9 < EMA21.
2. Trend-slope filter passed (EMA21 falling).
3. Momentum: trigger bar closes RED (close < open) AND close < EMA9.
4. RSI14 > 25.

## Entry B — Continuation / Pullback (NEW; evaluated on a CLOSED 1m trigger bar)

For an ALREADY-established trend (no fresh cross this bar). Complements Entry A.

LONG continuation — all must hold:
1. Established bullish stack: EMA9 > EMA21 on the trigger bar AND already > EMA21 on the
   prior closed bar (i.e., NOT a just-now cross — that is Entry A's job).
2. Trend-slope filter passed (EMA21 rising).
3. Pullback occurred: within the last 3 closed bars (incl. trigger), price dipped to the
   fast line — the LOW of the trigger bar or one of the 2 prior bars was <= EMA9 — while
   the trend stayed intact (no closed bar in that window CLOSED below EMA21).
4. Reclaim with momentum on the trigger bar: closes GREEN (close > open) AND close > EMA9.
5. RSI14 < 75.

SHORT continuation — mirror:
1. Established bearish stack: EMA9 < EMA21 on trigger AND prior closed bar.
2. Trend-slope filter passed (EMA21 falling).
3. Pullback: within the last 3 closed bars a HIGH was >= EMA9, no closed bar CLOSED above
   EMA21.
4. Reclaim: trigger bar closes RED (close < open) AND close < EMA9.
5. RSI14 > 25.

One entry per pullback: after a continuation trade exits, require a FRESH pullback (a new
dip touching EMA9 after price has moved away from it) before another Entry-B trade in the
same trend. Do not stack into the same pullback.

Entry priority / dedupe: on a given closed bar, if Entry A fires, take it as the cross
trade; otherwise evaluate Entry B. Never two entries on one bar; max one open position.

## Order placement

Entry = MARKET order placed the moment the trigger confirms (fills ≈ trigger close).
SL/TP attached as brackets on the same trade_place call. The recorded entry price is the
ACTUAL fill read back from trade_status.

## Stop-Loss (volatility-relative, structural) [unchanged]

- Long: stop = min(low of trigger bar and the 2 prior bars) - buffer
- Short: stop = max(high of trigger bar and the 2 prior bars) + buffer
- buffer = 0.02% of price
- Floor: stop_distance >= 0.05% of price (avoid noise stops)
- Cap: if stop_distance > 0.20% of price, SKIP the setup (entry too far from structure)

## Take-Profit (fee-aware) [unchanged]

- TP = entry +/- 1.8 * stop_distance.
- Floor: TP distance >= 0.30% of price (clears ~0.15% round-trip with margin). If 1.8R is
  below the floor, widen TP to the floor.

## Reverse-Cross Exit (agent-managed) [unchanged]

- If, while the position is open, the EMAs cross back against the position on a CLOSED bar
  (long open and EMA9 crosses below EMA21; short open and EMA9 crosses above EMA21), close
  at market with trade_close, then poll trade_status until flat. In addition to the
  broker-held SL/TP brackets.

## Time-Stop [unchanged]

- 25 completed 1m bars after entry. If neither bracket nor reverse-cross has exited by then,
  close at market (trade_close), then poll until flat.

## Session-window rule (NEW)

- Do NOT place a NEW entry (A or B) once fewer than 2 full 1m bars of runtime remain — i.e.,
  no new entry on the bar at/after anchor+3480 (the 09:58 bar) through session end.
- Managing an already-open position continues normally (brackets, reverse-cross, time-stop,
  and the session-end flatten still apply).

## Position Sizing [unchanged]

- risk_usd = 2% * current balance (from trade_status)
- stop_distance = |entry - stop| in USD (per 1 BTC)
- size_btc = risk_usd / stop_distance
- notional = size_btc * entry ; leverage cap: notional <= balance * 10. If exceeded, reduce
  size_btc to the cap (realized risk then < 2%, acceptable).
- Round size_btc to 5 decimals.

## Execution & Recording (FIXED by protocol)

- Entry/exit/PnL are read from trade_status (broker is source of truth); PnL is NET of fees.
- SL/TP sent as brackets on the trade_place call; broker manages them.
- Reverse-cross and time-stop exits are the agent's responsibility (trade_close).
- After place/close/flatten, poll trade_status until the expected state is reached.

## Risk / Conduct

- Max one open position. Risk always 2% of current balance — never increased after a loss.
- "No trade" is valid only when no rule-valid setup exists; skip flat-slope/chop and poor-R
  setups. Do not modify this strategy mid-session.

## Known Limitations (revisit next session)

- Entry B is new and untested on BTCUSDT 1m; the "pullback = low touched EMA9" definition is
  a first guess and may over- or under-fire.
- Bare EMA crossover whips in chop; the slope filter is a first-pass guard.
- 1.8R + 0.30% TP floor, 0.20% stop cap, EMA lengths (9/21), 25-bar time-stop, and the
  2-bar session-window cutoff are all first guesses — still little/no trade data.
- Reverse-cross exit may close winners early during pullbacks; needs expectancy data.
- Single timeframe; no higher-TF trend confirmation.

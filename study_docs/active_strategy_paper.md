# Active Strategy (Paper) — EMA9/EMA21 Trend-Follow + Continuation Entry (BINANCE:BTCUSDT 1m)

Version: v03 (extends v02 — fixes the sizing-cap bug, raises the stop floor to bound fee
drag, and upgrades the chop filter to a slope-MAGNITUDE gate; entries A/B and TP unchanged)
Symbol: BINANCE:BTCUSDT — Timeframe: 1m
Execution: live TradingView Paper Trading via trade_* tools.
This file is DOCUMENTATION the agent reads and acts on with its own judgment.

## What changed vs v02 (and WHY)

v02 finally traded end-to-end but lost −2.46% on one trade and exposed two hard problems,
plus a recurring one. v03 attacks exactly those, with the changes justified by the data:

1. **FIX — sizing/leverage cap (bug).** v02 capped `notional <= balance*10`, ignoring the
   broker's margin buffer (usable margin ≈ balance − 10%). Two rule-valid Entry-B shorts in
   the only trending part of the hour were REJECTED for margin and never opened. v03 caps
   `notional <= (balance − margin_buffer) * leverage` with margin_buffer = 10% of balance
   (→ max notional = balance×9). This unblocks Entry B so it can finally produce data.

2. **FIX — fee drag via a wider stop floor (the headline expectancy fix).** Round-trip fees
   are ~0.15% of NOTIONAL. In R-units, fee_R = 0.15% ÷ stop_distance% — and this ratio is
   **independent of leverage and balance** (lowering leverage shrinks absolute P&L but NOT
   the fee:risk ratio; this corrects v02's planned change #2). The ONLY lever that bounds
   fee drag is the stop distance. v02's ~0.13% stop → fee ≈ 1.15R → a clean −1R stop-out
   realised as −2.26R (breakeven WR ~77%, hopeless). v03 raises the stop FLOOR to **0.35%**
   (fee ≈ 0.43R) and the SKIP cap to **0.70%**, replacing v01/v02's 0.05% floor / 0.20% cap.
   Net profile becomes ≈ +1.37R win / −1.43R loss, breakeven WR ~51% (workable). Cost: the
   stop now usually sits FURTHER from structure than the raw swing — accepted, because the
   reverse-cross exit (below) is the normal cut and the wide stop is the catastrophe backstop.

3. **UPGRADE — chop filter (slope MAGNITUDE, not just sign).** Both sessions died in
   glued-flat-EMA ranges that the sign-only slope filter waved through. v03 requires EMA21 to
   have moved a minimum MAGNITUDE in the trade direction over the last 3 closed bars, so the
   system stands down in flat ranges (see Bias/Regime). First-guess threshold; revisit.

4. **Everything else identical to v02:** Entry A (crossover) and Entry B (continuation) rules,
   TP 1.8R / 0.30% TP floor, reverse-cross exit, 25-bar time-stop, 2% risk, 10x leverage,
   session-window no-entry rule. Leverage stays 10× (trade_reset sets 10:1); the fee fix is the
   stop floor, NOT leverage.

## Rationale

Simple, readable, mechanical trend-follow. Go with the trend either on a fresh EMA cross
(Entry A) OR on a pullback that holds the stack and reclaims with momentum (Entry B),
gated by a magnitude slope filter so it only fires in real trends, with a fee-survival stop
floor and a fixed-R, fee-aware target. With the wider stop floor the per-trade R profile is
roughly symmetric (≈ ±1.4R) instead of v02's lopsided −2.26R losses.

## Indicators (read LIVE from TradingView — never computed)

- EMA9  = "Moving Average Exponential", length 9, source close   (fast line)
- EMA21 = "Moving Average Exponential", length 21, source close  (slow line)
- RSI14 = "Relative Strength Index", length 14                   (sanity gate)

Reliability handling (two studies share the display name "Moving Average Exponential"):
- Map each EMA by its ENTITY ID + configured length via data_get_indicator, NOT by name.
  data_get_study_values returns the EMAs in chart_get_state order; bind the value series to
  the entity whose `in_0` length matches (9 vs 21). Confirm the two values are distinct.
- Entity IDs are session-specific — RE-DERIVE each session (do not reuse v02's IDs).
- After adding/changing any study, wait ~4s before reading; values populate on a delay.
- Study values reflect the LIVE (forming) bar. For closed-bar logic, read right after a new
  bar opens (the just-closed bar's value is then effectively fixed) and track the series
  across cycles to get "one bar ago" / "three bars ago".
- Do not trade on an unreadable indicator — resolve first.

## Bias / Regime

- Bullish: EMA9 > EMA21 ; Bearish: EMA9 < EMA21
- Trend-slope filter (anti-whipsaw, UPGRADED to magnitude):
  - LONG: EMA21 must be RISING with magnitude — (EMA21_now − EMA21_3bars_ago) / price >= 0.04%.
  - SHORT: EMA21 must be FALLING with magnitude — (EMA21_now − EMA21_3bars_ago) / price <= −0.04%.
  - Below threshold (flat / glued EMAs) = chop → NO trade, both entries.

## Entry A — Crossover (evaluated on a CLOSED 1m trigger bar) [unchanged]

Fires only on the bar where the cross actually occurs.

LONG — all must hold:
1. Cross up: prior closed bar EMA9 <= EMA21, trigger bar EMA9 > EMA21.
2. Trend-slope MAGNITUDE filter passed (EMA21 rising ≥ 0.04%/3 bars).
3. Momentum: trigger bar closes GREEN (close > open) AND close > EMA9.
4. RSI14 < 75 (skip exhaustion).

SHORT — mirror:
1. Cross down: prior bar EMA9 >= EMA21, trigger bar EMA9 < EMA21.
2. Trend-slope MAGNITUDE filter passed (EMA21 falling ≥ 0.04%/3 bars).
3. Momentum: trigger bar closes RED (close < open) AND close < EMA9.
4. RSI14 > 25.

## Entry B — Continuation / Pullback (evaluated on a CLOSED 1m trigger bar) [unchanged rules]

For an ALREADY-established trend (no fresh cross this bar). Complements Entry A.

LONG continuation — all must hold:
1. Established bullish stack: EMA9 > EMA21 on the trigger bar AND already > EMA21 on the
   prior closed bar (i.e., NOT a just-now cross — that is Entry A's job).
2. Trend-slope MAGNITUDE filter passed (EMA21 rising ≥ 0.04%/3 bars).
3. Pullback occurred: within the last 3 closed bars (incl. trigger), price dipped to the
   fast line — the LOW of the trigger bar or one of the 2 prior bars was <= EMA9 — while
   the trend stayed intact (no closed bar in that window CLOSED below EMA21).
4. Reclaim with momentum on the trigger bar: closes GREEN (close > open) AND close > EMA9.
5. RSI14 < 75.

SHORT continuation — mirror:
1. Established bearish stack: EMA9 < EMA21 on trigger AND prior closed bar.
2. Trend-slope MAGNITUDE filter passed (EMA21 falling ≥ 0.04%/3 bars).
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

## Stop-Loss (volatility-relative, structural; FEE-SURVIVAL FLOOR) [CHANGED]

- Raw structural stop:
  - Long: stop = min(low of trigger bar and the 2 prior bars) − buffer
  - Short: stop = max(high of trigger bar and the 2 prior bars) + buffer
  - buffer = 0.02% of price
- stop_distance = |entry − raw stop|, then clamp by percent-of-price:
  - **Floor: stop_distance >= 0.35% of price** (fee-survival; widen the stop to the floor if
    the raw structural stop is tighter — most 1m swings are). fee ≈ 0.43R at the floor.
  - **Cap: if raw stop_distance > 0.70% of price, SKIP the setup** (too volatile / poor
    location; fee ≈ 0.21R at the cap edge).

## Take-Profit (fee-aware) [unchanged]

- TP = entry +/- 1.8 * stop_distance (using the clamped stop_distance).
- Floor: TP distance >= 0.30% of price. With the 0.35% stop floor, 1.8R = 0.63% so this TP
  floor no longer binds in practice; kept as a safety floor.

## Reverse-Cross Exit (agent-managed) [unchanged — now the primary cut]

- If, while the position is open, the EMAs cross back against the position on a CLOSED bar
  (long open and EMA9 crosses below EMA21; short open and EMA9 crosses above EMA21), close
  at market with trade_close, then poll trade_status until flat. With the wider stop floor,
  the reverse-cross will usually trigger BEFORE the stop — so it is the normal exit and the
  wide stop is the catastrophe backstop (gap/fast move). In addition to broker SL/TP brackets.

## Time-Stop [unchanged]

- 25 completed 1m bars after entry. If neither bracket nor reverse-cross has exited by then,
  close at market (trade_close), then poll until flat.

## Session-window rule [unchanged]

- Do NOT place a NEW entry (A or B) once fewer than 2 full 1m bars of runtime remain — i.e.,
  no new entry on the bar at/after anchor+3480 (the 09:58 bar) through session end.
- Managing an already-open position continues normally (brackets, reverse-cross, time-stop,
  and the session-end flatten still apply).

## Position Sizing [CHANGED — margin-aware cap]

- risk_usd = 2% * current balance (from trade_status)
- stop_distance = clamped |entry − stop| in USD (per 1 BTC; floor 0.35%, see above)
- size_btc = risk_usd / stop_distance
- notional = size_btc * entry
- **Leverage cap: notional <= (balance − margin_buffer) * leverage**, with
  margin_buffer = 10% of balance and leverage = 10 → max notional = balance × 9.
  If exceeded, reduce size_btc to the cap (realized risk then < 2%, acceptable).
- Round size_btc to 5 decimals.
- (With the 0.35% stop floor, notional is ≈ risk_usd / 0.0035 ≈ $5.7k at $1000 balance — well
  under the ~$9k cap — so full 2% risk is normally used and the cap rarely binds.)

## Execution & Recording (FIXED by protocol)

- Entry/exit/PnL are read from trade_status (broker is source of truth); PnL is NET of fees.
- SL/TP sent as brackets on the trade_place call; broker manages them.
- Reverse-cross and time-stop exits are the agent's responsibility (trade_close).
- After place/close/flatten, poll trade_status until the expected state is reached.

## Risk / Conduct

- Max one open position. Risk always 2% of current balance — never increased after a loss.
- "No trade" is valid only when no rule-valid setup exists; skip flat-slope/chop (now via the
  magnitude filter) and >0.70%-stop setups. Do not modify this strategy mid-session.

## Known Limitations (revisit next session)

- The 0.35% stop floor is a fee-survival floor, not structural — it can sit beyond the real
  swing, so a normal pullback won't stop us (good) but a genuine structure break may run
  further before the stop (the reverse-cross exit is meant to catch that first).
- Entry B still has NO realised data (rejected for margin in v02); v03's sizing fix should let
  it trade — measure it this session.
- Chop-filter magnitude threshold (0.04%/3 bars), 1.8R reward, 0.35%/0.70% stop band, EMA
  lengths (9/21), 25-bar time-stop are first guesses — only ~1 trade of realised data so far.
- Single timeframe; no higher-TF trend confirmation.
</content>
</invoke>

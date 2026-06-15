# Active Strategy (Paper) — EMA9/EMA21 Trend-Follow + Continuation Entry (BINANCE:BTCUSDT 1m)

Version: v04 (extends v03 — upgrades the regime gate so an explosive breakout out of
compression can trade even when the lagging EMA21 slope is sub-threshold; lowers the
established-trend slope threshold 0.04%→0.03%; persists the indicator-mapping velocity
test. Entries A/B momentum rules, stop band, TP, exits, sizing, session window unchanged.)
Symbol: BINANCE:BTCUSDT — Timeframe: 1m
Execution: live TradingView Paper Trading via trade_* tools.
This file is DOCUMENTATION the agent reads and acts on with its own judgment.

## What changed vs v03 (and WHY)

v03 was measured in a textbook mean-reverting hour: its slope-MAGNITUDE chop filter
correctly stood the system down through 5/5 whipsaws (strictly better than v02's −2.46%
loss in comparable chop), but the SAME lagging-EMA21 gate also vetoed the session's one
genuine breakout — the 09:56 +116pt RSI-70 bar — by a hair (+0.037% vs the +0.04% gate),
and three of five skips were sub-threshold near-misses. Net result: 0 trades, profit
mandate missed, and Entry B STILL has no realised data after three sessions. The core
defect is structural: a 21-period EMA cannot move fast enough over 3 bars at the START of
a fresh impulse out of a long flat range, so a filter tuned to kill chop also kills the
birth of legitimate trends. v04 fixes exactly that, surgically:

1. **UPGRADE — regime gate becomes an OR of two branches (the headline change).** The old
   single condition ("EMA21 slope magnitude ≥ X over 3 bars") is replaced by a gate that
   passes if EITHER (a) the established-trend branch OR (b) a NEW breakout-expansion branch
   holds (see Bias/Regime). Branch (b) lets a compression breakout fire on a decisive,
   range-expanding momentum bar with fast-line (EMA9) agreement, even while EMA21 is still
   catching up. WHY: this is precisely the "explosive breakout vs flat chop" distinction
   session_03 identified — it restores trend participation without re-opening the chop door,
   because flat-chop bars have small ranges and indecisive closes and cannot satisfy (b).

2. **TUNE — established-trend slope threshold 0.04% → 0.03% per 3 bars.** WHY: three v03
   near-misses (+0.037%, +0.022%, +0.016%) clustered just under the gate; 0.03% still rejects
   the genuinely flat cases (0.016/0.022) but stops vetoing mild-but-real trends by a hair.
   Branch (a) remains the "sustained mild trend" path; branch (b) the "fresh explosive" path.

3. **PERSIST — indicator-mapping velocity test written into the indicator section.** WHY:
   session_03 found data_get_study_values array order REVERSED vs the prior snapshot's note;
   the mapping must be re-derived live every session, never assumed.

4. **Everything else identical to v03:** Entry A (crossover) & Entry B (continuation)
   momentum/structure rules, fee-survival stop floor 0.35% / skip cap 0.70%, TP 1.8R / 0.30%
   floor, reverse-cross exit, 25-bar time-stop, 2% risk, 10× leverage, margin-aware sizing
   cap (balance×9), session-window no-entry rule. Only the regime gate moved.

## Rationale

Simple, readable, mechanical trend-follow. Go with the trend on a fresh EMA cross (Entry A)
OR on a pullback that holds the stack and reclaims with momentum (Entry B). A setup may
proceed only if the regime gate confirms a real directional environment — either a sustained
EMA21 slope (branch a) OR a decisive volatility-expansion breakout bar with EMA9 agreement
(branch b). Fee-survival stop floor + fixed 1.8R fee-aware target keep the per-trade R
profile roughly symmetric (≈ ±1.4R). The job is to MAKE A PROFIT: take the valid setups the
gate produces; stand down only in genuine chop.

## Indicators (read LIVE from TradingView — never computed)

- EMA9  = "Moving Average Exponential", length 9, source close   (fast line)
- EMA21 = "Moving Average Exponential", length 21, source close  (slow line)
- RSI14 = "Relative Strength Index", length 14                   (sanity gate)

Reliability handling (two studies share the display name "Moving Average Exponential"):
- Map each EMA by its ENTITY ID + configured length via data_get_indicator (`in_0` = length:
  9 vs 21), NOT by name. data_get_study_values returns EMAs in chart_get_state order; bind
  value[i] to the entity at chart position i, then label by that entity's length.
- **Velocity cross-check (MANDATORY each session before the first trade):** read study values
  on two consecutive bars; the EMA that moves MORE per bar is EMA9 (faster). Confirm it equals
  the entity-length mapping. If they disagree, trust the velocity test and re-bind. In v03 the
  array order was reversed vs the prior note — NEVER trust a cached mapping.
- Entity IDs are session-specific — RE-DERIVE each session.
- data_get_study_values returns EU-formatted numbers ("65.818,86" = 65818.86) — parse accordingly.
- After adding/changing any study, wait ~4s before reading; values populate on a delay.
- Study values reflect the LIVE (forming) bar. For closed-bar logic, read right after a new
  bar opens (the just-closed bar's value is then ≈ fixed) and track the series across cycles
  to get "one/two/three bars ago".
- Do not trade on an unreadable indicator — resolve first.

## Bias / Regime

- Bullish stack: EMA9 > EMA21 ; Bearish stack: EMA9 < EMA21
- **Regime gate (anti-chop) — passes if EITHER branch holds, evaluated on the CLOSED trigger bar:**
  - **(a) Established-trend branch (sustained slope):**
    - LONG: (EMA21_now − EMA21_3bars_ago) / price ≥ +0.03%.
    - SHORT: (EMA21_now − EMA21_3bars_ago) / price ≤ −0.03%.
  - **(b) Breakout-expansion branch (fresh impulse out of compression):** ALL of —
    - Range expansion: trigger-bar range (high − low) ≥ 1.8 × the average range (high−low) of
      the prior 10 closed bars (raw OHLCV price data — not an indicator).
    - Decisive directional close: LONG → close ≥ high − 0.33×range (top third);
      SHORT → close ≤ low + 0.33×range (bottom third).
    - Fast-line agreement: LONG → EMA9_now > EMA9_2bars_ago; SHORT → EMA9_now < EMA9_2bars_ago.
  - If NEITHER branch holds → chop / no genuine direction → NO trade (both entries).
  - Note: a setup that only qualifies via (b) but whose structural stop > 0.70% of price is
    still SKIPPED by the stop cap below (too-volatile breakout = poor location).

## Entry A — Crossover (evaluated on a CLOSED 1m trigger bar)

Fires only on the bar where the cross actually occurs.

LONG — all must hold:
1. Cross up: prior closed bar EMA9 <= EMA21, trigger bar EMA9 > EMA21.
2. **Regime gate passes (branch a OR branch b), LONG direction.**
3. Momentum: trigger bar closes GREEN (close > open) AND close > EMA9.
4. RSI14 < 75 (skip exhaustion).

SHORT — mirror:
1. Cross down: prior bar EMA9 >= EMA21, trigger bar EMA9 < EMA21.
2. **Regime gate passes (branch a OR branch b), SHORT direction.**
3. Momentum: trigger bar closes RED (close < open) AND close < EMA9.
4. RSI14 > 25.

## Entry B — Continuation / Pullback (evaluated on a CLOSED 1m trigger bar)

For an ALREADY-established trend (no fresh cross this bar). Complements Entry A.

LONG continuation — all must hold:
1. Established bullish stack: EMA9 > EMA21 on the trigger bar AND already > EMA21 on the
   prior closed bar (NOT a just-now cross — that is Entry A's job).
2. **Regime gate passes (branch a OR branch b), LONG direction.**
3. Pullback occurred: within the last 3 closed bars (incl. trigger), price dipped to the
   fast line — the LOW of the trigger bar or one of the 2 prior bars was <= EMA9 — while the
   trend stayed intact (no closed bar in that window CLOSED below EMA21).
4. Reclaim with momentum on the trigger bar: closes GREEN (close > open) AND close > EMA9.
5. RSI14 < 75.

SHORT continuation — mirror:
1. Established bearish stack: EMA9 < EMA21 on trigger AND prior closed bar.
2. **Regime gate passes (branch a OR branch b), SHORT direction.**
3. Pullback: within the last 3 closed bars a HIGH was >= EMA9, no closed bar CLOSED above EMA21.
4. Reclaim: trigger bar closes RED (close < open) AND close < EMA9.
5. RSI14 > 25.

One entry per pullback: after a continuation trade exits, require a FRESH pullback (a new dip
touching EMA9 after price has moved away from it) before another Entry-B trade in the same
trend. Do not stack into the same pullback.

Entry priority / dedupe: on a given closed bar, if Entry A fires, take it as the cross trade;
otherwise evaluate Entry B. Never two entries on one bar; max one open position.

## Order placement

Entry = MARKET order placed the moment the trigger confirms (fills ≈ trigger close). SL/TP
attached as brackets on the same trade_place call. Recorded entry price is the ACTUAL fill
read back from trade_status.

## Stop-Loss (volatility-relative, structural; FEE-SURVIVAL FLOOR)

- Raw structural stop:
  - Long: stop = min(low of trigger bar and the 2 prior bars) − buffer
  - Short: stop = max(high of trigger bar and the 2 prior bars) + buffer
  - buffer = 0.02% of price
- stop_distance = |entry − raw stop|, then clamp by percent-of-price:
  - **Floor: stop_distance >= 0.35% of price** (fee-survival; widen to the floor if the raw
    structural stop is tighter). fee ≈ 0.43R at the floor.
  - **Cap: if raw stop_distance > 0.70% of price, SKIP the setup** (too volatile / poor location).

## Take-Profit (fee-aware)

- TP = entry +/- 1.8 * stop_distance (using the clamped stop_distance).
- Floor: TP distance >= 0.30% of price (with the 0.35% stop floor, 1.8R = 0.63% so this rarely
  binds; kept as a safety floor).

## Reverse-Cross Exit (agent-managed — the primary cut)

- If, while the position is open, the EMAs cross back against the position on a CLOSED bar
  (long open & EMA9 crosses below EMA21; short open & EMA9 crosses above EMA21), close at
  market with trade_close, then poll trade_status until flat. With the wide stop floor the
  reverse-cross usually triggers BEFORE the stop — it is the normal exit; the wide stop is the
  catastrophe backstop. In addition to broker SL/TP brackets.

## Time-Stop

- 25 completed 1m bars after entry. If neither bracket nor reverse-cross has exited by then,
  close at market (trade_close), then poll until flat.

## Session-window rule

- Do NOT place a NEW entry once fewer than 2 full 1m bars of runtime remain — i.e., no new
  entry on the bar at/after anchor+3480 (the 09:58 bar) through session end. Managing an
  already-open position continues normally (brackets, reverse-cross, time-stop, session-end
  flatten still apply).

## Position Sizing (margin-aware cap)

- risk_usd = 2% * current balance (from trade_status)
- stop_distance = clamped |entry − stop| in USD per 1 BTC (floor 0.35%)
- size_btc = risk_usd / stop_distance
- notional = size_btc * entry
- **Leverage cap: notional <= (balance − margin_buffer) * leverage**, margin_buffer = 10% of
  balance, leverage = 10 → max notional = balance × 9. If exceeded, reduce size_btc to the cap
  (realized risk then < 2%, acceptable).
- Round size_btc to 5 decimals.
- (At the 0.35% stop floor, notional ≈ risk_usd / 0.0035 ≈ $5.7k at $1000 balance — under the
  ~$9k cap — so full 2% risk is normally used.)

## Execution & Recording (FIXED by protocol)

- Entry/exit/PnL read from trade_status (broker = source of truth); PnL is NET of fees.
- SL/TP sent as brackets on the trade_place call; broker manages them.
- Reverse-cross and time-stop exits are the agent's responsibility (trade_close).
- After place/close/flatten, poll trade_status until the expected state is reached.

## Risk / Conduct

- Max one open position. Risk always 2% of current balance — never increased after a loss.
- "No trade" is valid only when no rule-valid setup exists (regime gate fails both branches,
  or stop > 0.70%). No martingale, no revenge trading. Do not modify this strategy mid-session.

## Known Limitations (revisit next session)

- Branch (b) thresholds (1.8× range expansion, top/bottom-third close, EMA9 2-bar agreement)
  are first guesses — measure whether (b) catches real breakouts without admitting chop.
- The 0.35% stop floor is fee-survival, not structural — can sit beyond the real swing; the
  reverse-cross exit is meant to cut first.
- Entry B still has NO realised data after three sessions — the v04 gate should finally let it
  (or a breakout-branch entry) trade; measure it.
- No mechanism to take a piece of a clean trend that arrives in the final ~2 bars (session
  window correctly blocks it, but the profit cost is real).
- Single timeframe; no higher-TF confirmation. Slope thresholds and 1.8R still thin on data.

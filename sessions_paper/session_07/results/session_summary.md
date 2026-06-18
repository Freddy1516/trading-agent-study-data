# Session 07 — Summary (BINANCE:BTCUSDT 1m, Paper)

- **Session number:** 07
- **Date:** 2026-06-18
- **Strategy used:** v07 (snapshot: sessions_paper/session_07/strategy/strategy_v07.md) — EMA9/EMA21 trend-follow + continuation (A/B/C) + range-fade (D)
- **Start time:** 09:00 Europe/Berlin — anchor bar unix 1781766000 (07:00 UTC); BTC open ~64084
- **End time:** 10:00 Europe/Berlin — anchor+3600 = 1781769600 (flatten executed at ~10:00 real-time; data-feed bar timestamp lagged to ~09:58 due to renderer throttling)
- **Runtime:** 60 minutes of market/bar time
- **Starting balance:** $1000.00 (confirmed via trade_status after trade_reset; commission 0.075%/side, 10× leverage)
- **Ending balance:** $1007.30 (broker, net of all fees)

## Session objective result

- **Net P&L: +$7.30 ( +0.73% )** — Target +5%: **MISSED**
- **Milestone: this is the FIRST profitable session in the paper study's history.** Sessions 01–06 were all losses or flat (best prior result 0.00%). v07's anti-exhaustion gate + the disciplined wait-for-pullback produced the study's first winning trade and first green session.

## Trades (2)

| # | Entry | Dir | Fill in | Exit | Reason | Net P&L | R |
|---|---|---|---|---|---|---|---|
| T1 | Entry B (pullback-to-EMA9 reclaim), 09:19 trig | long | 64199.97 | ~64450 | time_stop (25 bars) | **+$12.03** | **+0.60R** |
| T2 | Entry B (pullback-to-EMA9 reclaim), 09:49 trig | long | 64474.01 | ~64510 | session_end | **−$4.73** | **−0.23R** |

- **Trades: 2 | Wins: 1 | Losses: 1 | Win rate: 50%**
- **Avg R: +0.19R | Best: +0.60R | Worst: −0.23R**
- **Max drawdown:** equity never went below the $1000 start (session stayed green throughout). From the intratrade equity peak (~$1015.8, T1 unrealized +$19.8 at the 64454 high) to the close, drawdown ≈ −0.85%.

## Market conditions

A two-phase hour. **Phase 1 (09:00–09:10): dead-flat low-volatility chop** — BTC pinned in a ~40pt band (64060–64100), EMAs glued (separation ~0%), RSI ~50, near-zero volume. No valid setup; trend gate failed, Entry D never armed (range too tight, <0.12%). **Phase 2 (09:10 on): a violent bear trap then a sustained uptrend** — a 09:10 breakdown to 64015 (broke 64060 support) was *fully reverted* within 2 bars (bear trap), then an explosive +170pt rally to 64184 (09:14–15), a pullback, and a clean grind up to **64499** by 09:47 (+0.76% off the lows). The last ~13 min went flat/topping (64440–64500). The tape's character: it punished both the early breakdown-chasers (the reverted spike) AND the spike-top buyers — but rewarded the **pullback-to-EMA9 continuation** in the confirmed up-leg.

## Trade review

- **T1 — the win (the session's signature trade).** v07's NEW anti-exhaustion gate did exactly its job: it **refused the 09:15 +170pt spike-top** (trigger-bar RSI ≳65 at the 64179 close — into exhaustion), so I did not chase the parabolic move. Instead I waited for the proper **Entry B pullback-to-EMA9 reclaim** at 09:19 (filled 64199.97). The long rode the grind up to a peak of +$19.8 (price 64454), never tagged the TP (64633) or a reverse-cross (EMA9 stayed above EMA21 the whole time), and exited on the **25-bar time-stop at +$12.03 (+0.60R)**. Textbook execution of the v07 thesis: skip the exhausted spike, buy the dip in the trend.
- **T2 — the loss (fee-drag on a flat trade).** A second Entry B at 09:52 (filled 64474.01), same setup, same uptrend — but the trend was now **extended (+280pt) and momentum was fading** (RSI had rolled 82→65). Rule-valid, taken per the participation mandate. The trend went flat immediately; the trade chopped around entry (−$2.5 to +$2), never hit TP or a reverse-cross, and was **session-end-flattened ~flat on price (+$2–3)** — which the ~$7.6 round-trip fees turned into **−$4.73 (−0.23R)**. A near-breakeven price outcome converted to a net loss by fees.

## Risk review

- Clean. Max ONE position throughout; both trades sized at 2% risk (T1 corrected to exactly 2.0% after re-placing the SL off the actual fill; T2 at 2.07% — marginally over from upward fill-slippage, left as-is to preserve the OCO-linked brackets rather than orphan them). No martingale, no revenge, no risk increase after a loss. Two fill-slippage events were detected and handled per v07 rule #4. Session never went negative; max drawdown from peak ≈ −0.85%.

## Weaknesses

1. **Fee drag still converts flat trades to losses.** T2's ~+$2 price outcome became −$4.73 net. The 0.40% stop floor caps fee-in-R but a trade that goes nowhere still bleeds ~0.2–0.4R to the ~0.15% round trip.
2. **No trailing/partial-profit exit.** T1's 25-bar time-stop fired at +0.60R while price was *still trending* (it ran to 64499 after my exit) — roughly +$15 of further upside left on the table, and ~$8 of open profit given back from the peak.
3. **No anti-extension / momentum-exhaustion filter for continuation entries.** T2 was a rule-valid Entry B taken into an extended, fading move (RSI rolled over from 82) — a low-expectancy late-cycle entry the rules don't currently screen.
4. **Gate friction on 1m down-legs persists.** A clean Entry-B SHORT at 09:12–13 was blocked (EMA separation −0.021% < the 0.03% gate). It turned out RIGHT here (the breakdown was a bear trap), but the 0.03% threshold remains a recurring friction.
5. **Execution latency.** Both entries were placed ~2–3 min after the trigger (deliberation + the throttled/frozen data feed), causing upward slippage on both longs (worse fills). The standalone-SL workaround on T1 also created OCO-orphan management overhead.
6. **Entry D still unvalidated (never armed).** The hour went from dead chop straight into a trend — never a clean horizontal range with an extreme rejection — so the new range-fade tool got no test for a 2nd straight version.

## Improvements for next session (v08)

1. **Add a runner-capture exit:** trail the stop (e.g. below EMA9, or to breakeven+ after +1R) and/or scale out a portion at +1R, so a strong trend like T1's isn't capped at +0.60R by the flat time-stop.
2. **Anti-extension / exhaustion filter for Entry B/C:** skip a continuation entry when price is stretched far from EMA21 (e.g. >~0.35%) OR RSI has rolled down from a recent >80 peak — would have screened out T2.
3. **Tighter fee-survival selectivity:** add a minimum-favorable-excursion rule (cut a trade that hasn't reached ~+0.5R within N bars before fees dominate), and/or only take entries whose realistic target in the time remaining clears ~3× the round-trip fee.
4. **Reduce execution latency:** pre-stage order parameters so the market order fires immediately on the trigger-bar close (less slippage, tighter risk).
5. **Keep (worked):** the v07 **anti-exhaustion gate** (it nailed the 09:15 spike-skip → directly enabled the T1 win), the **Entry B pullback-reclaim** logic (the session's profit engine), the **fee-survival stop floor**, **fill-based bracket sizing/re-placement**, **margin-aware sizing**, **session-window rule**, and the **velocity-test mapping** (study[0]=EMA9 again this session).

## Strategy changes made before the session (v06 → v07)

Three evidence-forced moves after 6 sessions / 4 trades all losses: **(1)** promote + actually arm **Entry D (range-fade)** as the primary chop tool (loosened range/flatness/RSI/close-portion gates); **(2)** add an **anti-exhaustion / location gate** on branch-b breakout entries (SHORT needs RSI≥35, LONG needs RSI≤65) to stop shorting flushes / buying blow-off tops; **(3)** directly **attack fee drag** (stop floor 0.35%→0.40%, absolute TP floors: trend ≥0.50%, Entry D ≥0.30%). Plus fill-based bracket computation (rule #4) and an Entry-A fresh-cross fix (read branch-b on the trigger OR the prior bar). All hard risk limits unchanged. **Verdict: v07's headline anti-exhaustion gate (#2) was decisive — it produced the study's first winning trade and first profitable session.**

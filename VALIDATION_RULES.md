# jCoin — Validation Rules

**Date:** 2026-09-18
**Why this file exists:** the previous "sealed" test window was not sealed — it was looked
at more than 1,000 times while choosing parameters and coins, so its "validated" label
carried little weight. This file draws a hard line going forward.

Acronyms: PF = profit factor (gross profit ÷ gross loss). MAR = annual return ÷ max
drawdown. ATR = average true range. OOS = out-of-sample (data never used to choose
parameters, coins, or strategy family).

## 1. The sealed-window rule

**2026-06-01 onward is the new sealed OOS window.** No parameter, coin, or strategy-family
choice may be made using any data from this window. This is not "use it carefully" — it is
"do not look at it while deciding anything."

- Selection (choosing params, coins, or strategy family) may use only data **before
  2026-06-01**.
- Any future selection process must use a **walk-forward** scheme or a **fresh holdout**
  that is declared, in writing, **before** anyone looks at it.
- Every evaluation that touches data from 2026-06-01 onward — even a "just checking" run —
  must be logged in the Looks Log below: date, script, config, coins, purpose. No exceptions
  for read-only or "informal" runs; a look is a look.

## 2. Looks Log

*(Rules §5–§9 are further down.)*

The first rows below summarize the historical looks that broke the previous seal (the
≥1,000 figure and how it was derived). All rows after the horizontal rule are logged going
forward, one row per evaluation.

| Date | Script | Config(s) | Coins | Purpose | Touched sealed window? |
|---|---|---|---|---|---|
| pre-2026-09-18 | `optimize_full.py` | 432 configs | 2 | Parameter grid search, full range incl. 2025–26 | Yes |
| pre-2026-09-18 | `grid_per_coin.py` | 28 configs | 4 | Per-coin grid, full range | Yes |
| pre-2026-09-18 | `validate_coins.py` → `validate_coins4.py` (4 scripts) | pass/fail gate | ~20 | Used 2025–26 pass/fail as the coin ADD/keep gate; `validate_coins4.py` docstring states the goal was "Joel wants XRP + HBAR promoted" | Yes |
| pre-2026-09-18 | (various, folded into above) | per-coin tuned init/trail (e.g. IMX 2.0/7.0) | 1+ | Per-coin parameter tuning using the same window | Yes |
| **Total (floor)** | — | **≥1,000 config-by-coin evaluations** (864 from `optimize_full.py` [432×2] + 112 from `grid_per_coin.py` [28×4] + additional coin-gate passes across ~20 coins in the `validate_coins*` series) | ~20 | Selection basis for the now-reverted 9-coin universe | Yes |
| 2026-09-18 | fresh replay, unmodified engine | live config | 9 | Confirm 40%-drawdown halt reproduces (Apr 2025→May 2026) | No (pre-06-01 only) |
| 2026-09-18 | fresh replay, unmodified engine | live config vs BTC+ETH vs 7-coin | 9 / 2 / 7 | Report clean OOS numbers for the audit — **results reported, not used to pick a config** | **Yes — logged for transparency; not a selection step** |
| 2026-10-14 | (protocol only, no runs) | — | — | Head-to-head protocol A vs B registered in §5 **before** any results | No |
| 2026-10-14 | `phase1_honest_a.py` (first baseline run, discarded) | A, fixed config | 2 | Unbounded 1m data let a few trades entered before 06-01 exit after it; numbers discarded, all reported results capped at 2026-05-31 | **Yes (minor leak, discarded)** |
| 2026-10-14 | `phase1_honest_a.py`, `basket_trend_backtest.py` | A fixed; B fixed + 2 report-only variants | 2 / ≤30 of 729 | Head-to-head on dev period; decision recorded in `pipeline/HEAD_TO_HEAD_2026-10.md` (A stays) | No |
| 2026-10-14 | `jcoin/research/sealed_confirmation.py` (`allow_sealed=True`) | A fixed, B fixed main | 2 / ≤30 per rebalance of 895 | Single §5 confirmation look (2026-06-01 → 09-30) | Yes — the one allowed look |
| 2026-10-18 | (protocol only, no runs) | — | — | A_LO spot long-only pass rule registered in §6 **before** any results | No |
| 2026-10-18 | `spot_long_only.py` | A_LO fixed; costs 1.00% (decision), 0.50% / 2.60% (report only) | 2 | §6 test on dev data → **FAIL** (PF 1.14, MAR 0.02, 3/6 slices). No sealed look (protocol confirms passes only). | No |
| 2026-10-19 | `noise_robustness.py`, Coinbase parity diagnostics | A fixed | 2 | Diagnostics only (noise, spikes); no selection | No |
| 2026-10-19 | (protocol only, no runs) | — | — | A_CS close-based stop rule registered in §7 **before** any results | No |
| 2026-10-19 | `close_stop_test.py` | A vs A_CS (fixed) | 2 | §7 test → **KEEP A** (dev MAR 0.85 < 1.11 threshold; Coinbase PF 0.98 vs 0.59 improved but not enough) | No |
| 2026-10-21 | `carver_trend.py` (Carver EWMAC ×6, A on daily) | report-only, NOT pre-registered (logged late, 2026-10-23) | 2 | Research comparison; later found invalid (sizing bug, AUDIT_2026-10-23 W8) | No |
| 2026-10-23 | (protocol only, no runs) | — | — | A_SR spot-referenced stop rule registered in §8 **before** any code or results | No |
| 2026-10-23 | `spot_stop_test.py` | A vs A_SR (fixed); A on Coinbase spot (dev) | 2 | §8 test → **DO NOT ADOPT** (Coinbase PF 1.17 vs 0.59 passes; spot dev MAR 0.99 < 1.23 fails). Report regenerated once to fix a label; numbers identical | No |
| 2026-10-23 | (protocol only, no runs; one dev-only bootstrap for gate 3) | A on Coinbase spot dev trades | 2 | §9 registered after §8 (disclosed): A_SR to paper alongside A; real-money gate fixed before any A_SR paper data | No |
| 2026-10-23 | `engine_numbers.py` | A via the trading engine (no cap / cap / +cycle / $1k lots), 0x funding; MC on engine trades | 2 | Report only: as-live A = 28.8% CAGR, MAR 1.09 (vs harness 35.6%, 1.37); engine MC p99 39.6% / 33 = KILL_RULE unchanged. `pipeline/A_ENGINE_NUMBERS_2026-10.md` | No |
| ongoing from 2026-10-23 | `parity_ledger.py` (daily on VM) | paper trades vs harness replay on the same Coinbase data | 2 | Execution parity for §9 gate 2. Uses post-2026-06-01 live data by design; never a selection step | Live data only |
| 2026-11-09 | (protocol only, no runs) | — | — | §10 breadth rule registered **before** fetching new coin data or running anything | No |
| 2026-11-09 | `breadth_coinbase.py` | A fixed on 21 Coinbase-perp coins (Binance 4h, 0x funding); combined BTC+ETH+passers max 4 concurrent | 23 | §10 → **ADOPTED for a paper decision**: 8 pass (ADA, ENA, HBAR, LINK, NEAR, SHIB, SUI, XRP; ENA+SHIB unseen); combined MAR 1.53 vs 1.37 but max DD 53% vs 26%. Combined result is in-sample by construction | No |
| 2026-11-09 | (dev-only: breadth portfolio at 0.5% risk + MC) | §10 coins, max 4 concurrent | 10 | Sizing/kill thresholds for §11 A_BR: 0.5% risk → CAGR 46.9%, DD 31.5% (in-sample); MC p99 34.6% / 41 | No |
| — | — | — | — | *(add new rows here going forward)* | — |

## 3. The gate definition

Scripts in this repo (`validate_coins*.py`, `optimize_full.py`, `grid_per_coin.py`) use
**PF ≥ 1.15 and MAR ≥ 0.40** as the pass/fail bar for adding or keeping a coin or config.
**`STRATEGY_SPEC.md` never defined this gate** — it was an implicit convention baked into
the scripts, not a documented, deliberate threshold. Treat it as provisional until it is
written into the spec with a stated rationale.

## 4. Minimum-sample honesty

Each of the historical "validated" coins had only **~50–68 trades** in the sealed window.
Being honest about statistics: with roughly 60 trades, you cannot reliably tell a PF of 1.15
apart from a PF of 1.0 — the sampling noise is comparable to the effect size being tested.
This gets worse, not better, the more configurations you tried and picked the best of (which
is exactly what happened here — see the Looks Log above). For the correct treatment of
multiple-testing bias in performance-metric selection, see Bailey, D. H. & López de Prado, M.
(2014), "The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting, and
Non-Normality," SSRN 2460551. Any future gate should account for the number of
configurations/coins tried, not just the raw PF/MAR of the survivor.


## 5. Head-to-head protocol: A vs B (registered 2026-10-14, before any results)

Written and committed before any Phase 1/2 numbers exist. The commit date is the proof.

**Contestants (fixed configs, no tuning):**
- **A: current bot.** BTC+ETH, 4h trend-aligned breakout, ATR init 1.0 / trail 6.0, max_hold 120,
  1% risk, max 1 per symbol / 2 concurrent. Costs: 12bp round trip **plus perp funding**
  (Binance history), reported at 1× and 2× funding. Decision uses **1× funding**.
- **B: daily basket, long-only spot.** Point-in-time top 30 USDT coins by trailing 90-day dollar
  volume (stablecoins excluded, delisted coins included), long when EMA(20) > EMA(100), else flat;
  equal weight, total exposure ≤ 1× equity, rebalance every 14 days, no stops. Costs: 0.40% taker
  + 0.10% slippage per side on every rebalance trade.
  Sensitivity variant EMA(50)/EMA(200) is **reported only, never used to decide**.
- **Benchmarks (context only):** BTC buy-and-hold; equal-weight top-30 buy-and-hold, same rebalance.

**Data:** dev period 2021-01-01 → 2026-05-31 only, via `jcoin/research/splits.py`
(slices 2021, 2022, 2023, 2024, 2025, 2026H1).

**Metrics:** CAGR, max drawdown, MAR (CAGR ÷ max drawdown), Sharpe, number of trades, average R (A),
turnover (B), per slice and full period.

**Decision rule:** B replaces A **only if both** hold:
1. B's full-dev-period Sharpe after costs is higher than A's (1× funding), **and**
2. B's MAR beats A's in **at least 4 of the 6** slices.

Otherwise A stays. Ties go to A (incumbent; no switching cost to justify).

**Sealed-window confirmation (the only allowed look):** after the winner is named, run **both**
once on 2026-06-01 → present, log it in the Looks Log, and report it. It **confirms, it does not
select**: the winner is not swapped based on it. If the winner's sealed-window drawdown exceeds its
own worst dev-slice drawdown, **stop and reassess** with Joel before paper-trading it.

**Disclosure:** A's behaviour on 2026-06-01 → 2026-09-18 was already seen once (2026-09-18 audit
replay, logged above), so A's sealed look is not fully blind; B's is.

## 6. Spot long-only test: A_LO (registered 2026-10-18, before any results)

Motivation: r/algotradingcrypto (iSnake37) — "spot long-only is perfectly fine, might even be the
better option" at small size. A spot version could trade today via a US-legal spot API (Kraken),
with no futures venue, no funding, no leverage.

**Contestant A_LO:** strategy A's exact signals and config (BTC+ETH, 4h breakout, ATR init 1.0 /
trail 6.0, max_hold 120, 1% risk, max 1 per symbol / 2 concurrent), **long trades only** — when A
would short, A_LO stays flat. No funding. **Cost: 1.00% round trip** (Kraken spot taker 0.40% +
0.10% slippage, per side). Report-only cost variants: 0.50% round trip (maker-ish) and 2.60% round
trip (Coinbase Advanced lowest-tier taker 1.20% + 0.10% slippage per side). Never used to decide.

**Data:** dev period 2021-01-01 → 2026-05-31 via `splits.py`, same slices as §5. Binance perp
prices as a spot proxy (same as §5).

**Pass rule (all three, on dev data at 1.00% cost):**
1. Profit factor ≥ 1.20 over the full dev period.
2. Full-dev MAR > BTC buy-and-hold MAR over the same period (0.24 from §5), and > 0.
3. Positive return in at least 4 of the 6 slices.

**Sealed confirmation (one look, 2026-06-01 → 2026-09-30, logged):** confirms only. If A_LO's
sealed drawdown exceeds its own worst dev-slice drawdown → stop and reassess with Joel.

If A_LO passes, the next step is a Kraken spot broker adapter + paper run; A (futures) keeps
running in paper in parallel. If it fails, A stays the only candidate and the venue question
(Coinbase nano vs CME micros) remains open.

## 7. Close-based stops: A_CS (registered 2026-10-19, before any results)

Motivation: Coinbase nano futures print rare extreme spikes (>1% beyond Binance ~2×/month per coin) that hit
A's intrabar stops early (`pipeline/COINBASE_PARITY_2026-10.md`). A live resting stop would trigger on them too.

**Contestant A_CS:** strategy A unchanged except stop handling:
- The protective/trailing stop triggers only when a 4h bar **closes** beyond it; exit at that bar's **close**
  (not the stop price — realistic, usually worse).
- Trailing "best" price is tracked on **closes** (not highs/lows).
- **Disaster stop:** if a bar's high/low trades **2.0 ATR beyond** the current stop, exit at that disaster level
  intrabar (this is the order that would rest on the exchange). 2.0 is fixed, not tuned.
- Costs/funding as §5 decision row (12bp + 1× Binance funding on dev).

**Adopt A_CS for live/paper only if BOTH:**
1. Binance dev period (2021-01-01 → 2026-05-31): A_CS full-period Sharpe ≥ 0.90 × A's **and** MAR ≥ 0.90 × A's
   (i.e. not materially worse on the data A was validated on).
2. Coinbase prices, 2025-08-08 → 2026-05-31 (12bp, no funding): A_CS profit factor > A's (0.59).

Report-only: A_CS on Binance over the same 10-month window. No sealed-window look unless adopted; if adopted,
one logged confirmation look per §5 rules.

## 8. Spot-referenced stops: A_SR (registered 2026-10-23, before any code or results)

Motivation: `AUDIT_2026-10-23.md` W4. Coinbase nano stops trigger on the nano last trade only (no mark/index
trigger in the API), and rare thin-book nano spikes clip A's big winners (Coinbase PF 0.59 vs Binance 1.12,
§7 window). Coinbase **spot** (BTC-USD, ETH-USD) is a far deeper book. A live bot could watch spot and close the
nano position with a market IOC order when spot crosses the stop, keeping only a wide resting stop on nano.

**Contestant A_SR:** strategy A's exact rules and config (4h, k=2, ATR(14), init 1.0, trail 6.0, max_hold 120,
1% risk, max 1/symbol, 2 concurrent), except that the price series used for **signals, regime, ATR, trailing
"best" price and the stop trigger is Coinbase spot 4h** (intrabar highs/lows, as in A). Fills are on **nano**:
- Entry = nano close of the signal bar.
- Stop exit = spot stop level × (nano close ÷ spot close) of the exit bar, so the basis is carried over.
- Disaster stop: a resting nano stop **2.0 ATR beyond** the current stop (fixed, same as §7). If nano's
  high/low reaches it, exit there (or at the nano open if the bar gapped past it). If the disaster and the spot
  stop hit in the same bar, take the **worse** fill.
- Time exit = nano close.
- R uses the spot stop distance. Costs 12bp round trip.
- Known optimism: the backtest assumes the spot breach is caught instantly. Live needs ~1-minute polling;
  that latency is not modelled.

**Adopt A_SR for paper only if BOTH:**
1. **Coinbase window** 2025-08-08 → 2026-05-31 (12bp, no funding): A_SR profit factor ≥ **1.00** **and** A_SR
   PF > A's Coinbase PF (0.59), using the same harness for both.
2. **Spot keeps the edge on dev data** 2021-01-01 → 2026-05-31 (12bp, no funding): A run entirely on Coinbase
   spot 4h has Sharpe ≥ 0.90 × and MAR ≥ 0.90 × A on Binance (0× funding, same harness).

Report-only (never used to decide): A on Binance over the Coinbase window; a per-trade table of the trades
common to A and A_SR; how many nano disaster stops fired. ~70 trades means condition 1 is directional
evidence, not proof. No sealed-window look unless adopted; if adopted, one logged look per §5.

## 9. A_SR into PAPER alongside A (registered 2026-10-23, AFTER the §8 result — disclosed)

**Disclosure:** written after §8 returned "DO NOT ADOPT" (Coinbase PF 1.17 passed; spot-dev MAR 0.99 missed
the 1.23 bar, Sharpe 0.89 vs 0.90). This is a new decision, not an edit of §8, and it is weaker evidence for
having been made after seeing results. Joel's decision, 2026-10-23: the §8 90% bar (copied from §7) was set
too strict for a **paper-only** step that risks no money. §8's verdict stands as recorded.

**Decision:** A_SR runs in paper on the VM **alongside** A. A is unchanged and keeps its own state, its clock
and its kill rule. Neither is switched off or swapped because of early paper results.

**A_SR paper spec (fixed):** the §8 contestant, live.
- Signals, regime, ATR and the trailing stop come from Coinbase spot 4h (BTC-USD, ETH-USD). The trail updates
  at each 4h close from the bar's high/low.
- Stop trigger: the spot 1-minute high/low, processed hourly from 1-minute candles (what a 1-minute poller
  would see, without its latency).
- Fills on nano:
  - Entry = nano 4h close of the signal bar.
  - Stop exit = stop × (nano ÷ spot) close of that minute.
  - Disaster = resting nano stop 2.0 ATR beyond the stop, checked on nano 1-minute bars.
  - Same minute: take the worse fill.
  - Time exit after 120 bars = nano 4h close.
- Costs: 12bp round trip, plus Coinbase hourly funding at the current published rate.
- Sizing: whole contracts, same `RiskConfig` as A paper (1% risk, notional ≤ 1× equity, ≤ 2× target risk).
- Account: $1,000 start, separate state dir `paper_state_sr/`. No cycle filter (§8 had none).
- Hard halt at the same thresholds as `KILL_RULE.md` (39.8% DD or >33 consecutive R≤0), latched.

**Gate to REAL money for A_SR (fixed now, before any A_SR paper data). ALL required:**
1. ≥ 6 months of A_SR paper **and** ≥ 30 closed paper trades.
2. **Execution parity:** re-running the §8 harness on the same Coinbase data reproduces ≥ 90% of the paper
   trades (same entry bar and side), each within 0.25R. This proves the live code is the tested code.
3. No hard-halt trip, and paper average R ≥ **−0.69**. That is the 5th percentile of a 30-trade average R
   bootstrapped from A's 402 Coinbase-spot dev trades (seed 20261023; dev mean +0.48). Honest limit: 30 trades
   can only catch a *broken* strategy, not prove an edge.
4. A written, dated go decision by Joel. Live code reviewed. Auto-update **off**. Manual deploy.

**§9 amendment (2026-10-28, Joel's decision):** whole-contract sizing in **both** paper bots (A and A_SR) is now a
**hard cap**: a trade may never risk more than the target (`max_risk_mult` 2.0 → 1.0). If rounding to the nearest
contract would overshoot, size rounds **down**; if even 1 contract exceeds the target, the signal is skipped. At ~$1k
equity this skips most BTC signals (1 BTC nano contract risks ~$12–24 vs a ~$9 target); ETH (0.1 ETH contracts)
is mostly unaffected. Reason: real risk had been 0.8–2.5% per trade instead of 1%. The paper clocks keep running.
Trades from 2026-10-28 on are sized under the new rule, so analyses should split at that date. The real-money gate
is otherwise unchanged.

## 10. Breadth: A on every other Coinbase US perp coin (registered 2026-11-09, before any new data or runs)

Goal (Joel): make money trading crypto. A's edge rests on ~10 big trades across 2 correlated coins; more
instruments would mean more trades, faster evidence and less dependence on BTC/ETH trending.

**Universe (fixed):** every coin with a Coinbase US perp-style nano contract on 2026-11-09, minus BTC and ETH
(already traded) and PAXG (gold-backed): ADA, AAVE, AVAX, BCH, BNB, DOGE, ENA, HBAR, HYPE, LTC, LINK, NEAR,
ONDO, PEPE, DOT, SHIB, SOL, SUI, XLM, XRP, ZEC (21).

**Disclosure — mostly NOT blind:** 15 of the 21 were already evaluated with this same config on full-range
data (June `breadth_study.py` and the `validate_coins*` gate): ADA, AAVE, AVAX, BCH, BNB, DOGE, HBAR, LTC,
LINK, NEAR, DOT, SOL, SUI, XLM, XRP. Only ADA and NEAR passed the June bar. Only **ENA, HYPE, ONDO, PEPE,
SHIB, ZEC** are unseen. The list is also survivorship-biased (coins that are listed today).

**Test (fixed, no tuning):** strategy A's exact config (4h, k=2, ATR(14), init 1.0, trail 6.0, max_hold 120),
research harness (`portfolio_backtest.build_trades`, intrabar stops), Binance USD-M 4h prices
(1000PEPE / 1000SHIB contracts for PEPE / SHIB), dev window 2021-01-01 → 2026-05-31 only. Cost 12bp round
trip, funding 0× for every coin (no per-coin funding history; disclosed). A coin needs ≥ 1.5 years of dev data
after a 60-day warm-up, or it is reported as "insufficient data" and cannot pass.

**Per-coin pass (all four, solo portfolio at 1% risk):** ≥ 30 trades; profit factor ≥ 1.20; average R > 0;
positive total R in at least half of the calendar slices in which it had ≥ 5 trades.

**Breadth ADOPTED (for a paper decision, nothing else) only if BOTH:**
1. At least **3** coins pass.
2. The combined portfolio BTC+ETH+passers (1% risk, max 1 per symbol, **max 4 concurrent**, fixed here) has
   Sharpe ≥ and MAR ≥ BTC+ETH alone (same harness, max 2 concurrent), on the dev window.

Expect about 1–2 false passes from 21 tries by luck alone. If adopted, how to paper it (e.g. more coins in A_SR)
is a separate dated decision. Report-only: per-coin table and the combined-portfolio slices.

## 11. Third paper bot A_BR: breadth (registered 2026-11-09, after the §10 result — disclosed)

**Disclosure:** written after §10 returned "ADOPTED for a paper decision". The coin list and the 0.5% risk were both
chosen after seeing §10's numbers: 1% risk gave a 53% dev drawdown; 0.5% gives 31.5%. This is weaker evidence for
that reason. Joel's decision, 2026-11-09: add a third paper bot. A and A_SR are unchanged.

**A_BR paper spec (fixed):**
- Universe: BTC, ETH + the 8 §10 passers: ADA, ENA, HBAR, LINK, NEAR, SHIB, SUI, XRP.
- Mechanics: A_SR's (§9). Signals and stops come from Coinbase spot 4h and 1-minute bars; fills are on Coinbase
  nano (entry = nano 4h close, stop exit = stop × nano/spot basis, resting nano disaster stop 2 ATR out).
- Risk: **0.5%** per trade, max 1 per symbol, **max 4 concurrent**. Whole contracts with the hard cap (never more
  than the target risk). Notional ≤ 1× equity per position. Cost 12bp plus hourly funding.
- Account: **$5,000** start (simulated), state in `paper_state_br/`. No cycle filter.
- **Kill rule (A_BR only, fixed now):** hard halt at **34.6%** drawdown or **> 41** consecutive R≤0 trades. These are
  the 99th percentiles of 10,000 one-year paths (264 trades/yr, 0.5% risk) bootstrapped from the 1,429 dev
  trades of this portfolio (Binance, seed 20261014). Caveat: the historical in-sample DD (31.5%) is close to the
  threshold, and i.i.d. resampling understates clustering, so a false trip is possible.

**Real-money gate for A_BR (fixed now, before any paper data). ALL required:**
1. ≥ 6 months of paper and ≥ 60 closed trades.
2. Execution parity: the parity ledger reproduces ≥ 90% of paper trades within 0.25R.
3. No hard-halt trip, and paper average R ≥ the 5th percentile of a 60-trade average R bootstrapped from the
   §10 dev trades. To be computed and appended here before the first A_BR paper trade closes.
4. Joel's written, dated go decision, with a capital decision. At ~$1k most of these contracts cannot be traded
   at 0.5% risk.

**§11 gate 3 value (computed 2026-11-09, before any A_BR paper trade):** paper average R must be ≥ **−0.41**.
That is the 5th percentile of a 60-trade average R bootstrapped (100,000 draws, seed 20261109) from the 1,429 dev
trades of the §10 portfolio at 0.5% risk, max 4 concurrent (dev mean +0.38).

**§11 amendment (2026-12-10): SHIB removed from A_BR entries.** The parity ledger flagged A_BR's first two SHIB
trades (2026-11-12 12:00 and 11-13 00:00 shorts): on today's Coinbase data both signals sit in a "range" regime, so
the tested logic would not have taken them. Cause: Coinbase quotes SHIB-USD at ~$0.0000044 with a $0.00000001 tick
(≈0.2% per tick), so 4h highs and lows tie constantly and the swing/regime classification flips on one-tick data
differences. §10 passed SHIB on Binance's 1000SHIB contract, whose prices are ~10× finer, so live SHIB is not what
was tested. A_BR keeps 9 coins. The two trades stay in its record (they were really taken) and are marked reviewed in
`pipeline/parity_ack.json`. The kill thresholds and gate are unchanged; from here gate 1 counts trades in the other 9
coins plus any SHIB trades already closed.

**§9 / A sizing amendment (2026-12-10, Joel's decision):** the 2026-10-28 hard cap is reversed for **A and A_SR**
(A_BR keeps its hard cap). Whole-contract trades may again risk up to **2×** the 1% target, and both paper accounts
restart at **$2,000** (A was $883.48, A_SR $956.38; both had no open positions). Reason: at ~$900 under the hard
cap, one 0.01-BTC contract (~$10–15 at risk vs an $8.83 cap) never fit, so both bots had been ETH-only since 10-28
and missed BTC entirely (replay: the 2026-11-14 BTC short, about +3.5R). Closed-trade history and parity records are
kept. The kill-rule clocks (drawdown peak, losing streak) restart from the reset, per `KILL_RULE.md`. Thresholds and
the §9 gate are otherwise unchanged; analyses should split at 2026-10-28 and at 2026-12-10.
**Follow-up (2026-12-10, Joel):** A and A_SR raised again, from $2,000 to **$5,000** (reset 17:58 UTC, no open positions,
no trades in between), matching A_BR. All three paper bots now run on $5,000 simulated accounts.

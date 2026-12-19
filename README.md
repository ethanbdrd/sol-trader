<div align="center">

  <h1>SOL Trader</h1>

  <p><strong>SOL/USDT perpetual-futures signal analyzer: 20 automated market checks, Telegram alerts, and a pre-registered paper-trading experiment, running entirely on GitHub Actions.</strong></p>

  <p>
    <a href="https://github.com/ethanbdrd/sol-trader/actions/workflows/tests.yml"><img alt="Tests workflow status" src="https://img.shields.io/github/actions/workflow/status/ethanbdrd/sol-trader/tests.yml?branch=main&style=flat-square&label=tests&labelColor=30363D&logo=pytest&logoColor=white"></a>
    <img alt="Python 3.11" src="https://img.shields.io/badge/Python_3.11-30363D?style=flat-square&logo=python&logoColor=white">
    <a href="https://github.com/ethanbdrd/sol-trader/actions/workflows/sol_signal.yml"><img alt="Runs on GitHub Actions" src="https://img.shields.io/badge/Runs_on_GitHub_Actions-30363D?style=flat-square&logo=githubactions&logoColor=white"></a>
    <a href="https://ethanbdrd.github.io/sol-trader/"><img alt="Live dashboard" src="https://img.shields.io/badge/Live_dashboard-30363D?style=flat-square&logo=githubpages&logoColor=white"></a>
    <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/License_MIT-30363D?style=flat-square&logo=opensourceinitiative&logoColor=white"></a>
  </p>

</div>

> [!IMPORTANT]
> **This tool never places an order.** It is a filter for discretionary trades that I size and execute by hand. The only positions it opens are simulated.

<!-- ============================================================
     CAPTURES TELEGRAM : une fois les trois fichiers déposés dans
     .github/assets/, supprimer ces commentaires autour du bloc <p>.

<p align="center">
  <img width="270" alt="Telegram alert for a go verdict: direction, price, score and the signals behind it" src=".github/assets/telegram-go.png">
  <img width="270" alt="Telegram alert for a blocked verdict, listing the reasons not to trade" src=".github/assets/telegram-blocked.png">
  <img width="270" alt="Telegram alert for a possible verdict: a direction without enough consensus for a go" src=".github/assets/telegram-possible.png">
</p>

     Exemple réel, reconstruit avec build_telegram_message() depuis
     signal_log.jsonl (analyse du 2026-12-08 07:05 UTC) :

[SIGNAL] ▼ SHORT -- SOL/USDT x10

Date  : 2026-12-08 07:05 UTC
Prix  : 59.8200 USDT
Score : LONG 1 pts / SHORT 6 pts

== SIGNAUX ==
  - S2_ma200 [x2]
  - S3_4h_structure
  + S5_ma_alignment
  - M3_btc_bias
  - F3_ls_ratio
  - E1_fvg_ob

== VERIFICATION MANUELLE ==
  Heatmap : coinank.com/chart/derivatives/liq-heat-map/solusdt/1w
  Macro   : fr.investing.com/economic-calendar
  CVD     : velo.xyz/futures/SOL
============================================================ -->

<p align="center">
  <img width="820" alt="Line chart of the SOL/USDT price from 10 November to 19 December 2026, with the 81 verdicts issued by the bot below it: 3 go, 3 possible, 5 mixed, 26 directional_blocked, 44 blocked" src=".github/assets/verdict-history.png">
</p>

<p align="center"><sub>What the bot said, not how it performed. Most of the time, the answer is "don't trade". Newer verdicts are on the <a href="https://ethanbdrd.github.io/sol-trader/">live dashboard</a>.</sub></p>

<details>
<summary>Console output of a real run (excerpt)</summary>

<br>

The interface, alerts and dashboard are in French.

```text
┌────────────────────────────────────────────────────────────┐
│  SOL/USDT × 10  —  2026-12-19 18:33 UTC                    │
└────────────────────────────────────────────────────────────┘

  ── 01 · STRUCTURE DE MARCHÉ  [Gate.io OHLCV] ───────────
  [S2] MA200 Daily              EN-DESSOUS (85.25) ▼ SHORT   distance: -30.12%
  [S3] Structure 4H             RANGING
  [S4] BOS / CHoCH 4H           BOS HAUSSIER — cassure de 58.63 ▲ LONG

  ── ── VERDICT ── ───────────────────────────────────────

  Points LONG      1 pts
  Points SHORT     5 pts
  Données  20/20 items auto (100%)  |  Directionnels  5  |  Manuel  7 items restants

   BLOQUEUR SHORT   recent_liquidation: Longs viennent d'etre liquides (2872 contracts) — ne pas shorter un potentiel bottom

  ========================================================
              ⚠  SHORT BLOQUÉ — LONG ENVISAGEABLE
  ========================================================
```

</details>

---

## How it works

```mermaid
flowchart TD
    gate["Gate.io futures API"] --> market["market.py<br>closed periods only"]
    ff["Forex Factory calendar"] --> market
    market --> engine["engine.evaluate()<br>pure, no I/O"]
    engine --> board["SignalBoard<br>score, blockers, status"]
    board --> telegram["Telegram alert"]
    board --> paper["Paper trading"]
    board --> log["signal_log.jsonl"]
    paper --> dash["Dashboard<br>GitHub Pages"]
    log --> dash
    gate --> archive["archive.py<br>data/*.csv"]
    archive --> backtest["backtest.py<br>hour-by-hour replay"]
    backtest --> engine
```

**One engine, three uses.** `engine.evaluate(MarketData)` takes a market snapshot and returns a verdict, with no network or file access. Live analysis, backtest and paper trading all call that same function, so the rules being measured are the rules being run.

**Closed periods only.** Gate.io returns the period still in progress as the last row. Every series goes through `closed_only` first, so a half-formed candle never counts as a signal.

**No server.** A GitHub Actions workflow runs the analysis, updates the paper trades, extends the market-data archive, rebuilds the dashboard and commits the result. It is scheduled twice an hour from 07:00 to 21:59 UTC, and the second run is skipped if an analysis is less than 40 minutes old. GitHub drops many scheduled runs, so expect a few analyses a day rather than one every hour.

## The checklist

The full checklist has 27 items. The engine automates 20; the other 7 need a human, such as reading the liquidation heatmap or sizing the position.

| Family | Checks | What they look at |
|---|---|---|
| **S** Structure | S1–S5 | Daily structure, daily MA200, 4H structure, 4H break of structure / change of character, 15m moving-average alignment |
| **M** Macro & BTC | M1–M3 | High-impact economic events within 4 hours, whether BTC is trending, BTC bias |
| **F** Derivatives | F1–F4 | Funding rate, open interest (14-day percentile), long/short account ratio (contrarian), liquidations over 8 hours |
| **C** Order flow | C1–C3 | Taker flow (CVD) over 6 hours and 40 hours, 15m absorption |
| **E** Entry | E1–E4 | Nearest fair value gap, trading session, 15m confirmation candle, volume-profile point of control |
| **R** Risk | R1 | Suggested stop at the nearest 4H pivot |

S1 and S2 weigh 2 points, every other check 1. Only checks that point long or short add points. The direction is long when at least 65% of the points are long, and short when at most 35% are.

Some checks also raise a **blocker**, either for both directions (Asian session, imminent macro event, extreme funding) or for one (recent liquidations, a stop closer than 1%).

| Status | Meaning |
|---|---|
| `go` | Clear consensus, all conditions below met |
| `possible` | A direction with at least 3 points, but short of a `go` |
| `mixed` | No usable direction |
| `incomplete` | Less than 60% of the automated checks have data |
| `blocked` | A blocker applies to both directions |
| `directional_blocked` | A blocker targets the proposed direction |

A **`go`** needs all of these, and no blocker against it:

- at least 80% of the automated checks have data;
- at least 6 points in its direction;
- at most 1 point in the opposite direction;
- at least 2 points from outside the slow trend checks (S1, S2, M3).

## Research approach

A checklist that looks sensible is not evidence that it works. This project treats the question as an experiment, with the rules written down before the results.

**Hypothesis (H1).** `go` verdicts, executed mechanically, have a positive average net result per trade after fees, slippage and funding.

**Frozen rules.** Signal thresholds, execution rules and decision criteria are fixed in [`research/preregistration.md`](research/preregistration.md) (in French). Changing any of them requires a new version of that document and resets the paper-trading counter to zero.

**Simulated execution.** Taker entry, stop 0.3% beyond the nearest 4H pivot, target at 2R, forced exit after 72 hours. Trades with a stop closer than 1% or further than 6% are refused. Costs are 0.075% fees and 0.02% slippage per side, plus the funding actually paid. If a candle touches both stop and target, the stop counts.

### What the backtest showed

The `go` signals lost money. Corrected v2.1 rules, 2026-07-29 to 2026-11-09, 2,471 hourly verdicts:

| Verdict traded | Trades | Win rate | Average net result | Profit factor |
|---|---|---|---|---|
| `go` (tests H1) | 15 | 20% | −0.49 R | 0.36 |
| `possible` (exploratory) | 39 | 46% | +0.06 R | 1.11 |

*1 R is the amount risked between entry and stop.*

This backtest is exploratory. The `go` rule was shaped by experience from the same period, the macro calendar cannot be replayed, and 15 trades are too few to conclude. It gives no sign of an edge, which is why the decision rests on a forward test.

Two things are kept on record. The stop rule was amended to v2.1 after the first backtest had been seen, and adopted whatever its result. A data bug (1,703 duplicated hours) then invalidated the first runs; they remain in [`research/`](research/) next to the corrected ones.

### What decides

Paper trading on data the rules have never seen, judged once 30 `go` trades have closed:

| Result after 30 trades | Decision |
|---|---|
| Average ≥ +0.15 R **and** profit factor ≥ 1.2 | Follow `go` signals with real money, risking 0.5% of capital per trade |
| Average ≤ 0 R | H1 rejected |
| In between | Continue to 60 trades, then apply the same thresholds |

Current progress is on the [live dashboard](https://ethanbdrd.github.io/sol-trader/), below the signal history.

## Quickstart

Requires Python 3.11. No API key needed.

```bash
git clone https://github.com/ethanbdrd/sol-trader.git
cd sol-trader
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt

python -m pytest -q               # run the tests
python sol_analyzer.py --no-log   # analyze the market now, console only
python backtest.py                # replay the archive in data/
```

The archive keeps growing, so `backtest.py` will not reproduce the table above exactly. The published results are in `research/`.

> [!WARNING]
> Do not use `--paper` locally. It writes to the same state files as the running experiment.

## Deploy your own

1. **Fork** the repository, then enable workflows in the **Actions** tab. GitHub disables them on forks.
2. **Create a Telegram bot** with [@BotFather](https://t.me/BotFather) and copy its token. Send your bot any message, open `https://api.telegram.org/bot<TOKEN>/getUpdates` and note `message.chat.id`.
3. **Add two repository secrets** in *Settings → Secrets and variables → Actions*: `TELEGRAM_TOKEN` and `TELEGRAM_CHAT_ID`.
4. **Allow the workflow to commit**: *Settings → Actions → General → Workflow permissions → Read and write permissions*.
5. **Publish the dashboard**: *Settings → Pages → Deploy from a branch*, branch `main`, folder `/docs`.
6. **Start from a clean experiment**: delete `signal_log.jsonl`, `paper_trades.jsonl`, `.paper_state.json` and `.sol_signal_state.json`, which hold my history.
7. **Run it once**: *Actions → SOL Signal Analyzer → Run workflow*, with `force` ticked to send an alert whatever the verdict.

**Why Gate.io?** Its futures API is public and reachable from GitHub-hosted runners. Binance and Bybit block those IP addresses.

## CLI reference

**`python sol_analyzer.py`**

| Option | Default | Effect |
|---|---|---|
| `--symbol` | `SOLUSDT` | Futures symbol |
| `--notify` | off | Send a Telegram alert if the status is actionable and has changed |
| `--force` | off | With `--notify`, send the alert even if nothing changed |
| `--paper` | off | Update paper trading (production only) |
| `--no-log` | off | Do not append the analysis to `signal_log.jsonl` |
| `--min-interval N` | `0` | Skip the run if the last logged analysis is less than N minutes old |
| `--watch N` | `0` | Refresh every N seconds, without alerts or logging |
| `--verbose` | off | Accepted, but currently has no effect |

**`python backtest.py`**

| Option | Default | Effect |
|---|---|---|
| `--days N` | `0` | Replay the last N days (0 = whole archive) |
| `--step N` | `1` | Hours between two verdicts |
| `--refresh` | off | Update the archive first |
| `--out FILE` | none | Write detailed results as JSON |

## Project structure

```text
sol_analyzer.py        live entry point
backtest.py            archive replay
soltrader/
├── api.py             Gate.io and Forex Factory calls
├── market.py          builds the live MarketData snapshot
├── engine.py          the single evaluation engine
├── signals.py         signal calculations
├── scoring.py         SignalBoard: points, blockers, status
├── execution.py       simulated trade execution and costs
├── paper.py           paper-trading books
├── archive.py         market-data archive
├── notify.py          Telegram alerts
└── dashboard.py       static dashboard generator
research/              pre-registration and backtest results
tests/                 pytest suite
data/                  archived candles and contract stats (bot-updated)
docs/                  generated dashboard (bot-updated)
```

## Testing

127 tests cover the signals, scoring, engine, execution simulator, backtest, paper trading, archive, alerts, dashboard and CLI. They use synthetic market data and run on every human push to `main`; the bot's own commits skip CI.

## Tech stack

Python 3.11, pandas, NumPy, Requests, Colorama and pytest. GitHub Actions for scheduling and CI, GitHub Pages for the dashboard, the Telegram Bot API for alerts. Storage is CSV and JSON files in the repository.

## Disclaimer

For education and research only. Nothing here is financial advice, and no result shown here suggests the signals are profitable. The analysis assumes 10x leverage, where a move of roughly 9.5% against a position is enough to liquidate it. You are responsible for your own trades.

Released under the [MIT license](LICENSE).

<details>
<summary>🇫🇷 En français</summary>

<br>

SOL Trader analyse le marché des futures perpétuels SOL/USDT : 20 contrôles automatiques, un verdict, une alerte Telegram. **Il ne passe aucun ordre** : il sert de filtre à des trades que je décide et exécute à la main.

Le même moteur sert à l'analyse en direct, au backtest et au paper trading, et tout tourne sur GitHub Actions, sans serveur.

Les règles et le critère de décision ont été figés dans un pré-enregistrement avant le test en avant. Le backtest exploratoire des signaux `go` est perdant : c'est le paper trading, évalué à 30 trades clôturés, qui tranchera.

</details>

# stock-helper

**A paper-trading simulator for NSE stocks that keeps score of its own predictions — against two
naive baselines and the index.** Signals are mechanical SMA/RSI output, nothing places a real
order, and none of it is financial advice.

**[Live dashboard](https://tarakesh17.github.io/stock-helper/)** — Overview, Holdings, Agents,
Model, Big deals, Alerts, Watchlist. The page reads a single `data.json` rebuilt by the 6 PM IST
run; editing the watchlist or price levels on the site commits back to the repo and the next
Action picks it up.

## Results — as of 2026-12-11

The scoreboard is the point. A day-ahead up/down call on large caps is close to a coin flip, so the
model is shown next to `always up`, `always down` and `same as today`, and the agents next to
NIFTY 50. What the numbers say, including where they say "this does not work":

**Model — next-day direction**

| Window | Calls | Model | Always up | Always down | Same as today |
|---|---|---|---|---|---|
| Replay 2025-05-23 → 2026-12-09 | 1,152 | **52.4 %** | 46.0 % | 54.0 % | 50.3 % |
| Live since 2026-10-15 | 93 | **46.2 %** | 53.8 % | 46.2 % | — |

Over the replay the model beats "always up" by 6 points — but loses to "always down" (54.0 %),
which is what a sliding window looks like. Live, it is *behind* "always up" by 7.6 points on 93
calls. Two honest readings: the edge in the replay is small and window-dependent, and the live
sample is too short to settle it either way.

**Agents — Rs 1,00,000 virtual cash each, 0.2 % cost per fill**

| Period | Rules agent | Model agent | NIFTY 50 |
|---|---|---|---|
| Live 2026-10-15 → 2026-12-11 | +3.49 % (max DD −4.7 %) | +1.68 % (−3.4 %) | **+12.72 %** |
| Backtest 2025-12-05 → 2026-12-11 | −9.41 % (−17.4 %) | −7.59 % (−12.7 %) | −1.01 % |

Both agents trail the index in both windows. They buy the next day's open, not the close they
decided on, and every fill pays 0.2 %, so the result is not an artefact of frictionless trading.

**Data** — 25 symbols max (`RELIANCE`, `INFY`, `TCS` at the time of writing), ~1 year of NSE bulk
and block deals (144 deals on 2026-12-11), stored one CSV per month in `state/deals/`.

## Quickstart

```bash
git clone https://github.com/Tarakesh17/stock-helper.git
cd stock-helper
pip install -r requirements.txt        # one dependency: curl_cffi

python watch.py                        # print SMA-20/50 + RSI-14 signals, writes nothing
python run.py --no-telegram            # full daily pipeline, no Telegram
```

Telegram is optional — `.env` for local runs, two repository secrets on GitHub
(`TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`), see `bot_send.py` for the three-step setup.

Two Actions: `signals.yml` at 18:00 IST on weekdays runs the pipeline, commits `state/` back and
publishes the site; `live.yml` every 15 minutes in market hours sends alerts and refreshes the
live page. Neither needs a secret to run the simulation.

## How it works

```
Yahoo daily candles ─► watch.py ──► SMA-20 / SMA-50 / RSI-14 ──► BUY / SELL / HOLD
                                    │
                                    ├─► model.py   checks yesterday's calls, retrains from
                                    │              scratch walk-forward, predicts p(up)
                                    ├─► agents.py  rules + model, Rs 1,00,000 paper money,
                                    │              next-open fills, 0.2 % cost per fill
                                    ├─► deals.py   NSE bulk/block deals, stored as monthly CSV
                                    └─► docs/data.json ─► the website ─► Telegram summary
```

- **No future data.** The model retrains from scratch on every run and replays walk-forward one
  day at a time, so a weight never sees a price it could not have seen.
- **Pure Python, no numpy** in `model.py` — logistic regression and the feature scaling are written
  out, which keeps the file readable and the dependency list at one.
- **State is the memory.** `state/` is committed by the workflow; delete it and the next run starts
  the live scoreboard again from zero.

## Known limitations

- The big-deal feature is collected and stored, but its learned weight is currently **0.0** — the
  deals page is context, not a model input yet.
- `always down` beats the model over the replay window; the replay's hit rate is not a claim about
  the future.
- Yahoo prices can be delayed or wrong, and NSE publishes deals only after the close.
- One watchlist, one currency, long-only. No shorting, no leverage, no intraday.

## Repo map

```
run.py        daily pipeline: prices → signals → model → agents → deals → data.json
watch.py      signal engine (SMA/RSI) + quick report
model.py      next-day direction model, walk-forward, pure Python
agents.py     rules agent + model agent, paper money, costs, fills
deals.py      NSE bulk/block deals scraper + monthly CSV store
bot_send.py   the daily Telegram message
live.py       in-market alerts every 15 minutes + live.json for the site
docs/         the published site (index.html, js/, style.css, symbols.json)
state/        committed memory: history, agent books, deals CSVs
```

## Licence

MIT — see [LICENSE](LICENSE). Prices from Yahoo Finance, deals from NSE; neither is affiliated with
this project. Simulation and learning tool, not financial advice.

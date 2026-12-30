# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-30T17:57:56+00:00 · 186 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 11 | 30 | +0.98% | 50% | 0 | – | – |
| cn | 蓝筹收益质量 | 11 | 30 | +2.13% | 80% | 0 | – | – |
| cn | 资金热度 | 11 | 30 | -3.40% | 33% | 0 | – | – |
| cn | 双低选股 | 11 | 30 | +1.98% | 70% | 0 | – | – |
| cn | 低波质量 | 11 | 30 | +1.50% | 67% | 0 | – | – |
| cn | 趋势质量 | 11 | 30 | -0.50% | 30% | 0 | – | – |
| cn | 超跌反转 | 11 | 30 | -0.21% | 47% | 0 | – | – |
| cn | 稳健价值 | 11 | 30 | +2.94% | 67% | 0 | – | – |
| cn | 缩量回踩 | 11 | 30 | +0.52% | 50% | 0 | – | – |
| cn | 放量突破 | 11 | 25 | +2.81% | 56% | 0 | – | – |
| hk | 全球低估值 | 11 | 25 | +2.03% | 80% | 0 | – | – |
| in | 全球低估值 | 11 | 30 | +0.60% | 57% | 0 | – | – |
| jp | 全球低估值 | 12 | 30 | +2.80% | 80% | 0 | – | – |
| kr | 全球低估值 | 11 | 25 | +2.96% | 68% | 0 | – | – |
| tw | 全球低估值 | 11 | 25 | +2.93% | 84% | 0 | – | – |
| us | 全球低估值 | 10 | 20 | +1.07% | 70% | 0 | – | – |
| us | US Momentum Quality | 10 | 20 | +0.68% | 55% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-30T17:56:51+00:00: 15/15 strategies ok
- **us** finished 2026-12-30T02:51:13+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)

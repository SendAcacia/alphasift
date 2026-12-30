# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-30T02:51:18+00:00 · 171 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 10 | 25 | -0.26% | 44% | 0 | – | – |
| cn | 蓝筹收益质量 | 10 | 25 | +2.16% | 80% | 0 | – | – |
| cn | 资金热度 | 10 | 25 | -3.22% | 36% | 0 | – | – |
| cn | 双低选股 | 10 | 25 | +2.08% | 68% | 0 | – | – |
| cn | 低波质量 | 10 | 25 | +1.43% | 68% | 0 | – | – |
| cn | 趋势质量 | 10 | 25 | -1.31% | 28% | 0 | – | – |
| cn | 超跌反转 | 10 | 25 | -0.12% | 48% | 0 | – | – |
| cn | 稳健价值 | 10 | 25 | +3.50% | 68% | 0 | – | – |
| cn | 缩量回踩 | 10 | 25 | +0.40% | 56% | 0 | – | – |
| cn | 放量突破 | 10 | 22 | +2.27% | 55% | 0 | – | – |
| hk | 全球低估值 | 10 | 15 | +1.75% | 73% | 0 | – | – |
| in | 全球低估值 | 10 | 15 | +0.08% | 53% | 0 | – | – |
| jp | 全球低估值 | 11 | 20 | +2.37% | 70% | 0 | – | – |
| kr | 全球低估值 | 10 | 15 | +1.47% | 47% | 0 | – | – |
| tw | 全球低估值 | 10 | 15 | +1.94% | 80% | 0 | – | – |
| us | 全球低估值 | 10 | 20 | +1.07% | 70% | 0 | – | – |
| us | US Momentum Quality | 10 | 20 | +0.68% | 55% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-29T18:17:02+00:00: 15/15 strategies ok
- **us** finished 2026-12-30T02:51:13+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)

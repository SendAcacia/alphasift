# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-26T02:28:33+00:00 · 137 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 8 | 15 | -0.96% | 47% | 0 | – | – |
| cn | 蓝筹收益质量 | 8 | 15 | +1.71% | 73% | 0 | – | – |
| cn | 资金热度 | 8 | 15 | -3.08% | 40% | 0 | – | – |
| cn | 双低选股 | 8 | 15 | +1.95% | 67% | 0 | – | – |
| cn | 低波质量 | 8 | 15 | +0.97% | 67% | 0 | – | – |
| cn | 趋势质量 | 8 | 15 | -0.87% | 27% | 0 | – | – |
| cn | 超跌反转 | 8 | 15 | -0.09% | 47% | 0 | – | – |
| cn | 稳健价值 | 8 | 15 | +3.95% | 67% | 0 | – | – |
| cn | 缩量回踩 | 8 | 15 | +0.59% | 60% | 0 | – | – |
| cn | 放量突破 | 8 | 12 | +3.95% | 58% | 0 | – | – |
| hk | 全球低估值 | 8 | 15 | +1.75% | 73% | 0 | – | – |
| in | 全球低估值 | 8 | 15 | +0.08% | 53% | 0 | – | – |
| jp | 全球低估值 | 9 | 15 | +1.16% | 60% | 0 | – | – |
| kr | 全球低估值 | 8 | 15 | +1.47% | 47% | 0 | – | – |
| tw | 全球低估值 | 8 | 15 | +1.94% | 80% | 0 | – | – |
| us | 全球低估值 | 8 | 15 | +1.18% | 73% | 0 | – | – |
| us | US Momentum Quality | 8 | 15 | +0.86% | 47% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-25T17:22:13+00:00: 11/11 strategies ok (4 skipped)
- **us** finished 2026-12-26T02:28:20+00:00: 0/0 strategies ok (2 skipped)

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)

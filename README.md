# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2027-01-02T02:47:17+00:00 · 204 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 12 | 35 | +0.44% | 43% | 0 | – | – |
| cn | 蓝筹收益质量 | 12 | 35 | +1.83% | 74% | 0 | – | – |
| cn | 资金热度 | 12 | 35 | -3.43% | 29% | 0 | – | – |
| cn | 双低选股 | 12 | 35 | +1.85% | 69% | 0 | – | – |
| cn | 低波质量 | 12 | 35 | +1.10% | 60% | 0 | – | – |
| cn | 趋势质量 | 12 | 35 | -0.55% | 31% | 0 | – | – |
| cn | 超跌反转 | 12 | 35 | -1.08% | 46% | 0 | – | – |
| cn | 稳健价值 | 12 | 35 | +2.54% | 63% | 0 | – | – |
| cn | 缩量回踩 | 12 | 35 | +0.48% | 51% | 0 | – | – |
| cn | 放量突破 | 12 | 30 | +1.83% | 53% | 0 | – | – |
| hk | 全球低估值 | 12 | 35 | +2.24% | 83% | 0 | – | – |
| in | 全球低估值 | 13 | 40 | +0.53% | 57% | 0 | – | – |
| jp | 全球低估值 | 12 | 35 | +2.52% | 77% | 0 | – | – |
| kr | 全球低估值 | 11 | 30 | +2.83% | 70% | 0 | – | – |
| tw | 全球低估值 | 12 | 35 | +2.55% | 83% | 0 | – | – |
| us | 全球低估值 | 12 | 35 | +0.58% | 57% | 0 | – | – |
| us | US Momentum Quality | 12 | 35 | +0.06% | 49% | 0 | – | – |

## Latest session

- **asia** finished 2027-01-01T18:29:09+00:00: 1/1 strategies ok (14 skipped)
- **us** finished 2027-01-02T02:47:13+00:00: 0/0 strategies ok (2 skipped)

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)

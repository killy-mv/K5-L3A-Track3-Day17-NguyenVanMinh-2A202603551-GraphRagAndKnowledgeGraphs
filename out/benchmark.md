# Benchmark results

25 questions · generator = MODEL_STRONG (gemini-3.5-flash-lite) · judge = same model, judge cost excluded

Completed 150/150 system-question pairs.

prices (USD per 1M tokens in / out, as recorded per row): strong 0.1 / 0.5 · fast 0.1 / 0.5

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 30% | 0% | 21.07 | 1.0 | 41 / 70 | 0.0000 | 0 |
| flat | 94% | 93% | 19.61 | 1.0 | 1051 / 64 | 0.0001 | 0 |
| agentic | 98% | 92% | 45.36 | 2.2 | 1931 / 90 | 0.0002 | 0 |
| wiki | 70% | 87% | 20.43 | 1.0 | 2214 / 50 | 0.0002 | 0 |
| graph | 70% | 82% | 21.15 | 1.0 | 2470 / 41 | 0.0003 | 0 |
| hybrid | 80% | 94% | 21.22 | 1.0 | 2600 / 51 | 0.0003 | 0 |

## Accuracy by question type

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (n=2) | 0% | 50% | 100% | 0% | 50% | 50% |
| conflict (n=1) | 0% | 50% | 50% | 100% | 100% | 50% |
| cross_component (n=3) | 50% | 100% | 100% | 50% | 67% | 100% |
| multi_hop (n=4) | 50% | 100% | 100% | 88% | 50% | 75% |
| single_hop (n=13) | 23% | 100% | 100% | 73% | 73% | 81% |
| unanswerable (n=2) | 50% | 100% | 100% | 100% | 100% | 100% |

## One-off indexing cost

| index | LLM calls | tokens in / out | LLM time (s) | cost (USD) |
|---|---|---|---|---|
| wiki | 133 | 190697 / 43499 | 1496.2 | 0.3662 |
| graph | 110 | 146334 / 27512 | 2288.4 | 0.5678 |

## Per-question scores

| id | type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|---|
| q01 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q02 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q03 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 0.0 | 0.0 |
| q04 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q05 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q06 | multi_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q07 | aggregation | 0.0 | 0.0 | 1.0 | 0.0 | 0.0 | 0.0 |
| q08 | single_hop | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q09 | cross_component | 0.5 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q10 | cross_component | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q11 | conflict | 0.0 | 0.5 | 0.5 | 1.0 | 1.0 | 0.5 |
| q12 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 0.0 | 0.0 |
| q13 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q14 | cross_component | 0.0 | 1.0 | 1.0 | 0.5 | 0.0 | 1.0 |
| q15 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q16 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q17 | multi_hop | 0.5 | 1.0 | 1.0 | 1.0 | 0.0 | 0.0 |
| q18 | multi_hop | 1.0 | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 |
| q19 | single_hop | 0.5 | 1.0 | 1.0 | 0.0 | 0.5 | 0.5 |
| q20 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 |
| q21 | aggregation | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q22 | single_hop | 0.5 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q23 | multi_hop | 0.5 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q24 | unanswerable | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q25 | unanswerable | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |

## Paired bootstrap: accuracy difference vs flat (95% CI, 1000 resamples)

| system | n | difference (pp) | 95% CI (pp) |
|---|---:|---:|---|
| closed_book | 25 | -64.0 | [-78.0, -48.0] |
| agentic | 25 | +4.0 | [+0.0, +12.0] |
| wiki | 25 | -24.0 | [-42.0, -8.0] |
| graph | 25 | -24.0 | [-42.0, -8.0] |
| hybrid | 25 | -14.0 | [-28.0, -2.0] |

Prices come from PRICE_* in .env at run time (placeholders unless you set them); indexing cost is priced when the index is built. Latency = max(wall time, recorded LLM time): cache hits replay the original call latency.

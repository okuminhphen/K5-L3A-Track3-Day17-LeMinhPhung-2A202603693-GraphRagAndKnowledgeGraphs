# Benchmark results

25 questions · generator = MODEL_STRONG (`gpt-4o`) · judge = same model, judge cost excluded

prices (USD per 1M tokens in / out, as recorded per row): strong 2.5 / 10 · fast 0.15 / 0.6

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 28% | 0% | 1.94 | 1.0 | 52 / 71 | 0.0008 | 0 |
| flat | 94% | 93% | 1.52 | 1.0 | 1000 / 62 | 0.0031 | 0 |
| agentic | 92% | 92% | 2.96 | 2.2 | 1846 / 89 | 0.0026 | 0 |
| wiki | 62% | 83% | 1.28 | 1.0 | 990 / 39 | 0.0029 | 0 |
| graph | 80% | 72% | 1.60 | 1.0 | 2586 / 54 | 0.0070 | 0 |
| hybrid | 78% | 96% | 1.67 | 1.0 | 2778 / 60 | 0.0075 | 0 |

## Accuracy by question type

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (n=2) | 25% | 75% | 100% | 50% | 50% | 50% |
| conflict (n=1) | 50% | 50% | 50% | 100% | 50% | 50% |
| cross_component (n=3) | 0% | 100% | 67% | 83% | 67% | 67% |
| multi_hop (n=4) | 25% | 100% | 100% | 50% | 75% | 75% |
| single_hop (n=13) | 38% | 96% | 96% | 54% | 88% | 85% |
| unanswerable (n=2) | 0% | 100% | 100% | 100% | 100% | 100% |

## One-off indexing cost

| index | LLM calls | tokens in / out | LLM time (s) | cost (USD) |
|---|---|---|---|---|
| wiki | 132 | 200060 / 33422 | 496.6 | 0.3271 |
| graph | 110 | 116127 / 66003 | 588.3 | 0.9503 |

## Per-question scores

| id | type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|---|
| q01 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q02 | single_hop | 0.5 | 0.5 | 1.0 | 0.5 | 1.0 | 0.5 |
| q03 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 0.5 | 0.5 |
| q04 | single_hop | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q05 | single_hop | 1.0 | 1.0 | 1.0 | 0.5 | 1.0 | 0.5 |
| q06 | multi_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 0.0 |
| q07 | aggregation | 0.0 | 0.5 | 1.0 | 0.0 | 0.0 | 0.0 |
| q08 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q09 | cross_component | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q10 | cross_component | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q11 | conflict | 0.5 | 0.5 | 0.5 | 1.0 | 0.5 | 0.5 |
| q12 | single_hop | 0.0 | 1.0 | 0.5 | 1.0 | 1.0 | 1.0 |
| q13 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q14 | cross_component | 0.0 | 1.0 | 0.0 | 1.0 | 0.0 | 0.0 |
| q15 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q16 | single_hop | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q17 | multi_hop | 0.5 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q18 | multi_hop | 0.0 | 1.0 | 1.0 | 0.5 | 0.5 | 1.0 |
| q19 | single_hop | 0.5 | 1.0 | 1.0 | 0.0 | 0.0 | 1.0 |
| q20 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q21 | aggregation | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q22 | single_hop | 0.5 | 1.0 | 1.0 | 0.0 | 1.0 | 0.5 |
| q23 | multi_hop | 0.5 | 1.0 | 1.0 | 0.5 | 0.5 | 1.0 |
| q24 | unanswerable | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q25 | unanswerable | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |

Prices come from PRICE_* in .env at run time (placeholders unless you set them); indexing cost is priced when the index is built. Latency = max(wall time, recorded LLM time): cache hits replay the original call latency.

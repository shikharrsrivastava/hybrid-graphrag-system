# HotpotQA Development-Set Pilot: Evaluation Report

## 1. Scope and claim boundary

This report documents an archived **10-question pilot** drawn from the HotpotQA development set. It is not a run over the full HotpotQA benchmark and should not be cited as a leaderboard result or as an estimate of generalisation to unseen benchmark questions.

The 10-question sample contains:
- **9 independent evaluation questions**: five bridge questions and four comparison questions.
- **1 regression-control question** (Q2): reuses a previously indexed knowledge base and is excluded from the independent aggregate.

The machine-readable source of the final figures is `experiments/hotpotqa/pilot_10_results_v3.json`. The sample manifest is `experiments/hotpotqa/pilot_10_manifest.json`.

## 2. Evaluation setup

- Dataset: selected questions from the HotpotQA development split.
- Contexts: the candidate context documents for each question; each independent question is indexed in its own knowledge base.
- Query interface: `HybridGraphRAG.from_existing(...)`.
- Retrieval mode: `hybrid`.
- Pipeline: query planning, graph/vector hybrid retrieval, context assembly, and answer generation.
- Repeated evaluation: one recorded run per question in the archived V3 result.
- Regression control: Q2 reopens the previously indexed knowledge base rather than rebuilding a new independent knowledge base.

The archived run records the result of one configuration and one small sample. The question sample is selected, not a random full-benchmark evaluation. The results therefore establish only what happened on these questions under this configuration.

## 3. V1 → V2 → V3 progression

The archived result files report the following independent-question answer metrics:

| Metric | V1 | V2 | V3 |
|---|---:|---:|---:|
| Independent questions completed | 9 | 9 | 9 |
| Exact Match | 2/9 (0.222) | 6/9 (0.667) | 9/9 (1.000) |
| Token F1 | 0.222 | 0.762 | 1.000 |
| Mean supporting-document Recall@2 | 1.000 | 1.000 | 1.000 |
| Mean supporting-document Recall@5 | 1.000 | 1.000 | 1.000 |
| Mean query latency | 96.57 s | 50.97 s | 52.40 s |
| Median query latency | 93.05 s | 51.88 s | 42.16 s |

These are successive engineering iterations over the same small question set, not three independent test sets. V3 should be interpreted as the final result on this development pilot after iterative fixes, not as an unbiased held-out estimate.

## 4. V3 aggregate results

The V3 machine-readable report records:

| Metric | Result |
|---|---:|
| Independent questions | 9 |
| Completed / failed | 9 / 0 |
| Exact Match | 9/9 (1.000) |
| Token F1 | 1.000 |
| Abstention rate | 0% |
| Mean supporting-document Recall@2 | 1.000 |
| Mean supporting-document Recall@5 | 1.000 |
| Complete supporting-document coverage at 2 / 5 | 9/9 / 9/9 |
| Total emitted citations | 16 |
| Valid emitted citations | 16/16 (100%) |
| Questions with citation coverage | 9/9 |
| Mean gold supporting-document coverage by citations | 0.8889 |
| Mean query latency | 52.40 s |
| Median query latency | 42.16 s |
| Total query duration across 9 questions | 471.61 s |

### Citation terminology

Three distinct quantities must not be conflated:

1. **Citation validity / precision among emitted citations:** all 16 emitted citations passed the run's source-chunk validity check (16/16).
2. **Citation question coverage:** every one of the nine questions had at least one citation.
3. **Gold supporting-document coverage by citations:** averaged 88.9%. Some answers cited only part of the gold supporting-document set, even though retrieval contained all gold supporting documents in the top results.

Thus, "100% citation precision" does **not** mean every gold supporting document was cited.

## 5. Per-question V3 results

The regression-control Q2 is intentionally excluded from this table.

| ID (prefix) | Type | Gold answer | V3 canonical answer | EM | Valid citations |
|---|---|---|---|---:|---:|
| `5a813372` | Comparison | Robert Erskine Childers DSC | Robert Erskine Childers DSC | 1 | 2/2 |
| `5ab29c24` | Comparison | yes | yes | 1 | 2/2 |
| `5a8db19d` | Comparison | yes | yes | 1 | 2/2 |
| `5adbf0a2` | Comparison | no | no | 1 | 2/2 |
| `5abd9452` | Bridge | YG Entertainment | YG Entertainment | 1 | 1/1 |
| `5ae0d4c9` | Bridge | 1969 until 1974 | 1969 until 1974 | 1 | 2/2 |
| `5a8e3ea9` | Bridge | Greenwich Village, New York City | Greenwich Village, New York City | 1 | 1/1 |
| `5a85ea09` | Bridge | Animorphs | Animorphs | 1 | 2/2 |
| `5a877e5d` | Bridge | Don Jakoby | Don Jakoby | 1 | 2/2 |

The row-level answers and citation records are stored in `experiments/hotpotqa/pilot_10_results_v3.json`.

## 6. Regression-control question

Q2 (`5a8b57f25542995d1e6f1371`, "Were Scott Derrickson and Ed Wood of the same nationality?") was run against a pre-existing knowledge base. Its V3 output was `yes`, with two valid citations. This was useful as a regression check that reopening a persisted knowledge base continued to work. It is not an independent question-level indexing run and is not included in the 9-question metrics.

## 7. Interpretation

The strongest supported conclusion is:

> On this selected nine-question development pilot, the V3 configuration answered all nine questions exactly, retrieved both gold supporting documents within the top two results for every question, and emitted 16 citations that all passed the run's citation-validity check.

The result does **not** show:
- 100% accuracy on the full HotpotQA dataset;
- statistically reliable generalisation to unseen questions;
- superiority over current GraphRAG or dense-retrieval baselines;
- full semantic entailment for every citation; or
- production readiness.

The V1–V3 progression is useful engineering evidence that the observed errors on this sample were reduced. Since the same sample informed iterative changes, a held-out evaluation is necessary before making broader performance claims.

## 8. Reproduction and related artifacts

The archived run can be inspected directly in:

- `experiments/hotpotqa/pilot_10_results_v3.json`
- `experiments/hotpotqa/pilot_10_manifest.json`
- `experiments/hotpotqa/pilot_10_run_state.json`

For current commands, environment capture, live-model reruns, and the current diagnostic runner, see [REPRODUCIBILITY.md](REPRODUCIBILITY.md). The current runner does not claim to regenerate the archived V1/V2/V3 files byte-for-byte.

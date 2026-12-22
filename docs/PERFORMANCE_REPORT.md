# Performance Notes and Historical Measurements

## 1. How to read this report

Performance in this repository depends on the local machine, Ollama version, model build/quantization, prompt length, corpus, and whether models are already loaded in memory. Values in this file are historical observations from specific runs, not service-level guarantees or expected performance on every machine.

The development workstation recorded in the archived experiments was an Apple M2 with 16 GB unified memory running local Ollama. The default models were Gemma 3 4B and EmbeddingGemma.

## 2. Archived end-to-end pilot latency

The archived HotpotQA V3 pilot contains nine independent question queries:

| Measurement | Value |
|---|---:|
| Mean query latency | 52.40 s |
| Median query latency | 42.16 s |
| Total query duration | 471.61 s |
| Questions | 9 |

This is a small selected development-set pilot, not a load test. It includes query planning and answer generation for the recorded configuration. Indexing latency is not represented by the V3 aggregate because these queries reopened pre-indexed knowledge bases.

Source: `experiments/hotpotqa/pilot_10_results_v3.json`.

## 3. Archived generation-model latency

In a separate frozen-evidence comparison on nine independent questions:

| Model | Mean generation latency |
|---|---:|
| Gemma 3 4B | 34.80 s |
| Qwen 2.5 7B | 84.42 s |

These are generation-model timings from a different protocol and should not be compared directly with the V3 end-to-end query latency. See [MODEL_EVALUATION.md](MODEL_EVALUATION.md) and `experiments/hotpotqa/model_comparison_report.json`.

## 4. Community-summary refresh observation

An older engineering report recorded a reduction from 661.00 s to 171.51 s for a 52-community refresh after adding a deterministic singleton fast path (43 singleton communities handled without LLM summarization calls in that recorded run). Treat this as a single-corpus optimization observation, not a general speedup guarantee.

The implementation's singleton fast path is in the community summarization code. Re-run the benchmark on the target corpus and hardware before quoting the percentage improvement as an expected result.

## 5. Why online query time is dominated by inference

Graph traversal, ChromaDB lookup, evidence merge, and rank fusion are conventional local retrieval operations. The LLM-backed planner and answer generation are typically the expensive stages on a laptop. The relative cost depends on query intent, evidence length, model warm-up, and hardware.

The current RRF implementation combines graph and vector ranks. Community-derived evidence is merged into the candidate set but does not receive a separate community-rank term. This can affect both ranking behaviour and how retrieval latency should be interpreted.

## 6. Recommended measurement protocol

For any new performance claim, record at least:

- Git commit and config snapshot;
- Python, dependency, Ollama, and model versions/digests;
- CPU/GPU/RAM and operating system;
- corpus size, document/chunk/entity/edge/community counts;
- cold-start versus warm-model status;
- indexing, query-planning, each retrieval route, context-building, and generation latency separately;
- number of repetitions and mean/median plus dispersion; and
- whether the run is a synthetic diagnostic, development benchmark, or held-out evaluation.

Do not report "sub-second generation" or production throughput from the current laptop measurements. The repository has not established those claims through a multi-user load test.

# Evaluation and Reproducibility Notes

This document separates the repository's archived results from the procedures available in the current code. It is intended to prevent small or historical experiments from being presented as broad benchmark claims.

## 1. Environment and run metadata

The package declares Python >=3.10 and dependency version ranges in pyproject.toml; there is currently no fully pinned lockfile. The default local inference configuration is:

- LLM: gemma3:4b
- Embeddings: embeddinggemma:latest (expected dimension: 768)
- Inference server: Ollama at http://localhost:11434
- Temperature: 0.0

For every result intended for a paper, report, or supervisor update, record:

~~~bash
git rev-parse HEAD
python --version
python -m pip freeze
ollama --version
ollama list
~~~

Also preserve the exact YAML configuration used, the input dataset version/hash, the output JSON, the operating system/hardware, and the model digests or immutable model versions. Model tags such as latest can move over time, so the same tag is not a complete model pin.

## 2. Run the test suite

Install the project and development dependencies:

~~~bash
python -m pip install -e ".[dev]"
~~~

Run tests:

~~~bash
python -m pytest -q
~~~

The current repository snapshot contains 20 test modules under tests/. Record the actual pass/skip/failure summary from the local run; this documentation intentionally does not state an expected passing-test count because the test suite has not been re-executed as part of this documentation update.

Most unit tests use controlled or mocked components. A passing test suite is not a substitute for evaluating extraction, entity resolution, retrieval, and generation with the live local models.

## 3. Demo paths

### Offline precomputed walkthrough

~~~bash
python experiments/demo/demo.py
~~~

This uses the checked-in precomputed demo result. It is useful for inspecting the presentation flow without running inference, but it is **not** a fresh end-to-end model evaluation.

### Live demo

Start Ollama and make sure the configured models are available:

~~~bash
ollama serve
ollama pull gemma3:4b
ollama pull embeddinggemma:latest
python experiments/demo/demo.py --live
~~~

The live demo exercises the engine and can take several minutes on a laptop. The script's --live --record option rewrites the precomputed demo output; do not use --record unless you intend to update that artifact.

### Public API quickstart

~~~bash
python examples/quickstart.py
~~~

This creates a temporary document corpus, indexes it, executes a query, and reopens the persisted knowledge base. It requires the local Ollama models.

## 4. Current HotpotQA diagnostic runner

The current runner is run_hotpot.py. It defaults to the checked-in 20-question smoke dataset, a five-question limit, the academic domain configuration, and full contexts.

A small full-context smoke run:

~~~bash
python run_hotpot.py \
  --context-mode full \
  --limit 5 \
  --output experiments/hotpotqa/full_context_smoke.json
~~~

A larger run over the checked-in smoke file:

~~~bash
python run_hotpot.py \
  --context-mode full \
  --limit 20 \
  --output experiments/hotpotqa/full_context_20.json
~~~

The runner creates a question-specific input directory and knowledge base for each question. For each question it evaluates vector_only, graph_only, hybrid, and community_aware, then writes per-question route diagnostics, evidence, latency, answer metrics, and aggregate summaries to the requested JSON output. It calls the configured local models, so runtime depends heavily on hardware and model versions.

### Full-context versus oracle-context

~~~bash
python run_hotpot.py \
  --context-mode oracle \
  --limit 5 \
  --output experiments/hotpotqa/oracle_context_smoke.json
~~~

- full indexes all context documents supplied with each benchmark question.
- oracle indexes only the documents named by the gold supporting-facts metadata (with a fallback if that metadata is missing or empty).

The oracle condition is an evidence-availability diagnostic/upper-bound condition. It is **not** a realistic end-to-end retrieval result because gold support information is used to select the input corpus.

The current runner is a diagnostic harness. Do not assume that invoking it reproduces the archived V1/V2/V3 reports exactly: those reports were generated in earlier runs and use their own saved outputs and protocol descriptions. Preserve the output JSON and environment metadata for any new run.

## 5. Interpreting the archived HotpotQA V3 pilot

Primary artifacts:

- docs/HOTPOTQA_EVALUATION.md
- experiments/hotpotqa/pilot_10_results_v3.json
- experiments/hotpotqa/pilot_10_manifest.json
- experiments/hotpotqa/pilot_10_run_state.json

The archived pilot sampled 10 HotpotQA development questions. One question (Q2) reused an existing knowledge base as a regression control; the reported independent aggregate covers the other **9 questions**, each indexed in its own knowledge base.

The V3 report records:

| Metric | Result |
|---|---:|
| Independent questions | 9 |
| Exact Match | 9/9 |
| Token F1 | 1.000 |
| Supporting-document Recall@2 / Recall@5 | 1.000 / 1.000 |
| Complete supporting evidence at 2 / 5 | 1.000 / 1.000 |
| Emitted citation validity | 16/16 |
| Questions with citation coverage | 9/9 |
| Mean gold supporting-document coverage | 0.8889 |
| Mean / median query latency | 52.40 s / 42.16 s |

Interpret the citation fields carefully:

- **Citation precision among emitted citations** was 100% (16 of 16 emitted citations passed the report's validity checks).
- **Citation question coverage** was 100% (all 9 questions had citation coverage).
- **Mean gold supporting-document coverage** was 88.9%; this is not 100%.

This is a small, selected development-set pilot. The sample size is nine independent questions, not the full HotpotQA benchmark. It is useful as an engineering smoke/pilot result, not as a statistically robust claim of general benchmark accuracy.

## 6. Separate model-generation comparison

experiments/hotpotqa/model_comparison_report.json records a separate controlled comparison with frozen retrieved evidence and a sample size of nine:

| Metric | Gemma 3 4B | Qwen 2.5 7B |
|---|---:|---:|
| Exact Match | 8/9 (0.889) | 7/9 (0.778) |
| Token F1 | 0.889 | 0.852 |
| Mean generation latency | 34.80 s | 84.42 s |

This is a generation-model comparison on a fixed evidence context, not the same protocol as the end-to-end V3 pilot. Do not combine these aggregates into one table or use them as a direct estimate of full-system performance on unseen datasets.

docs/PERFORMANCE_REPORT.md contains older summary values that were not consistent with this raw model-comparison artifact. The performance report now flags that table as historical and directs readers to the raw-backed comparison above.

## 7. Synthetic knowledge-graph experiments

The repository also contains a procedurally generated synthetic-company benchmark under experiments/synth_kg/ and experiments/synth_kg_fix/. Its protocols distinguish development and fresh-seed runs and specify retrieval-only metrics, graph-free baselines, confidence intervals, and paired tests.

Before citing any result from these experiments:

1. Read the corresponding PROTOCOL.md and REPORT.md/FINAL_REPORT.md.
2. Identify which seed, corpus, and run is being discussed.
3. Respect the report's stated limitations and decision rules.
4. Do not treat seed-7 development results as independent confirmation.
5. Do not reuse seed-11 as a fresh confirmation after it has been consumed by diagnosis.

See [the synthetic KG protocol](../experiments/synth_kg_fix/PROTOCOL.md) and [the final report](../experiments/synth_kg_fix/FINAL_REPORT.md).

## 8. What is needed for stronger reproducibility

Before treating this codebase as a paper-ready experimental artifact, the next improvements should be:

- Add a resolved dependency lockfile or reproducible environment specification.
- Record immutable Ollama model digests and the exact Ollama version with every run.
- Tie each report to a Git commit, config snapshot, input-data hash, and output artifact.
- Separate exploratory tuning, development evaluation, and held-out confirmation in both naming and storage.
- Re-run key comparisons from a clean environment and preserve command lines and machine-readable results.
- Add CI for the offline test suite and a separately labelled optional live-model smoke test.

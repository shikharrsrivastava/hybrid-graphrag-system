# Controlled Generation-Model Comparison

## 1. Purpose

This experiment compares Gemma 3 4B and Qwen 2.5 7B as the **answer-generation model** in the Hybrid GraphRAG pipeline. It uses frozen retrieved evidence so that both models receive the same evidence context for each question.

This is a small, historical comparison on nine independent questions from the HotpotQA development-set pilot. It is not a general model leaderboard or a full end-to-end comparison of independently retrieved pipelines.

## 2. Experimental setup

The archived report records the following conditions:

- Hardware: Apple M2, 16 GB unified memory.
- Inference: local Ollama.
- Temperature: 0.0.
- Evidence: identical frozen retrieved chunks and graph paths for both models.
- Output: the same prompt and structured Pydantic answer schema.
- Models: `gemma3:4b` and `qwen2.5:7b`.

The comparison aggregates exclude the reused Q2 regression-control question. The source artifact is `experiments/hotpotqa/model_comparison_report.json` (sample size: 9).

## 3. Aggregate results

| Metric | Gemma 3 4B | Qwen 2.5 7B |
|---|---:|---:|
| Exact Match | 8/9 (0.889) | 7/9 (0.778) |
| Token F1 | 0.889 | 0.852 |
| Mean generation latency | 34.80 s | 84.42 s |
| Abstention rate | 0% | 0% |

Gemma was faster in this particular run. These figures are conditional on the frozen evidence, the prompt/schema, Ollama versions, model builds, and M2 hardware recorded for the experiment. They should not be generalized to other machines, model quantizations, prompts, or datasets.

## 4. What this comparison does and does not isolate

Because the evidence was frozen, this experiment primarily compares how the two generation models used a shared context and populated the structured answer output. It does not compare:

- their entity extraction quality;
- their entity-resolution decisions;
- their query-planning quality;
- their ability to retrieve supporting evidence; or
- full-system performance when each model independently drives all LLM calls.

It is therefore best described as a **controlled answer-generation comparison**, not as proof that one model is universally better for GraphRAG.

## 5. Reproducing and reporting

Inspect `experiments/hotpotqa/model_comparison_report.json` for per-question outputs and aggregate values. The experiment should be rerun only with the exact frozen evidence, prompt, schema, model versions, and environment recorded. Capture:

~~~bash
git rev-parse HEAD
python --version
python -m pip freeze
ollama --version
ollama list
~~~

See [REPRODUCIBILITY.md](REPRODUCIBILITY.md) for the broader evaluation protocol and limitations.

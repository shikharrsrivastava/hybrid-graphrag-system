# Known Limitations and Research Directions

This page describes limitations visible in the current implementation and archived experiments. It distinguishes implemented safeguards from guarantees that have not been established.

## 1. Entity resolution

The default resolver is conservative, but it is not an exhaustive pairwise matcher.

- Name normalization and deterministic person-name/alias rules run before or alongside embedding-based candidate discovery.
- Embedding similarity uses a top-ranked candidate rather than comparing every mention against every canonical entity.
- The default candidate threshold is 0.82; the automatic merge threshold is 0.95.
- Entity-type compatibility is required by default.
- Ambiguous candidates in the configured similarity band can be verified with the local LLM.

This design can yield high precision at the expense of recall. A true match can be missed if the correct candidate is not top-ranked, is filtered by type, falls below the candidate threshold, or is rejected by the verifier. Conversely, deterministic rules and automatic high-threshold merges can still make mistakes. The thresholds do not establish measured precision/recall; labelled pair or cluster evaluation is needed.

**Research directions:** top-k candidate generation, blocking/candidate-recall analysis, calibrated decision policies, pairwise-to-cluster consistency, noisy-oracle evaluation, and cluster-level error analysis.

## 2. Coreference and relation extraction

The system does not implement general document-level coreference resolution. Sentences whose relation endpoints are pronouns or implicit references may fail endpoint/evidence validation or may not be connected to the intended canonical entity.

The extraction LLM can omit facts, reverse a relation, assign a wrong entity type, or select a semantically inappropriate relation. Pydantic schemas, evidence-quote checks, polarity handling, and ontology validation catch some structural or unsupported outputs, but cannot guarantee semantic correctness.

Archived synthetic-KG audits document examples of pronoun-related missing edges, partial-name alias failures, and incorrectly typed or directed relations. These findings are corpus- and prompt-specific; see `experiments/synth_kg_fix/FINAL_REPORT.md` and `docs/REPRODUCIBILITY.md`.

## 3. Graph construction and community detection

The knowledge graph is an in-memory directed `igraph` multigraph. It is not a distributed or disk-backed graph database. Large corpora may exceed practical single-process memory or build-time limits.

Leiden is applied to a separate undirected projection; the directed graph used for traversal remains unchanged. Projection weights count distinct source chunks supporting each unordered entity pair. Community quality and granularity depend on graph topology, edge weighting, resolution, and random seed. Small or sparse graphs may produce many singleton or tiny communities.

Community summaries are LLM-generated for non-trivial communities. Their fidelity depends on extraction quality and the evidence supplied to the summarizer. A citation or provenance link to a supporting chunk is traceability, not a formal semantic entailment proof.

## 4. Retrieval and ranking

The current RRF implementation computes a score from graph rank and vector rank:

$$
RRF(d)=\frac{1}{k+r_g(d)}+\frac{1}{k+r_v(d)}
$$

Community evidence is merged into the candidate set and retains community provenance, but the current reranker does not add an independent community-rank term. Therefore, the system should not be described as a symmetric three-way graph/vector/community RRF implementation.

Graph retrieval depends on query planning and seed resolution. A missing or incorrect seed can prevent useful graph traversal. Traversal is bounded by the configured maximum hop count (default 3), and strict relationship-path constraints can limit paths that would otherwise be useful.

Optional provenance expansion, document-title discovery, and entity-description discovery are configuration-controlled and disabled by default in the base configuration. Their effects should be evaluated separately rather than assumed to improve retrieval.

## 5. Answer generation and grounding

The answer generator uses retrieved context and returns structured fields such as answer, canonical answer, abstention metadata, and cited chunk IDs. The system validates that citations refer to available source chunks, but citation validity alone does not prove that the answer statement is entailed by the cited text.

LLM outputs may be incomplete, incorrect, or malformed. Temperature zero does not make model inference fully deterministic across model builds, runtime versions, hardware, or prompt changes. Abstention behaviour also depends on the retrieved context and generation instructions.

The comparative-reasoning heuristics are benchmark-sensitive. The default `comparative_reasoning_mode` is `off`; enabling `enforce` should be done only after evaluating the heuristics on the target domain.

## 6. Documents and modalities

The ingestion pipeline supports digital PDFs with extractable text, Markdown, and plain-text files. Image-only/scanned PDFs require OCR before ingestion. The current pipeline is text-centric and does not provide native image understanding, table-layout reasoning, or multimodal document grounding.

## 7. Local inference and deployment

The default configuration uses Ollama at `http://localhost:11434`, Gemma 3 4B, and EmbeddingGemma. Local inference avoids sending source documents to a hosted model provider when the service is kept local, but the repository does not itself certify host security, endpoint exposure, disk encryption, or access control.

Latency and memory use vary with prompt size, model versions, quantization, context length, warm-up state, and hardware. Historical M2 measurements in `docs/PERFORMANCE_REPORT.md` are observations from particular runs, not service-level guarantees.

The repository currently has dependency version ranges but no fully pinned lockfile, and model tags such as `latest` are not immutable experiment identifiers. Reproducible work should capture package versions, Ollama version, model digests, Git commit, config snapshot, and dataset hashes.

## 8. Evaluation limitations

The archived HotpotQA V3 pilot covers nine independent questions plus a separate reused regression-control question. The nine-question V3 result is useful engineering evidence, not a statistically robust estimate of full HotpotQA performance. V1/V2/V3 are successive iterations on the same small sample, so V3 reflects development on that sample.

The controlled Gemma-versus-Qwen result uses frozen evidence and evaluates answer generation; it does not compare end-to-end extraction, planning, or retrieval quality.

Synthetic-KG experiments use generated corpora and carefully scoped protocols. Development and fresh-seed results must be kept separate. Consult each `PROTOCOL.md` and its associated report before quoting a result. A synthetic corpus can isolate failure modes but does not, by itself, establish performance on naturally occurring enterprise documents.

## 9. Priority research directions

1. Measure candidate-generation recall@k separately from entity-verifier precision/recall.
2. Evaluate pairwise decisions and final clusters, including false-merge propagation and cluster purity.
3. Add coreference-aware extraction or a document-level entity linking stage.
4. Compare the current resolver with blocking, top-k verification, and cluster-consistency methods.
5. Evaluate graph contributions against strong graph-free retrieval baselines on held-out natural corpora.
6. Add a community-rank-aware fusion strategy and test it against the current implementation.
7. Establish a pinned environment and repeatable benchmark protocol with held-out confirmation sets.

# Hybrid GraphRAG: Architecture and Data Flow

## 1. Scope and design

This repository implements a local-first, research-oriented GraphRAG pipeline. It combines:

- structured entity and relationship extraction from source documents;
- ontology-aware validation and conservative entity resolution;
- a directed, provenance-preserving knowledge graph;
- dense vector indexes for chunks, entity descriptions, and community reports;
- Leiden community detection and graph-grounded summaries;
- graph, vector, and community evidence retrieval; and
- grounded answer generation with structured output and source-chunk citations.

The default inference backend is Ollama. The main configured models are Gemma 3 4B for generation/extraction and EmbeddingGemma (768 dimensions) for embeddings. The implementation is modular, but the current repository should be treated as an experimental system rather than a production-certified deployment.

## 2. System overview

~~~mermaid
flowchart TB
  subgraph Build["Offline indexing"]
    A["Documents: PDF / TXT / MD"] --> B["Load, normalize, track pages"]
    B --> C["Deterministic chunking"]
    C --> D["Entity and relation extraction"]
    D --> E["Pydantic, quote, polarity and ontology checks"]
    E --> F["Entity mention resolution"]
    F --> G["Canonical entities and remapped relations"]
    G --> H["Directed igraph multigraph"]
    C --> I["Chunk embeddings"]
    G --> J["Entity-description embeddings"]
    H --> K["Undirected projection + Leiden"]
    K --> L["Grounded community reports"]
    I --> M["ChromaDB"]
    J --> M
    L --> M
    G --> N["JSONL document store"]
    H --> N
  end

  subgraph Ask["Online query"]
    Q["Question"] --> P["Query planner"]
    P --> S["Resolve seed entities"]
    S --> GT["Directed graph traversal"]
    Q --> VT["Dense chunk retrieval"]
    Q --> CT["Community-report retrieval"]
    GT --> EM["Merge evidence by chunk ID"]
    VT --> EM
    CT --> EM
    EM --> RR["RRF using graph and vector ranks"]
    RR --> CB["Context assembly"]
    CB --> AG["Structured answer generation"]
    AG --> O["Answer, canonical answer, abstention and citations"]
  end
~~~

The system has two distinct lifecycles: indexing builds and persists a knowledge base; querying reuses that persisted state to retrieve evidence and generate an answer.

## 3. Indexing pipeline

### 3.1 Loading and chunking

The loader accepts PDF, Markdown, and plain-text sources. Documents are ordered deterministically, normalized, and represented with document/page metadata. The default chunking configuration is:

| Setting | Default |
|---|---:|
| Chunk size | 1,100 characters |
| Chunk overlap | 180 characters |
| Boundary preference | Paragraph/sentence-aware |

Chunk records retain their source document, page numbers, and identifiers so retrieved evidence can be traced back to the original input.

### 3.2 Entity and relationship extraction

The extraction components call the configured Ollama LLM and parse structured responses into Pydantic models. The validation layer checks schema shape and applies configured ontology constraints. Relationship evidence is checked against source text, and polarity is represented explicitly.

This validation reduces malformed or unsupported extractions; it does not guarantee that every accepted relation is factually correct. The LLM can still omit facts, misinterpret a sentence, or assign an incorrect relation.

### 3.3 Entity resolution

The resolver maps extracted entity mentions to canonical entities. The default configuration uses:

| Setting | Default |
|---|---:|
| Candidate similarity threshold | 0.82 |
| Automatic merge threshold | 0.95 |
| Require entity-type match | true |
| LLM verification in ambiguous band | true |

At a high level, the resolver applies name normalization and deterministic compatibility rules first, then uses EmbeddingGemma to discover a candidate. In the configured similarity bands:

- At or above 0.95, the best candidate can be merged automatically.
- From 0.82 up to (but not including) 0.95, the ambiguous candidate can be sent to the LLM verifier.
- Below 0.82, the mention is not merged on embedding similarity and can become a new canonical entity.

The current implementation uses the top-ranked embedding candidate in this path rather than exhaustively checking every canonical entity. Type compatibility is a hard filter by default. The LLM verifier is asked to be conservative; when verification fails, the resolver defaults to keeping entities separate.

These choices favour avoiding incorrect merges, but they can reduce recall. A true match may be missed if it is not surfaced as the top candidate, is filtered by type, falls below the candidate threshold, or is rejected by the verifier. Resolver precision and recall should therefore be measured against labelled pairs/clusters rather than inferred from thresholds alone.

### 3.4 Graph construction and provenance

Canonical entities become vertices in a directed igraph multigraph. Relationships become directed edges. Distinct relation types between the same source and target are preserved; duplicate equivalent relations can be aggregated with their supporting source-chunk identifiers.

The graph validator checks structural references and ontology constraints, computes graph statistics, and creates a deterministic graph fingerprint/manifest. The source document store persists the entities, relationships, chunks, and other records as JSONL under the knowledge-base directory.

### 3.5 Leiden communities

Community detection does **not** mutate the directed graph used for traversal. Instead, the implementation builds a separate undirected projection with the same vertices. For each unordered pair of vertices, the projection edge weight is the number of distinct supporting source-chunk IDs across the directed relations between that pair (with a minimum weight of one for an existing pair).

Leiden uses RBConfigurationVertexPartition, with resolution and random seed supplied by configuration (defaults: 1.0 and 42). Community summaries are generated from member entities, internal relationships, and supporting chunks. Reports are persisted and embedded in the ChromaDB community_reports collection.

## 4. Query and retrieval pipeline

### 4.1 Query planning and seed resolution

The query planner produces a structured plan containing intent, potential seed entities, a target type, and an optional relationship path. Intent determines which retrieval streams are used. Seed names are mapped to canonical graph entities through exact-name, alias/affix, and embedding-based resolution. Ambiguous seed candidates can be retained rather than arbitrarily collapsed.

### 4.2 Evidence routes

The system has three evidence routes:

| Route | Operation | Evidence returned |
|---|---|---|
| Graph | Resolve seed entities, then run directed BFS with a configurable hop limit (default 3) | Source chunks supporting graph paths |
| Vector | Embed the question and query ChromaDB text_chunks | Semantically similar source chunks |
| Community | Retrieve relevant community reports and collect their supporting chunks | Chunks attached to selected community reports |

The hybrid mode follows the planner's LOCAL, GLOBAL, or MIXED intent. Local questions use graph and vector evidence; global questions use community and vector evidence; mixed questions can use all three. The community_aware mode forces the mixed retrieval path. Separate vector_only and graph_only modes are available for comparisons and diagnostics.

### 4.3 Evidence merge and rank fusion

Evidence from the selected routes is merged by chunk_id. The merger retains source-route provenance and relevant graph-path metadata.

The current RRFReranker computes:

\[
\operatorname{RRF}(d)=
\frac{1}{k+r_g(d)}+
\frac{1}{k+r_v(d)}
\]

where k defaults to 60, r_g is the graph rank, and r_v is the vector rank. A missing graph or vector rank contributes zero.

**Important implementation detail:** community-derived evidence is merged into the candidate set, but the current reranker has no separate community-rank term. Therefore, the implementation should not be described as a fully symmetric three-list RRF fusion. Community evidence can still appear in the candidate set and carry community provenance, but its contribution to the score is not equivalent to graph/vector rank contributions.

### 4.4 Context and answer generation

The context builder assembles retrieved chunks, graph paths, and community summaries under the configured character budget (12,000 by default). The answer generator returns structured output including the answer, canonical answer when available, abstention state/reason, and cited chunk identifiers.

Citation checks constrain citations to retrieved/source chunks and preserve document/page metadata. A valid chunk reference is evidence traceability; it is not, by itself, a formal proof that every sentence in the generated answer is entailed by that chunk.

## 5. Persistence and knowledge-base isolation

Each knowledge base is stored under:

~~~text
knowledge_bases/<kb_id>/
├── config_snapshot.yaml
├── manifest.json
├── documents.jsonl
├── pages.jsonl
├── chunks.jsonl
├── mentions.jsonl
├── entities.jsonl
├── relationships.jsonl
├── graph/
│   ├── communities.jsonl
│   └── community_reports.jsonl
└── vector_store/
    └── ChromaDB persistent data
~~~

The exact files present depend on which pipeline stages have run. kb_id scopes storage and vector collections. HybridGraphRAG.from_existing(...) reopens a persisted knowledge base using its configuration snapshot rather than re-ingesting source documents.

## 6. Configuration points that materially affect results

The most consequential defaults live in configs/default.yaml and are merged with a domain ontology under configs/domains/:

- Model names, Ollama URL, temperature, timeout, and retries.
- Chunk size and overlap.
- Entity-resolution similarity thresholds, type matching, and LLM verification.
- Leiden objective, resolution, and seed.
- Graph traversal hop limit, vector/community top-k, final context size, RRF constant, and context character budget.
- Optional provenance expansion, title/entity-description discovery, and comparative-reasoning heuristics.

For a benchmark or paper-ready experiment, preserve the exact config file and record the resolved config snapshot, Git commit, Python package versions, Ollama version, and model digests with every run.

## 7. Known boundaries

- The default entity-resolution path is not exhaustive pairwise matching. Candidate-generation recall can be a bottleneck.
- General document-level coreference resolution is not implemented; pronouns and implicit references can lead to missing graph edges.
- LLM extraction, query planning, and generation remain probabilistic components, even with temperature set to zero.
- Homonyms and entities with sparse descriptions remain difficult to disambiguate.
- igraph is in-memory and single-process; this is not a distributed graph backend.
- Scanned/image-only PDFs need OCR before the text ingestion pipeline can use them.
- Some comparative reasoning rules are benchmark-sensitive and remain disabled by default.
- The repository does not currently provide a fully pinned dependency lockfile or model-digest lock; exact reruns require environment and model metadata to be recorded externally.

## 8. Related documentation

- [Public API](PUBLIC_API.md)
- [Installation](INSTALLATION.md)
- [Evaluation and reproducibility](REPRODUCIBILITY.md)
- [HotpotQA pilot report](HOTPOTQA_EVALUATION.md)
- [Model evaluation](MODEL_EVALUATION.md)
- [Performance report](PERFORMANCE_REPORT.md)
- [Known limitations](KNOWN_LIMITATIONS.md)

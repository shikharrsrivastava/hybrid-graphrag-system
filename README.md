# Hybrid GraphRAG Engine

A research-oriented implementation of **hybrid Graph Retrieval-Augmented Generation (GraphRAG)**. It combines ontology-guided information extraction, conservative entity resolution, a directed knowledge graph, dense vector retrieval, Leiden community detection, and evidence-grounded answer generation.

The default stack runs locally through [Ollama](https://ollama.com/), with [EmbeddingGemma](https://ollama.com/library/embeddinggemma) for dense embeddings and [ChromaDB](https://docs.trychroma.com/) plus [python-igraph](https://igraph.org/python/) for retrieval and graph operations.

> **Project status:** This is an experimental research/engineering implementation, not a production-certified system. Benchmark numbers below are small-sample results and should be interpreted within their stated evaluation scope.

## What it implements

- **Document ingestion:** PDF, Markdown, and plain-text input; deterministic document ordering, page provenance, and boundary-aware chunking.
- **Structured extraction:** Local LLM-based entity and relationship extraction with Pydantic validation, ontology constraints, evidence-quote checks, and polarity handling.
- **Entity resolution:** Name normalization and alias/person-name rules, embedding-based candidate discovery, and optional LLM verification for ambiguous candidates.
- **Knowledge graph:** Directed igraph multigraph preserving relation types and source-chunk provenance.
- **Vector indexing:** ChromaDB collections for source chunks, entity descriptions, and community reports.
- **Community detection:** Leiden clustering over an undirected projection of the directed graph, weighted by distinct supporting chunks.
- **Hybrid retrieval:** Query planning, graph traversal, dense retrieval, community evidence, evidence de-duplication, and Reciprocal Rank Fusion (RRF).
- **Grounded answers:** Structured answer output, canonical answers, abstention metadata, and citations linked to retrieved source chunks.
- **Knowledge-base isolation:** Separate persisted stores and graph state under each knowledge-base ID (kb_id).

## Architecture at a glance

~~~mermaid
flowchart TB
    subgraph Indexing["Offline indexing"]
      A["PDF / Markdown / text"] --> B["Load, normalize and chunk"]
      B --> C["Entity and relation extraction"]
      C --> D["Schema, evidence and ontology validation"]
      D --> E["Conservative entity resolution"]
      E --> F["Canonical entities and relationships"]
      F --> G["Directed igraph multigraph"]
      B --> H["Chunk embeddings"]
      E --> I["Entity-description embeddings"]
      G --> J["Undirected projection for Leiden"]
      J --> K["Community reports"]
      H --> L["ChromaDB"]
      I --> L
      K --> L
      F --> M["JSONL document store"]
      G --> M
    end

    subgraph Query["Online query"]
      Q["Question"] --> P["Query planner"]
      P --> S["Seed resolution and graph traversal"]
      Q --> V["Dense vector retrieval"]
      Q --> C2["Community retrieval"]
      S --> X["Merge evidence by chunk ID"]
      V --> X
      C2 --> X
      X --> R["RRF over graph and vector ranks"]
      R --> CTX["Context builder"]
      CTX --> GEN["Grounded answer generation"]
      GEN --> OUT["Answer, abstention and citations"]
    end
~~~

See [the architecture document](docs/architecture.md) for component responsibilities, data flow, resolution thresholds, storage, and implementation caveats.

## Installation

### Requirements

- Python 3.10 or later (the project classifiers include Python 3.10–3.13).
- [Ollama](https://ollama.com/) running locally.
- Sufficient RAM for the selected local language and embedding models. The documented development setup used an Apple M2 with 16 GB unified memory; your latency and memory use will vary.

Install the Ollama models used by the default configuration:

~~~bash
ollama pull gemma3:4b
ollama pull embeddinggemma:latest
~~~

Clone the repository and install the package:

~~~bash
git clone https://github.com/shikharrsrivastava/hybrid-graphrag-system.git
cd hybrid-graphrag-system

python3 -m venv .venv
source .venv/bin/activate

python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
~~~

Start the Ollama service in a separate terminal if it is not already running:

~~~bash
ollama serve
~~~

The dependency declarations use compatible version ranges rather than a fully pinned lockfile. For a reproducible experiment, record the resolved Python packages and exact Ollama model versions/digests alongside the run.

## Quickstart: Python API

Use a domain configuration that matches your corpus. The example below uses the academic ontology; change it for another domain as appropriate.

~~~python
from hybrid_graphrag import HybridGraphRAG

with HybridGraphRAG.from_config(
    "configs/domains/academic.yaml",
    kb_id="research_kb",
) as rag:
    # Index a directory containing PDF, Markdown or text documents.
    index_stats = rag.ingest("./data/my_documents", rebuild=True)
    print("Indexed:", index_stats)

    result = rag.query(
        "Which researchers are associated with the project?",
        mode="hybrid",
    )

    print("Answer:", result.answer)
    print("Canonical answer:", result.canonical_answer)
    print("Abstained:", result.abstained)

    for citation in result.citations:
        print(
            citation.chunk_id,
            citation.filename,
            citation.page_numbers,
        )
~~~

The public facade is hybrid_graphrag.HybridGraphRAG. It provides from_config, from_existing, ingest, query, get_kb_stats, and lifecycle methods. See [the public API reference](docs/PUBLIC_API.md).

## Retrieval modes

| Mode | Retrieval behaviour |
|---|---|
| hybrid | Uses the planner's intent to select graph, vector, and/or community evidence. |
| vector_only | Dense retrieval over indexed text chunks. |
| graph_only | Seed resolution followed by directed graph traversal. |
| community_aware | Community reports plus dense text evidence. |

**RRF implementation detail:** the current reranker calculates RRF from graph rank and vector rank. Community-derived evidence is included in the merged candidate set with its provenance, but the current score does not add a separate community-rank term. This distinction is documented rather than describing the implementation as three-way rank fusion.

## Evaluation snapshot

The repository contains several evaluation tracks. These figures are **not** a full-scale or official HotpotQA benchmark result.

### HotpotQA development-set pilot

The archived V3 report covers **9 independent questions** from a small, selected HotpotQA development-set sample. One additional question was reused as a regression control against a previously indexed knowledge base; it is not part of the 9-question independent aggregate.

| Metric | Archived V3 pilot result |
|---|---:|
| Exact Match | 9/9 (1.000) |
| Token F1 | 1.000 |
| Supporting-document Recall@2 / Recall@5 | 1.000 / 1.000 |
| Complete supporting evidence at 2 / 5 | 1.000 / 1.000 |
| Emitted citations validated | 16/16 (100%) |
| Questions with citation coverage | 9/9 (100%) |
| Mean gold supporting-document coverage | 88.9% |
| Mean / median query latency | 52.4 s / 42.2 s |

Citation precision and gold-support coverage are different: all emitted citations in this pilot were valid, but the cited material covered 88.9% of the gold supporting documents on average. The result is a small pilot, not evidence of 100% accuracy on HotpotQA generally. See [the full evaluation report](docs/HOTPOTQA_EVALUATION.md) and archived run data under experiments/hotpotqa/.

### Separate model-generation comparison

A separate controlled comparison on 9 questions, using frozen retrieved evidence, reports Gemma 3 4B at 8/9 EM (0.889) and Qwen 2.5 7B at 7/9 EM (0.778). Mean generation latency was 34.8 s and 84.4 s respectively in that run. This is a different protocol from the end-to-end V3 pilot; see [the model evaluation report](docs/MODEL_EVALUATION.md).

For reproduction instructions and caveats about the archived runs, see [Evaluation and Reproducibility](docs/REPRODUCIBILITY.md).

## Repository layout

~~~text
hybrid-graphrag-system/
├── hybrid_graphrag/          # Public Python API and result models
├── src/
│   ├── core/                 # Config, ontology, interfaces and data models
│   ├── ingestion/            # PDF loading and deterministic chunking
│   ├── extraction/           # Entity/relation extraction and schemas
│   ├── resolution/           # Canonical entity resolution
│   ├── embeddings/            # Ollama embedding service
│   ├── graph/                # Graph construction, validation and traversal
│   ├── communities/          # Leiden community report generation
│   ├── retrieval/            # Planning, graph/vector/community retrieval, RRF
│   ├── generation/            # Grounded answer generation
│   ├── storage/               # JSONL document store and ChromaDB
│   └── engine.py              # Pipeline orchestration
├── configs/                   # Default and domain-specific configurations
├── prompts/                   # LLM prompt templates
├── adapters/                  # Dataset adapters
├── examples/                  # Public API quickstart
├── tests/                     # Unit and integration tests
├── experiments/               # Evaluation protocols, scripts and run artifacts
├── docs/                      # Architecture, API, setup and evaluation reports
├── main.py                    # CLI entrypoint
└── run_hotpot.py               # Question-isolated HotpotQA diagnostic runner
~~~

## Tests and demos

Run the test suite:

~~~bash
python -m pytest -q
~~~

The tests include mocked/local component tests and integration checks. A passing test suite does not replace live evaluation with the configured Ollama models.

An offline, precomputed walkthrough is available:

~~~bash
python experiments/demo/demo.py
~~~

To run the demo through the live engine instead, start Ollama and use:

~~~bash
python experiments/demo/demo.py --live
~~~

For a new live ingestion/query example, use:

~~~bash
python examples/quickstart.py
~~~

## Limitations and research directions

- The default entity resolver is conservative and uses a top-ranked embedding candidate for its ambiguous verification path; candidate-generation misses can reduce recall.
- The system does not implement general document-level coreference resolution. Pronouns and implicit references can therefore cause missing or incorrect graph edges.
- LLM extraction and answer generation can still make errors. Schema, ontology, evidence-quote, and citation checks reduce some failure modes but do not prove semantic correctness.
- Entity names can be ambiguous across contexts. Type constraints and contextual descriptions help, but homonyms remain a challenge.
- The graph is held in process memory using igraph; this is not a distributed graph database.
- Scanned PDFs without an embedded text layer require OCR before ingestion.
- Local model inference is slower than hosted inference and depends on hardware, model version, context size, and Ollama settings.
- Some comparative-reasoning heuristics are benchmark-sensitive and are disabled by default in the general configuration.

## Documentation

- [Architecture](docs/architecture.md)
- [Installation](docs/INSTALLATION.md)
- [Public API](docs/PUBLIC_API.md)
- [Evaluation and reproducibility](docs/REPRODUCIBILITY.md)
- [HotpotQA pilot report](docs/HOTPOTQA_EVALUATION.md)
- [Model comparison](docs/MODEL_EVALUATION.md)
- [Performance report](docs/PERFORMANCE_REPORT.md)
- [Known limitations](docs/KNOWN_LIMITATIONS.md)

## License

Released under the MIT License; see [LICENSE](LICENSE).

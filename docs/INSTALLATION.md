# Installation and Setup

## 1. Requirements

- Python 3.10 or later (`pyproject.toml` declares `requires-python = ">=3.10"`).
- [Ollama](https://ollama.com/) for local language-model and embedding inference.
- Disk space for dependencies, the selected model files, and persisted knowledge bases.
- Memory depends on the chosen models and corpus size. The documented development environment used an Apple M2 with 16 GB unified memory; that is an observed setup, not a guaranteed minimum for every workload.

The repository declares compatible dependency ranges in `pyproject.toml`; it does not currently include a fully pinned lockfile.

## 2. Install Ollama and pull models

Install Ollama using the instructions for your operating system at [ollama.com/download](https://ollama.com/download).

Pull the models referenced by the default configuration:

~~~bash
ollama pull gemma3:4b
ollama pull embeddinggemma:latest
~~~

Optional alternative generation model used in the archived comparison:

~~~bash
ollama pull qwen2.5:7b
~~~

Check what is installed:

~~~bash
ollama list
~~~

Model tags can change over time. For a reproducible experiment, record the model digest shown by your local Ollama installation and the Ollama version.

## 3. Clone and install

~~~bash
git clone https://github.com/shikharrsrivastava/hybrid-graphrag-system.git
cd hybrid-graphrag-system

python3 -m venv .venv
source .venv/bin/activate

python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
~~~

To install runtime dependencies only:

~~~bash
python -m pip install -e .
~~~

## 4. Start Ollama

If the Ollama desktop application is not already running, start the service:

~~~bash
ollama serve
~~~

The default configuration expects the Ollama API at `http://localhost:11434`. Change `ollama.base_url` in your configuration if your service uses a different address.

## 5. Verify installation

Run the offline/unit/integration test suite:

~~~bash
python -m pytest -q
~~~

Record the actual summary from your machine. The repository's test count can change over time; this guide intentionally does not hard-code a pass count.

Run the public API quickstart:

~~~bash
python examples/quickstart.py
~~~

The quickstart creates temporary sample documents, indexes them, performs a query, and reopens the persisted knowledge base. It needs a working Ollama service and the configured models.

For a precomputed walkthrough that does not run new model inference:

~~~bash
python experiments/demo/demo.py
~~~

For a live demo through the engine:

~~~bash
python experiments/demo/demo.py --live
~~~

## 6. Configuration

Start with:

- `configs/default.yaml` for model, chunking, entity-resolution, Leiden, and retrieval defaults.
- `configs/domains/academic.yaml` for the example academic ontology.
- `configs/domains/company.yaml`, `legal.yaml`, and `medical_research.yaml` for other domain-specific schemas.

Use the domain ontology that best matches your documents. Ontology constraints directly affect which extracted relationships can enter the graph.

## 7. Troubleshooting

### Connection refused at localhost:11434

Ensure Ollama is running and that `ollama list` shows the required models.

### High latency or memory pressure

Use the smaller configured model first, avoid running several local models concurrently, and reduce the amount of evidence placed into the answer-generation context. Model size alone does not determine runtime; context length and model warm-up matter too.

### ChromaDB locking or permission errors

Avoid concurrent writers to the same persisted knowledge base. Give separate jobs distinct `kb_id` values and knowledge-base directories.

### Scanned PDFs

The text ingestion path cannot extract text from image-only scans. Run OCR before ingestion.

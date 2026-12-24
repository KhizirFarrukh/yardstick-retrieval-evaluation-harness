# Yardstick: Retrieval Evaluation Harness

Reproducible benchmark comparing BM25, dense, late-interaction and hybrid retrieval across heterogeneous BEIR tasks, with cost/latency/quality curves. Produces a publishable results table instead of a single model.

> **Status: planning.** This repository currently holds the project documentation. There is no code and there are no results yet.

## What it does

Retrieval choices are often made on one benchmark; a repeatable harness shows where each method wins.

| | |
|---|---|
| **Input** | A retriever configuration and a dataset |
| **Output** | quality, latency and cost report |
| **Category** | Information Retrieval |
| **Difficulty** | Advanced |

## Planned work

1. **Common interface**
2. **Retrievers**
3. **Measure**
4. **Significance**
5. **Publish**

The end product: a one-command benchmark and results page.

## Data

Non-medical BEIR tasks such as FiQA, Quora, ArguAna and Webis-Touche.

- <https://github.com/beir-cellar/beir>
- <https://huggingface.co/datasets/BeIR/fiqa>

Data is not stored in this repository. Download it into `data/` (git-ignored) and follow each source's licence and terms.

## Getting started

```bash
git clone <this-repository-url>
cd yardstick-retrieval-evaluation-harness
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
```

Run instructions will be added as the code is written.

**Planned stack:** Python, BEIR, pyserini or bm25s, sentence-transformers, FAISS

## Planned layout

```text
data/        raw and processed data (not committed)
notebooks/   exploration
src/         pipeline, training and evaluation code
tests/       unit tests
reports/     figures and written results
```

## Documentation

- [plan.md](plan.md): how the work will be done
- [info.md](info.md): full project description

# Plan: Yardstick (Retrieval Evaluation Harness)

## Objective

**Given:** A retriever configuration and a dataset.

**Produce:** quality, latency and cost report.

## Success criteria

- The targets under Evaluation below are met, or the shortfall is explained.
- A working deliverable: a one-command benchmark and results page.
- Another person can reproduce the results from a clean clone.

## Phases

### Phase 0: Setup and data

- Create the environment and pin dependencies.
- Obtain the data from the sources in [info.md](info.md), read the licence terms and record versions.
- Note the known issues before modelling: Non-medical BEIR tasks such as FiQA, Quora, ArguAna and Webis-Touche.
- Fix the evaluation split and random seeds before training anything.

### Phase 1: Common interface

Index, search and score behind one API.

### Phase 2: Retrievers

BM25, dense, late interaction and hybrid.

### Phase 3: Measure

Quality, index size, build time and query latency.

### Phase 4: Significance

Paired tests across queries.

### Phase 5: Publish

Auto-generated results tables and plots.

### Phase 6: Package and write up

- Build the deliverable: a one-command benchmark and results page.
- Add tests for data processing and evaluation code.
- Write up results, failure cases and limitations, and update the README with run instructions.

## Models to compare

BM25, bi-encoder, ColBERT, hybrid, reranked hybrid.

Start with the simplest option and keep each added piece of complexity only if it measurably helps.

## Evaluation

NDCG@10, Recall@100, latency and memory per method and task.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Unfair hardware comparisons | Record the environment and run all on one machine |
| Reporting only wins | Publish every cell |

## Tools

Python, BEIR, pyserini or bm25s, sentence-transformers, FAISS

## Progress

- [ ] Phase 0: Setup and data
- [ ] Phase 1: Common interface
- [ ] Phase 2: Retrievers
- [ ] Phase 3: Measure
- [ ] Phase 4: Significance
- [ ] Phase 5: Publish
- [ ] Phase 6: Package and write up

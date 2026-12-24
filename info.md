# Retrieval Evaluation Harness

**Project name:** Yardstick
**Category:** Information Retrieval
**Difficulty:** Advanced

## Overview

Reproducible benchmark comparing BM25, dense, late-interaction and hybrid retrieval across heterogeneous BEIR tasks, with cost/latency/quality curves. Produces a publishable results table instead of a single model.

## Motivation

Retrieval choices are often made on one benchmark; a repeatable harness shows where each method wins.

## Problem definition

- **Input:** A retriever configuration and a dataset
- **Output:** quality, latency and cost report

## Data

Non-medical BEIR tasks such as FiQA, Quora, ArguAna and Webis-Touche.

- <https://github.com/beir-cellar/beir>
- <https://huggingface.co/datasets/BeIR/fiqa>

## Approach

- **Common interface:** Index, search and score behind one API.
- **Retrievers:** BM25, dense, late interaction and hybrid.
- **Measure:** Quality, index size, build time and query latency.
- **Significance:** Paired tests across queries.
- **Publish:** Auto-generated results tables and plots.

**Models compared:** BM25, bi-encoder, ColBERT, hybrid, reranked hybrid.

## How success is measured

NDCG@10, Recall@100, latency and memory per method and task.

## Challenges

- Unfair hardware comparisons.
- Reporting only wins.

## Deliverable

A one-command benchmark and results page.

## Technology

Python, BEIR, pyserini or bm25s, sentence-transformers, FAISS

## Possible extensions

- Plug-in support for new retrievers.

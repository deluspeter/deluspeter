<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img alt="deluspeter — long-context attention, RAG retrieval, and agent memory systems" src="assets/hero-dark.svg" width="100%">
</picture>

</div>

<br>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-1A1630?style=for-the-badge&logo=python&logoColor=E4C58A">
  <img alt="RoPE" src="https://img.shields.io/badge/RoPE-8A6420?style=for-the-badge">
  <img alt="Long context" src="https://img.shields.io/badge/Long--Context-2A2150?style=for-the-badge">
  <img alt="RAG" src="https://img.shields.io/badge/RAG-5C4A96?style=for-the-badge">
  <img alt="Agent memory" src="https://img.shields.io/badge/Agent%20Memory-3D3424?style=for-the-badge">
  <a href="https://deluspeter.github.io"><img alt="Blog" src="https://img.shields.io/badge/Blog-2A2150?style=for-the-badge&logo=rss&logoColor=E4C58A"></a>
</p>

## About

Independent notes and small tools around long-context attention, retrieval-augmented generation, and agent memory.

The repositories below are tested Python libraries and CLIs. Their example output comes from tiny self-contained inputs or from the formulas in the code. They do not publish model benchmark scores.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/focus-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/focus-light.svg">
  <img alt="Focus areas: long-context attention, RAG retrieval, and agent memory" src="assets/focus-dark.svg" width="100%">
</picture>

## Featured Repositories

| Repository | What it does |
| --- | --- |
| [hybrid-rag-eval](https://github.com/deluspeter/hybrid-rag-eval) | Scores passages with BM25 and dense cosine similarity, fuses the rankings with reciprocal rank fusion, and reports MRR, Recall@k, and nDCG@k. |
| [rope-context-calc](https://github.com/deluspeter/rope-context-calc) | Computes RoPE inverse frequencies and wavelengths, applies Linear PI, NTK-aware, and YaRN scaling, and estimates sliding-window KV memory savings. |
| [chunk-overlap-lab](https://github.com/deluspeter/chunk-overlap-lab) | Compares fixed-word, sentence-aware, and markdown-heading chunking by length, overlap overhead, mid-sentence splits, and packing efficiency. |
| [agent-memory-eval](https://github.com/deluspeter/agent-memory-eval) | Benchmarks episodic and semantic agent memory retrieval with temporal decay, contradiction resolution, recall@k, and context-window packing. |
| [agent-context-compressor](https://github.com/deluspeter/agent-context-compressor) | Compares truncation and extractive summarization policies for agent conversation history under a token budget and measures key-fact retention. |

## Stack

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="pytest" src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white">
  <img alt="RAG" src="https://img.shields.io/badge/RAG-5C4A96?style=flat-square">
  <img alt="RoPE" src="https://img.shields.io/badge/RoPE-8A6420?style=flat-square">
  <img alt="MIT" src="https://img.shields.io/badge/License-MIT-2A2150?style=flat-square">
</p>

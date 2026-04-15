# Endee AI Project

This repository is an AI project built on the Endee vector database technology. It demonstrates how to use Endee as the core retrieval layer for AI applications such as RAG, semantic search, hybrid search, recommendation, and agent memory.

## Project Overview

Endee provides the vector database engine, while this repo is structured to support AI workloads that need:

- dense vector retrieval for embedding-based search
- sparse and hybrid retrieval for better relevance
- metadata filtering for application-aware queries
- backup and operational workflows for production-ready deployment
- local and Docker-based runtime support

## What this project enables

- **AI-powered search** over documents, knowledge bases, or product catalogs
- **RAG pipelines** for question answering and assistant applications
- **Memory/retrieval stores** for AI agents and chatbots
- **Filtered similarity search** using metadata and structured payloads
- **Hybrid retrieval** combining semantic and term-level signals

## Getting Started

This repo contains the Endee core server and supporting docs for launching a local AI retrieval project.

Quick start:

```bash
chmod +x ./install.sh ./run.sh
./install.sh --release --avx2
./run.sh
```

By default, the server listens on port `8080`.

## Why use Endee for AI projects

- Endee is designed specifically for vector and semantic search workloads.
- It supports filtering and hybrid retrieval alongside dense vectors.
- It is implemented in C++ for high performance on modern CPUs.
- It includes documented operational features like backups and logging.

## Core Features

- Vector search for embeddings and AI retrieval
- Hybrid search with sparse vector support
- Payload filtering for metadata-aware queries
- Backup and restore workflows
- Docker-ready deployment options
- CPU-optimized builds for AVX2, AVX512, NEON, and SVE2

## How to Use

1. Build and run the server with `install.sh` and `run.sh`
2. Use the HTTP API to create indexes and ingest embeddings
3. Query with vectors and metadata filters for AI retrieval
4. Extend the repo with custom features or connectors for your app

## Relevant Docs

- [Getting Started](./docs/getting-started.md)
- [Filtering](./docs/filter.md)
- [Sparse Retrieval](./docs/sparse.md)
- [Backups](./docs/backup-system.md)
- [Logging](./docs/logs.md)

## AI Project Ideas

- Vector search engine for a documentation portal
- RAG-powered QA assistant for internal knowledge
- Conversational AI agent memory store
- Similarity-based recommendation system

## Contributing

Contributions are welcome. Suggested improvements include:

- adding examples for AI workflows
- improving documentation for embedding ingestion
- building client integrations for common AI libraries
- expanding hybrid retrieval support

## License

This project uses the [Apache License 2.0](./LICENSE).

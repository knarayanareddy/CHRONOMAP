# CHRONOMAP

**Design specification for a local-first, self-building knowledge graph of everything you touch on your computer.**

> **Status: design-only.** This repository currently contains a single engineering design document. No ChronoMap source code, tests, or build system are committed yet.

## What ChronoMap is planned to do

ChronoMap watches local digital artifacts (Markdown notes, PDFs, browser history/bookmarks, email archives, source code, ebook highlights, and calendar files), extracts entities/concepts/relations with local NLP models, and builds a personal knowledge graph in SQLite plus a vector index.

Key planned capabilities:

- **Passive ingestion** with a filesystem watch daemon for incremental updates.
- **Local extraction pipeline** using spaCy, KeyBERT, SentenceTransformers, BERTopic, and dependency parsing.
- **Temporal knowledge graph** where every node and edge records birth time and provenance.
- **Time-travel and insights** such as blind spots, knowledge islands, obsessions, and forgotten ideas.
- **Local API and graph UI** using FastAPI and a Svelte force-directed visualization.

## Documents

| File | Contents |
|---|---|
| [`ChronoMapdesigndoc.md`](ChronoMapdesigndoc.md) | Full engineering design: vision, architecture, module breakdown, schemas, API specs, directory structure, configuration, NLP/graph/temporal/insight details, privacy model, testing, build/install, milestones, and open questions. |

## Intended usage (from the design)

The design document defines a Python package (`chronomap`) with a FastAPI API (`uvicorn chronomap.api.server:app --host 127.0.0.1 --port 7331`) and a Svelte UI.

- API endpoints are documented for graph, search, temporal, insight, document, and settings operations.
- Configuration uses a TOML file with local paths and model settings.
- The design's Makefile targets include `install`, `install-ui`, `dev`, `build-ui`, `test`, `lint`, and `init` — these are **planned**, not present in this repository today.

## Privacy and security notes

- **Local-first by design:** all ingestion, NLP inference, storage, and rendering are meant to run on the user's machine. No graph data, documents, or embeddings should be sent to cloud services, and no API keys are required by the design.
- **Sensitive corpus:** the graph can contain personal notes, email, browser history, calendar data, and source code. Keep the database, vector index, logs, and config private; restrict filesystem permissions and never commit user data.
- **Local API exposure:** bind the API and UI to loopback (`127.0.0.1`) by default. Treat any network exposure as a security change requiring authentication and transport protection.
- **Provenance and deletion:** preserve source/provenance links and provide a way to remove a document and its derived nodes/edges; otherwise deleted private data can remain in backups or indexes.
- **Untrusted input:** parsers and model loaders must treat ingested files as untrusted, bound file sizes, and avoid executing macros or embedded scripts.

## Next steps

1. Implement the package layout and ingestion/extraction modules from the design.
2. Add unit and integration tests for ingestors, graph merging, blind-spot detection, temporal queries, and API routes.
3. Add a build/CI workflow with lint, typecheck, tests, and a sample-data smoke test.
4. Validate performance targets and packaging on supported platforms.

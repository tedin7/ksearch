---
name: ksearch
description: Build, run, and query ksearch (Markdown full-text search server, /api/search, /api/stats, /api/sections, and /graph CLI/HTTP exporter) in Blood.
---

# ksearch

Fast full-text Markdown search engine and interactive frontmatter knowledge-graph HTTP server written in Blood.

Install:
```sh
git clone https://github.com/tedin7/ksearch.git && cd ksearch && blood build --release
```

Verify:
```sh
blood test && blood build --release
```

## When to use
- Indexing a folder of Markdown files into a fast inverted index with UTF-8 tokenization and snippet extraction.
- Querying `/api/search`, `/api/stats`, `/api/sections`, or `/api/graph`.
- Generating standalone HTML/JSON knowledge graphs via `ksearch graph --knowledge-dir <dir> --out graph.html`.

## Key rules
- Keep `is_safe_static_rel` path-traversal checks intact on all static routes.
- Verify edits with `blood test && blood build --release`.


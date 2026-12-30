# ksearch

[![BloodPkg](https://bloodpkg.org/badge/tedin7/ksearch.svg)](https://bloodpkg.org/pkg/tedin7/ksearch/)

Fast full-text Markdown search engine and interactive knowledge-graph HTTP server written in [Blood](https://github.com/anomalyco/blood).

This is an independent project, written with AI assistance.

## What it does

- Indexes directories of Markdown files with UTF-8 tokenization, inverted index scoring, snippet extraction, and section filtering.
- Serves a lightweight HTTP search UI and JSON API (`/api/search`, `/api/stats`, `/api/sections`, `/graph`).
- Builds interactive HTML/JSON knowledge graphs from Markdown frontmatter links and tags (`--graph` CLI mode or HTTP endpoint).
- Blocks path traversal on static assets and excludes private/archived directories by default.

## Configuration

| Environment variable | Default | Description |
|---|---|---|
| `KNOWLEDGE_DIR` | `/knowledge` | Root folder of Markdown documents |
| `INDEX_DIR` | `/data/index` | Optional index directory |
| `APP_DIR` | `.` | Base directory for static assets |
| `HOST` | `0.0.0.0` | Bind IPv4 address |
| `PORT` | `3042` | Listen port |
| `WORKERS` | `64` | Worker concurrency (1–256) |

## Build & Test

```sh
blood test
blood build --release
```

## License

MIT

<p align="center">
  <a href="https://tedin7.github.io/ksearch/">
    <img src="site/headline.png" alt="ksearch" width="838">
  </a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/ksearch/"><strong>Website</strong></a> ·
  <a href="#install">Install</a> ·
  <a href="skills/ksearch/SKILL.md">Agent Skill</a> ·
  <a href="JOIN.md">Join</a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="llms.txt">llms.txt</a>
</p>

# ksearch

Fast full-text Markdown search engine and interactive knowledge-graph HTTP server written in [Blood](https://github.com/anomalyco/blood).

<p align="center">
  <a href="https://tedin7.github.io/ksearch/">
    <picture>
      <source srcset="site/demo.webp" type="image/webp">
      <img src="site/headline.png" width="800" alt="ksearch live demo preview">
    </picture>
  </a>
</p>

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

---

## Agent Skill

Give your coding agent exact knowledge of `ksearch`:

```sh
npx skills add tedin7/ksearch
```

## Help build it

Pick an open issue at [https://github.com/tedin7/ksearch/issues](https://github.com/tedin7/ksearch/issues) or read [JOIN.md](JOIN.md), then send your agent:

> Clone `https://github.com/tedin7/ksearch`, install the skill (`npx skills add tedin7/ksearch`), read `AGENTS.md`, pick an open `good first issue`, implement the smallest tested fix (`blood test && blood build --release`), and open a PR summary.

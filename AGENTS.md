# AGENTS.md — ksearch

## Purpose
Fast full-text Markdown search engine and interactive frontmatter knowledge-graph HTTP server written in Blood.

## Commands
- Install / setup: `git clone https://github.com/tedin7/ksearch.git && cd ksearch && blood build --release`
- Verify: `blood test && blood build --release`

## Rules for Coding Agents
- Read `README.md`, `CONTRIBUTING.md`, and `skills/ksearch/SKILL.md` before editing.
- Make minimal, surgical changes; do not refactor unrelated code.
- Preserve safety constraints (bounds checks, privacy headers, `caps: []` where declared).
- Run `blood test && blood build --release` after edits and report exact pass/fail results.
- Never commit secrets, credentials, or local machine paths.

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this workspace is

This is the working directory for the `last30days` Claude Code skill — a multi-source research engine that searches Reddit, X, YouTube, TikTok, Hacker News, Polymarket, GitHub, and the web in parallel, scores results by real engagement, and synthesizes them into a single brief.

The installed skill lives at `.claude/skills/last30days/`. The canonical source-of-truth spec for skill behavior is `skills/last30days/SKILL.md`.

## Commands

Run the engine directly (from the repo root inside the skill folder):
```bash
python3 skills/last30days/scripts/last30days.py "test query" --emit=compact
```

Deploy after edits:
```bash
bash skills/last30days/scripts/sync.sh
```

Run the full test suite (Python 3.12+, requires `uv` or `pip install pytest`):
```bash
cd .claude/skills/last30days && python -m pytest
```

Run a single test file:
```bash
python -m pytest tests/test_pipeline_v3.py -q
```

Build the distributable `.skill` file for claude.ai upload:
```bash
bash skills/last30days/scripts/build-skill.sh
```

## Architecture

The pipeline runs in this order: **plan → retrieve → normalize → fuse → rerank → cluster → render**.

| Layer | File | Role |
|-------|------|------|
| Entry point | `scripts/last30days.py` | CLI arg parsing, orchestrates the pipeline |
| Planning | `lib/planner.py` | Resolves topic → handles/subreddits/hashtags before any API call |
| Retrieval | `lib/pipeline.py` | Fans out parallel fetches across all sources |
| Source adapters | `lib/*.py` (reddit, reddit_public, bird_x, youtube_yt, tiktok, hackernews, polymarket, github, bluesky, instagram, threads, pinterest, perplexity, truthsocial, xiaohongshu_api…) | One module per platform |
| Normalization | `lib/normalize.py` | Flattens all source results into a common schema (`lib/schema.py`) |
| Fusion + scoring | `lib/fusion.py`, `lib/rerank.py`, `lib/relevance.py`, `lib/signals.py` | Engagement scoring, fun/humor scoring, dedup |
| Clustering | `lib/cluster.py` | Merges same-story results across sources |
| Rendering | `lib/render.py`, `lib/html_render.py` | Markdown output, shareable HTML brief |
| Competitor mode | `lib/competitors.py`, `lib/fanout.py` | Multi-entity parallel pipelines for "A vs B" queries |
| X search | `lib/bird_x.py` + `lib/vendor/bird-search/` | Vendored Node.js client using browser cookies |

Key invariant: `lib/__init__.py` must stay as a bare package marker (comment only, no eager imports) or the pipeline breaks on import.

## Environment variables (optional keys)

| Var | Unlocks |
|-----|---------|
| `SCRAPCREATORS_API_KEY` | TikTok, Instagram, Threads, Pinterest, YouTube comments |
| `OPENROUTER_API_KEY` | Perplexity Sonar grounded web search |
| `BRAVE_API_KEY` | Brave web search fallback |
| X browser session (cookie) | X/Twitter via bird-search |

Reddit, HN, Polymarket, and GitHub work with zero config.

## Beta channel

Experimental changes are tested on `mvanhorn/last30days-skill-private`, which installs as a parallel `/last30days-beta` command. Changes only ship to the public repo after a review PR.

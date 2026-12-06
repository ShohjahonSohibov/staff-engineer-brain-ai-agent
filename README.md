# Staff Engineer Brain

A small, tool-neutral knowledge workflow for engineering teams using AI coding agents.

It turns source material, design reviews, incidents, and decisions into a persistent Markdown wiki with deterministic health checks and a graphable link structure.

## Workflows

- `learn` — distill a source into claims, evidence, conflicts, and reusable concepts.
- `review` — challenge a design against load, failure modes, boundaries, operability, security, and cost.
- `lint` — find broken links, orphan pages, stale summaries, and missing evidence.
- `graph` — emit a Mermaid-friendly node/edge view of the wiki.

Everything is generic. Add your own project profile; never commit private incidents, credentials, customer data, or production logs.

See [ARCHITECTURE.md](ARCHITECTURE.md) for the full component and ingest flow.

## Layout

```text
wiki/
  index.md
  sources/
  concepts/
  decisions/
  incidents/
skills/
  learn.md
  review.md
  lint.md
templates/
  decision.md
  incident.md
```

MIT licensed. No private source material is included.

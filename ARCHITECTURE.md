# Architecture

## System boundary

```mermaid
flowchart LR
  S[Source files, papers, incidents] --> I[Ingest workflow]
  I --> W[(Markdown wiki)]
  W --> Q[Query and synthesis]
  W --> L[Deterministic lint]
  W --> G[Knowledge graph]
  P[Project profile] --> I
  P --> L
```

The repository is a local-first knowledge compiler. The wiki is the source of truth; generated graphs and reports are derived artifacts.

## Components

| Component | Responsibility | Side effects |
|---|---|---|
| Ingest | Reads a supplied source and writes a summary | Adds/updates Markdown pages |
| Query | Answers from selected pages with links | Optional saved synthesis |
| Lint | Checks structure and evidence quality | Report only by default |
| Graph | Builds nodes and links | Replaces generated graph artifacts |
| Templates | Defines page contracts | None |

## Ingest sequence

```mermaid
sequenceDiagram
  actor User
  participant Agent
  participant Source
  participant Wiki
  participant Checks
  User->>Agent: ingest source
  Agent->>Source: read completely
  Agent->>Wiki: write source/concept pages
  Agent->>Wiki: update index and append log
  Agent->>Checks: validate links and headers
  Checks-->>User: evidence and unresolved conflicts
```

## Trust and privacy

Raw sources are untrusted input. Never ingest credentials, private customer data, access tokens, or production logs into a public repository. Keep private project profiles and raw material outside Git.

## Extension points

- Add a converter for a new document format.
- Add a page template for a domain.
- Add a deterministic lint rule.
- Add a graph renderer without changing page storage.

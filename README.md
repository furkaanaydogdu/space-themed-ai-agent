# Discover the Cosmos

A space-themed AI agent. You ask a question in plain language; the agent looks at the right source (a searchable archive of astronomy pictures, near-Earth asteroids this week, or the position of the International Space Station) and answers with a short text and a picture or drawing.

**Status:** under construction. See [`docs/progress.md`](docs/progress.md).

This is the application repository (web page and API). Two companion repositories:

- `space-mcp-server`: the MCP server that gives the agent its tools.
- `space-index`: builds the search index (private).

## What this project demonstrates

- **Retrieval-augmented generation (RAG):** a two-year astronomy picture archive, cleaned, chunked by sentence and embedded (`multi-qa-MiniLM-L6-cos-v1`, FAISS via LlamaIndex).
- **Tool calling over MCP:** a separate MCP server (streamable HTTP, private network link) offering archive search, near-Earth asteroids and ISS position.
- **A bounded agent loop:** LangGraph skeleton with plain-Python nodes. The model decides tool calls and writes the text; code copies and validates every fact it shows.
- **Production habits:** three repos and two services on Cloud Run behind IAP, CI with secret scanning, AI pull-request review with keyless login, decision records (ADRs) for every real choice.

## Architecture at a glance

```mermaid
flowchart LR
  U[Browser] --> A[App: React + Python API<br/>LangGraph agent]
  A --> L[Claude API]
  A -->|private link| M[MCP server]
  M --> I[(FAISS index)]
  M --> N[NASA NeoWs]
  M --> S[ISS position API]
  B[Index builder<br/>private repo] -->|versioned release| I
```

## Status

- Built: index pipeline (fetch, cleaning, sentence chunking; 400+ tests), CI and PR review in all repos.
- In progress: embeddings and the search index.
- Next: MCP tools, agent, web interface, evals.

## How this is built: AI-assisted development

AI tools are used at every stage, with a human in charge of each decision and each line that ships.

- **Planning and design:** product documents, screen specs, architecture and ADRs were worked out in conversation with Claude, then reviewed and decided by me.
- **Code:** written by Claude Code (in VS Code) from a short step brief, plan first and in small stages. I approve each plan, read every diff, run the checks, and commit and push myself.
- **Shared rules:** each repo has an `AGENTS.md` with commands, code rules and hygiene rules that the coding agent follows.
- **Review:** every pull request is reviewed by Claude in GitHub Actions against that step's brief (keyless login, spend-limited). Merging requires every review comment to be resolved.
- **Corrections log:** each repo keeps `docs/ai-corrections-log.md`, which records where the AI got something wrong, how it was caught and what rule was added so it doesn't happen again. The index pipeline alone has 17 entries so far.

### Examples from the corrections log

Shortened from the private index repository's log. Two were caught by me in design review, and two by the coding agent checking its own work before reporting.

**Caught in design review**

- **Fixing the symptom, not the cause.** The AI proposed capping single-day "gap" requests at 60, so that paging which stopped too early couldn't trigger hundreds of extra calls. But the real fault was paging stopping quietly without an error. *Fix:* paging now fails loudly where the fault appears, and no cap is needed. *Lesson:* fail where the fault appears, not in a later step.

- **A setting defended without checking its edges.** The AI defended an "N years back" window as just as strict as the alternative. No value of N lands on the archive's first entry (1995-06-16): 31 years stops short and 32 runs past the start. *Fix:* an explicit, inclusive start date. *Lesson:* test every setting at its edge values before defending it.

**Caught by the agent's self-review**

- **Tests that could not fail (recurring).** Some assertions could pass for the wrong reason. One check for a removed field also matched inside a longer field name. Another was literally `assert ... or True`. The first slip came back a step after it had been fixed. *Fix:* unique strings in absence checks, asserted exit codes, and test configuration injected instead of read from the committed file. *Lesson:* an assert that cannot fail is a bug, and a test of an absence must prove the failing path ran.

- **An ADR alternative that was never discussed.** The AI filled an ADR's "Alternatives considered" section with plausible options, and one of them had never been considered. *Fix:* it was replaced with the option that was actually rejected. *Lesson:* a decision record must reflect the real decision, not a better-looking one.

Lessons that proved general, like failing where the fault appears and writing tests that can fail, became rules in the repo's `AGENTS.md`, so the coding agent follows them from then on.

## Documentation

Start with [`docs/README.md`](docs/README.md): architecture overview, decision records, screen specifications.

## Prerequisites

- [uv](https://docs.astral.sh/uv/) (installs Python 3.13 and the backend packages)
- [Node.js](https://nodejs.org/) 20.19+ or 22.12+ (for the frontend)

## Run the checks locally

Backend (from `backend/`):

```
uv sync
uv run ruff check .
uv run ruff format --check .
uv run mypy
uv run pytest
```

Frontend (from `frontend/`):

```
npm ci
npm run lint
npm run typecheck
npm run format:check
npm test
npm run build
```

## Configuration

Copy `.env.example` to `.env`. It currently has no variables.

## Licence and credits

To be added before release.

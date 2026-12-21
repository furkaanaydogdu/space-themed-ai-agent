# Index repo: C4 component view (level 3)

Part of the [main architecture document](../space-agent-architecture.md). Decision records: [ADR 0001](adr/0001-private-index-repo-with-manifest-and-release.md), [ADR 0002](adr/0002-multi-qa-minilm-embedding-model.md), [ADR 0003](adr/0003-chunk-only-long-entries.md), [ADR 0004](adr/0004-archive-source-nasa-science-endpoint.md), [ADR 0005](adr/0005-builder-fetch-rules-and-defences.md), [ADR 0006](adr/0006-strict-paging-start-date-and-snapshot-cache.md), [ADR 0007](adr/0007-entries-cleaning-defences-and-config-file.md), [ADR 0008](adr/0008-whole-sentence-chunks-and-token-counting.md).

```mermaid
flowchart LR
    nasa[(NASA Science<br/>APOD endpoint, no key)]
    subgraph repo["Index repo (private, GitHub Actions)"]
        trig["Triggers<br/>manual, monthly, pipeline push"]
        build["Build script<br/>fetch, keep images, chunk, embed"]
        out[/"Output folder<br/>index + manifest"/]
        validate["Validate script<br/>reads output folder only"]
        publish["Publish step<br/>gh release create index-date"]
    end
    rel[("Private release<br/>index-date")]
    mcp["MCP repo image build<br/>(pinned by tag)"]

    trig --> build
    nasa --> build
    build --> out
    out --> validate
    validate -- "exit 0 only" --> publish
    publish --> rel
    rel -. "downloaded at image build" .-> mcp
```

Notes:
- Build and validate share no code on purpose.
- Every run rebuilds the whole window, from a start date passed in (or calculated by the workflow) to today (ADR 0006); the build fails loudly on unexpected source data, including paging that ends before the start date or repeats a date.
- The release is private and is read only by the MCP repo's image build.

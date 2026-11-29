# forge-mcp architecture

[![Tree-sitter parses a workspace into a local index. A source symbol leads to callers and exact source ranges, which join ranked hits in a budgeted context response.](assets/architecture.png)](assets/architecture.svg)

Tree-sitter supplies file and symbol structure. SQLite FTS5, graph edges, and vector scoring stay local by default. The MCP tool layer returns evidence and freshness over stdio or HTTP.

```mermaid
flowchart TD
    W[workspace_open] -->|snapshot files| P[Tree-sitter parser]
    P -->|text and symbol facts| I[(SQLite FTS5 and reference graph)]
    I -->|rank with RRF| Q[code_search]
    I -->|resolve| S[Source symbol]
    S -->|graph_query callers| C1[Direct call site]
    S -->|symbol_references| C2[Other reference sites]
    C1 --> R[Source ranges]
    C2 --> R
    Q --> B[context_build]
    R -->|deduplicate and budget| B
```

`src/parser.rs` extracts syntax and references. `src/store.rs` persists the snapshot and serves freshness checks. `src/search.rs` fuses BM25, AST matches, and vector ranking with Reciprocal Rank Fusion. `src/graph.rs` follows the relationship graph. Context expansion uses ranked hits and nearby references to select source ranges within the budget.

Evidence carries snapshot ID, file path, line and byte spans, and a content hash. Configure an allowlisted root before opening a workspace. Treat the local database as source-bearing data.

- [Parser](../src/parser.rs)
- [Search and context builder](../src/search.rs)
- [Graph traversal](../src/graph.rs)
- [HTTP and index security](../README.md#security)
- [First-use fixture](examples.md)

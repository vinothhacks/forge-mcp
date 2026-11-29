# Find a source symbol in a disposable workspace

[![Open a disposable fixture over stdio. Use the workspace ID from workspace_open to search for academy_fixture_hello and inspect the fixture.py evidence.](assets/workflow.png)](assets/workflow.svg)

Create `fixture.py` in a fresh directory:

```python
def academy_fixture_hello():
    return "hello"
```

Run `forge-mcp --transport stdio --allow-root <fixture-directory> --db-path <new-db-path>` from the MCP client. Keep the index path outside the root.

| Step | Input | Check |
| --- | --- | --- |
| Initialize | `initialize` protocol `2024-11-05`, then `notifications/initialized` and `tools/list` | Server name `forge-mcp` and 11 tools |
| Index | `workspace_open` with `path` set to the fixture directory | Read `results[0].workspace_id` |
| Search | `code_search` with that `workspace_id` and query `academy_fixture_hello` | The hit names `fixture.py` and carries source evidence |

Read the evidence alongside `snapshot_id` and `freshness`. The simple fixture checks search and source ranges. A real workspace with a caller also supports `graph_query` on the resolved symbol.

### HTTP check

Start on `127.0.0.1` with a throwaway `FORGE_AUTH_TOKEN` set in the server environment.
`POST /mcp` with an `initialize` request returns 401 without a token and 200 with
`Authorization: Bearer <token>`. The unreleased build also refuses off-loopback binds with a missing
or blank token. The published v0.1.0 binary requires you to set the token yourself before binding off-loopback.

[Client setup](../README.md#connect-your-coding-agent) · [Search verification](verification/README.md)

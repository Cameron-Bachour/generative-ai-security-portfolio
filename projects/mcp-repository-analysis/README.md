# MCP Tool Integration & Repository Analysis

[Back to portfolio](../../README.md)

## Objective

Build an agent that can answer basic questions about a local repository using defined tools. The project combined a custom Python repository analyzer with a Git MCP server.

## Architecture and contribution

I implemented a FastMCP server and connected it and a Git MCP server to a Gemini agent through LangChain's MCP adapter. The agent loaded tools from both servers, which communicated with the client over standard input and output.

```mermaid
flowchart LR
    A["User question"] --> B["Gemini agent"]
    B <--> C["LangChain MCP adapter"]
    C <--> D["Custom FastMCP analyzer"]
    C <--> E["Git MCP server"]
    D --> F["Local repository files"]
    E --> G["Local Git repository"]
```

The custom server exposes three operations:

| Operation | Implemented behavior |
| --- | --- |
| File counts | Count regular files by lowercase extension, including a category for files without extensions. |
| Source line counts | Count physical lines in recognized source types, including blanks and comments. |
| TODO search | Return relative paths and one-based line numbers for case-insensitive text matches in recognized source types. |

The analyzer skips several common dependency and cache directories and skips symbolic-link entries during traversal. It uses a text match for TODO markers, so strings and docstrings can appear in the results.

## Methodology and results

The integration separates model orchestration from deterministic file analysis. In a fictional fixture with a three-line Python file containing one TODO on line 2 and a Markdown README, the expected results are one file of each extension, three source lines, and one TODO location. Those are illustrative expectations derived from the implemented rules. The fixture was created for this write-up.

## Security considerations and lessons

The custom analyzer accepts a directory argument. Directory exclusions and a suggested working directory provide useful defaults. Access control requires an enforced root and process permissions. Read-only tools can still expose repository structure or sensitive filenames, and the Git server's available tools need a separate permission review.

## Proposed improvements

Constrain resolved paths to an allowlisted repository root, expose only required Git operations, and bound file counts and response sizes. Add fixture tests for path boundaries, filtering, and predictable outputs before considering a shared demo.

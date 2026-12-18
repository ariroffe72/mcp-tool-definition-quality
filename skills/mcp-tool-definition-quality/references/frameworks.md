# Applying the checklist in real frameworks

Most MCP servers don't hand-write tool JSON. A framework or SDK builds it from code: function names, docstrings, type hints, schema libraries, struct tags. TDQS scores the **definition the server sends** in its `tools/list` response, not the source code. So:

1. **Edit the source the definition is generated from,** in that framework's own idioms. Don't hand-write or patch generated JSON unless the framework offers an explicit override and the project already uses it.
2. **Check what the server actually sends.** Generators can quietly drop descriptions or produce weak schemas. Read `tools/list` before judging a tool.

The framework sections below were checked against each project's docs in December 2026. SDKs change, so if the installed version behaves differently, trust what the server emits and the framework's current docs over this file.

## Seeing what any server sends

The MCP Inspector works for any language. It needs Node.js.

```sh
# Print the tools/list output and exit
npx @modelcontextprotocol/inspector --cli <command that starts your server> --method tools/list

# Interactive web UI
npx @modelcontextprotocol/inspector <command that starts your server>
```

For example, `--cli uv run server.py --method tools/list` or `--cli node build/index.js --method tools/list`. For a remote server, use `--server-url <url> --transport http`.

## Where each part of a definition usually comes from

| Definition field | Usual source in code | Common failure |
|---|---|---|
| `name` | function or handler name, or an explicit name argument | names drift between `snake_case` and `camelCase` across files |
| `title` | an explicit title argument; some frameworks derive one from the name | a title that only restates the name adds nothing |
| `description` | docstring, doc comment, or an explicit description argument | none set, so the description is empty: TDQS 1.0 |
| parameter descriptions | `Field(description=...)`, `.describe()`, struct tags, doc attributes | plain type hints give types only, so 0% coverage |
| `enum` | `Literal[...]`, `Enum`, `z.enum(...)`, custom schema | free-form strings for a closed set of values |
| `annotations` | an explicit annotations argument | not set, so clients fall back to the spec's defaults, which assume a tool may be destructive and reach external systems |
| `outputSchema` | the return type, or an explicit output schema | `dict`, `any`, or untyped returns give no schema or a bare object |

A note on that last row: several frameworks wrap scalar and list returns as `{"result": ...}`. That's valid, but it gives the output schema one undescribed field. A typed model with described fields serves the agent better.

## FastMCP (Python, `fastmcp` package)

Checked against the gofastmcp.com docs, which cover 4.x.

```python
from typing import Annotated, Literal
from pydantic import BaseModel, Field
from mcp.types import ToolAnnotations
from fastmcp import FastMCP

mcp = FastMCP("Shop")

class OrderSummary(BaseModel):
    order_id: str = Field(description="Order ID, e.g. ord_123.")
    status: Literal["open", "shipped", "cancelled"] = Field(description="Current order status.")

@mcp.tool(
    title="Search orders",
    annotations=ToolAnnotations(readOnlyHint=True, openWorldHint=False),
)
def search_orders(
    customer_id: Annotated[str, Field(description="Customer ID, e.g. cus_123.")],
    status: Annotated[Literal["open", "shipped", "cancelled"] | None,
                      Field(description="Only return orders with this status.")] = None,
    limit: Annotated[int, Field(description="Maximum results.", ge=1, le=50)] = 20,
) -> list[OrderSummary]:
    """Finds a customer's orders, newest first, optionally filtered by status.

    To fetch one order by ID, use get_order instead.
    """
```

- **Description:** comes from the docstring. `@mcp.tool(description=...)` replaces it.
- **Parameter descriptions:** `Annotated[T, Field(description=...)]`, or the short form `Annotated[T, "..."]`. Since 3.2.4, an `Args:` section in the docstring also works (Google, NumPy, or Sphinx style). An explicit `Field` takes precedence over the docstring.
- **Enums:** `Literal[...]` or a string `Enum`.
- **Annotations:** `annotations=` takes a `ToolAnnotations` or a plain dict. Field-name spelling depends on the installed `mcp` version, so confirm it in the inspect output.
- **Output schema:** generated from Pydantic models, dataclasses, TypedDicts, and typed collections such as `list[Model]`.
  - A bare `list`, `list[Any]`, or an unannotated return gives no schema.
  - Scalars are wrapped under `"result"`.
  - `@mcp.tool(output_schema={...})` overrides the generated schema.
  - The docs don't confirm that `Field(description=...)` on a return model's fields reaches `outputSchema`. Check it in the inspect output.
- **Hidden parameters:** inject values the agent shouldn't supply with `Depends(...)` rather than leaving them as undocumented inputs.
- **See what clients receive:** `fastmcp inspect server.py --format mcp`, which emits camelCase, standard fields only. `--format fastmcp` shows FastMCP's internal view. In tests, use `async with Client(mcp) as c: await c.list_tools()`.

## Official MCP Python SDK (`mcp` package)

Checked against py.sdk.modelcontextprotocol.io. The current docs use `MCPServer` from `mcp.server`; older code and tutorials use `FastMCP` from `mcp.server.fastmcp` with a similar decorator API.

```python
from typing import Annotated, Literal
from pydantic import BaseModel, Field
from mcp.server import MCPServer
from mcp.types import ToolAnnotations

mcp = MCPServer("Bookshop")

class Book(BaseModel):
    isbn: str = Field(description="ISBN-13.")
    title: str = Field(description="Book title.")

@mcp.tool(
    title="Search the catalog",
    annotations=ToolAnnotations(read_only_hint=True, open_world_hint=False),
)
def search_books(
    query: Annotated[str, Field(description="Title or author to search for.")],
    genre: Literal["fiction", "non-fiction", "poetry"] | None = None,
) -> list[Book]:
    """Search the catalog by title or author. For one book by ISBN, use get_book."""
```

- **Description:** docstring, or `description=`. Name: the function name, or `name=`.
- **Parameter descriptions and constraints:** `Annotated[T, Field(description=..., ge=..., le=...)]`.
- **Annotations:** these docs show snake_case fields (`read_only_hint`, `open_world_hint`), unlike FastMCP's examples.
- **Structured output:** comes from the return annotation.
  - Pydantic models, TypedDict, dataclasses, and `dict[str, ...]` are emitted as-is.
  - Scalars, lists, and unions are wrapped as `{"result": ...}`.
  - `structured_output=False` turns it off.
- **See what clients receive:** `uv run mcp dev server.py` opens the Inspector.

## Official TypeScript SDK (v2)

Checked against ts.sdk.modelcontextprotocol.io/v2. Schemas use Standard Schema, so Zod v4, Valibot, or ArkType all work.

```ts
import * as z from 'zod/v4';

server.registerTool(
  'search_orders',
  {
    title: 'Search orders',
    description: "Finds a customer's orders, newest first. To fetch one order by ID, use get_order.",
    inputSchema: z.object({
      customerId: z.string().describe('Customer ID, e.g. cus_123.'),
      status: z.enum(['open', 'shipped', 'cancelled']).optional().describe('Only return orders with this status.'),
    }),
    outputSchema: z.object({
      orders: z.array(z.object({
        orderId: z.string().describe('Order ID.'),
        status: z.string().describe('Current order status.'),
      })),
    }),
    annotations: { readOnlyHint: true, openWorldHint: false },
  },
  async ({ customerId, status }) => {
    const output = { orders: await findOrders(customerId, status) };
    return { content: [{ type: 'text', text: JSON.stringify(output) }], structuredContent: output };
  }
);
```

- **Parameter descriptions:** `.describe()` on each field. The text becomes the JSON Schema `description`.
- **Output:** `outputSchema` in the config object, and `structuredContent` in the result. The SDK validates the result against the schema.
- **Older code:** v1 used the `@modelcontextprotocol/sdk` package. Its `registerTool` takes similar fields, but check v1's docs.

## Official Go SDK

Only partly checked, against the go-sdk repo docs.

```go
type Input struct {
    CustomerID string `json:"customer_id" jsonschema:"Customer ID, e.g. cus_123"`
}
type Output struct {
    Orders []Order `json:"orders" jsonschema:"Matching orders, newest first"`
}

mcp.AddTool(server, &mcp.Tool{
    Name:        "search_orders",
    Description: "Finds a customer's orders, newest first. To fetch one order by ID, use get_order.",
}, SearchOrders)
```

- **Parameter and output-field descriptions:** `jsonschema:"..."` struct tags.
- **Output schema:** inferred from the handler's output type unless `OutputSchema` is set. Its fields need `jsonschema` tags too.
- **Enums:** shown in the docs only through custom type schemas (`jsonschema.ForOptions`). There's no struct-tag shortcut in the docs.
- **Not checked:** the names of the `Tool` struct's title and annotations fields. Look them up in the package reference (pkg.go.dev) for the installed version.

## Any other language or framework (C#, Java, Kotlin, Rust, Ruby, …)

The SDKs for these follow the same patterns: attributes or annotations, builders, or schema derived from types. This file doesn't give their syntax because it couldn't be checked. Instead:

1. Find how the framework sets each field in the table above, in its current docs or in the existing code.
2. Make the changes in that idiom.
3. Run the Inspector's `tools/list` and check:
   - every tool has a description;
   - every parameter has a description;
   - annotations are present;
   - the output schema has described fields.

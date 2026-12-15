# Organic UI

Organic UI is a convention that lets an MCP server offer an optional interface for its operations, described in plain language. The server lists what the interface contains; the model decides whether to build it and how it looks.

> **Core principle.** The narrative is free; tool names and what each action sends are exact. What is not written, the model decides.

## Quick example

A server with a `place_order` tool returns this inventory:

```text
1x table "products"
    ← search_products(search term from the conversation)
    - one row per product: image, name, price (currency)
    - quantity: filled by the user (min 0, max product stock)

1x button "buy" (enabled when at least one quantity > 0)
    - Buy
    → place_order(products with quantity > 0: id + quantity)
```

`←` is the tool that fills an element and `→` is the tool it triggers. The model calls `search_products`, builds the interface in whatever form its client can render, and calls `place_order` when the user clicks. The interface never executes anything on its own, and everything it does is also possible through conversation alone.

## Read the spec

- [SPEC.md](SPEC.md): the core, covering the principle, inventory format, actions and security
- [bindings/mcp.md](bindings/mcp.md): the MCP binding, covering the `organic_ui` tool, its standard description and the `_meta` flag

## Status

v0.1, December 2026. Still to do:

- [ ] Example MCP server in `examples/mcp-server/` (`place_order`, `search_products` and `organic_ui`)
- [ ] Demo: the same request handled with and without an interface

## License

[MIT](LICENSE)

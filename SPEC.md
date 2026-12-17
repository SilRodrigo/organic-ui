# Organic UI v0.1 specification

Dec 15, 2026 · Rodrigo Silva dos Santos

Spec identifier: `Organic UI v0.1 — github.com/SilRodrigo/organic-ui`

The spec is written in two layers. The core (inventory format, actions, principles) does not depend on any transport and works wherever a model has tools: MCP, function calling, agent-to-agent protocols, a custom app. MCP is the first binding, because it is already the standard for tool discovery.

This document is the core. The MCP binding is in [bindings/mcp.md](bindings/mcp.md).

## Contents

- [Overview](#overview)
- [Inventory format](#inventory-format)
- [Actions](#actions)
- [Scope and security](#scope-and-security)
- [Examples](#examples)

## Overview

Organic UI is a convention that lets an MCP server offer an optional interface for its operations, described in plain language. The server lists what the interface contains; the model decides whether to build it and how it looks.

The server never sends a ready-made layout. It sends an inventory: which elements exist, where their data comes from and which tool each action triggers. The model reads it the way a person reads a book: the author writes "a girl chasing a rabbit" and each reader pictures the scene differently, yet the intent arrives intact.

> **Core principle.** The narrative is free; tool names and what each action sends are exact. What is not written, the model decides.

Because the inventory is natural language rather than a rigid schema, the same inventory produces better interfaces as models improve, with no change to the server.

## Inventory format

An inventory is a shopping list of interface elements. It is a light convention, not a schema: only tool names and arrows must be exact, and everything else is free text the model interprets.

```text
[element] "[id]" ([notes])
    ← data_tool(arguments)
    → action_tool(arguments)
    - free text
```

| Part | Meaning | Example |
| --- | --- | --- |
| element | Any element, in free text. Say how many only when it matters | `table`, `field`, `pie chart`, `small animation area`, `one card per product` |
| `"id"` | Optional name, only when another line refers to this element | `"customer"` |
| `(notes)` | Free-text notes, comma-separated: required, appears after X, depends on Y, style | `(required, appears after customer)` |
| `←` | Data that comes in: the tool that fills this element | `← search_products(search term from the conversation)` |
| `→` | Action that goes out: the tool this element triggers | `→ place_order(customer, address)` |
| `-` | Free text: labels, content, any detail | `- Confirm order` |

Rules:

- A line with no indentation is an element; the indented lines below it belong to it.
- Tool names are written exactly as the server defines them, always as `tool(arguments)`.
- An argument is either the id of another element or a short description of where the value comes from.
- Arrows carry no language, so the same inventory works whatever language the spec, server or user speaks.
- Dependencies and multi-step screens are written as notes, e.g. `(step 2, appears after the cart is confirmed)`. No extra structure is needed.
- Write what is essential; leave the rest to the model.

## Actions

When the user acts on the interface, the interface sends a message back to the model; it never calls the server itself. The model then calls the tool through MCP, as it would in conversation.

The message is the one structured part of the protocol, because it is the only moment something executes:

- `type`: `organic_action`
- `tool`: the exact tool name from the `→` line
- `data`: the values the user filled in, keyed by the arguments in that line
- `confirmed by user`: `yes`

The confirmation flag tells the model the click is the user's confirmation, so it does not ask "are you sure?" again.

The called tool must validate its own input (ids, stock, prices) and never trust what the interface or the model sends. What happens to the interface after the action (it closes, updates or the reply comes as text) is left to the agent and its client.

## Scope and security

### Requirements

- The interface is never the only path. Everything it does must also be possible through conversation alone.
- An inventory only cites tools on its own server. Cross-server references break when the other server is not connected.
- The model decides whether to use an interface, based on what its client can render. No capability negotiation is defined.

### Security

- The inventory comes from the server and is free text, so it can carry hidden instructions. Models treat it as a description of an interface only; it never changes their behaviour.
- Data shown in the interface (product names, for example) is untrusted. It must not be read as instructions when it comes back in an action message.
- Tools validate their own input, as above.

### Out of scope for v0.1

- What happens after an action; left to each agent and client.
- Output format of the interface. The model uses whatever its client renders: HTML, a native component catalog such as A2UI, or plain text.
- Pre-fetching data inside `organic_ui`. The model calls the data tools itself; a later version may add this as an optional extension.

## Examples

### Order with products

```text
table "products"
    ← search_products(search term from the conversation)
    - one row per product: image, name, price (currency)
    - quantity: filled by the user (min 0, max product stock)

button "buy" (enabled when at least one quantity > 0)
    - Buy
    → place_order(products with quantity > 0: id + quantity)
```

### Dependent fields and steps

```text
field "customer" (required)
    ← search_customers(typed name)

field "address" (required, appears after customer)
    ← search_addresses(customer)

button "confirm"
    - Confirm order
    → place_order(customer, address)
```

### Report

```text
pie chart
    ← get_management_report(current month)

button "export"
    - Export
    → export_report(current month)
```

### Free elements: what is not written, the model decides

```text
small animation area
    - girl chasing a rabbit
```

One model drew a flat looping scene with a girl in a red dress. The author had pictured pixel art of Alice chasing the White Rabbit, watch in hand. Both readings are valid. If the style matters, write it:

```text
small animation area (pixel art)
    - Alice chasing the White Rabbit, watch in hand
```

Colours, scenery and pixel size stay free. A client that cannot animate may show a still image or skip the element.

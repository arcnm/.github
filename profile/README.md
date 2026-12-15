# ARCNM

**Know what any part costs — and why.**

Manufacturing cost calculation from CAD and drawings. Send a STEP file and a
drawing; get back the process, the machines, the cycle times and the unit cost
at every lot size — each figure traced to the physics that produced it.

No black box. No guess weighted by a fudge factor. A cost you can defend in
front of the supplier who quoted you twice that.

---

### Built for code and for agents

```bash
curl -X POST https://api.arcnm.io/api/v1/calculations/upload-and-quote \
  -H "X-API-Key: $ARCNM_API_KEY" \
  -F "costing_environment_id=$ARCNM_ENV_ID" \
  -F "part_number=BRACKET-001" \
  -F "cad_file=@./bracket.step;type=application/step" \
  -F "drawing_file=@./bracket.pdf;type=application/pdf" \
  -F "lot_size=50"
```

A public OpenAPI spec, [signed webhooks](https://arcnm.io/docs/webhooks) when a
calculation finishes, and an MCP server so Claude, ChatGPT, GitHub Copilot,
Cursor or your own agent can quote a part, rank its cost drivers and read the
process plan as typed tools.

```json
{ "mcpServers": { "arcnm": { "url": "https://api.arcnm.io/mcp-server/mcp" } } }
```

Listed in the [MCP Registry](https://registry.modelcontextprotocol.io) as
`io.arcnm/arcnm` · setup for every client and the full tool list:
[arcnm-mcp](https://github.com/arcnm/arcnm-mcp).

**No account? Pay per call.** An agent pays EUR 0.89 per calculation, VAT
included, inside the MCP call (x402, USDC on Base) at
`https://api.arcnm.io/mcp-server/pay/mcp`. On the same server,
`search_suppliers` finds shops from EUR 0.09 (up to 2 shops, EUR 0.02 for each
further one) and `match_suppliers` from EUR 0.19 a part, EUR 0.49 with a
drawing that has a text layer (up to 3 shops). The price check
is free and a failed calculation is never charged · [pay-per-call guide](https://arcnm.io/docs/pay-per-call).

---

### Start here

| | |
|---|---|
| **[Quickstart](https://arcnm.io/docs/quickstart)** | First quote in five minutes — cURL, Python, TypeScript |
| **[API reference](https://arcnm.io/docs/api)** | Generated from the live OpenAPI spec, so it never drifts |
| **[MCP](https://arcnm.io/docs/mcp)** | Connect an agent or IDE over HTTP |
| **[Recipes](https://arcnm.io/docs/recipes/quote-a-part)** | Bulk RFQ triage, mapping results into your ERP's fields, teaching the engine your actuals |
| **[Concepts](https://arcnm.io/docs/concepts/extraction)** | How extraction, cost modelling and calibration actually work |

Machine-readable index for agents: [`llms.txt`](https://arcnm.io/llms.txt) ·
[`llms-full.txt`](https://arcnm.io/llms-full.txt) ·
[API catalog](https://arcnm.io/.well-known/api-catalog)

Code: [arcnm-examples](https://github.com/arcnm/arcnm-examples) (runnable cURL,
Python and TypeScript) · [langchain-arcnm](https://github.com/arcnm/langchain-arcnm)
(LangChain tools) · [n8n-nodes-arcnm](https://github.com/arcnm/n8n-nodes-arcnm)
(n8n node, verified by n8n)

---

### What it does

- **Reads the part.** Geometry, PMI and GD&T out of STEP files and PDF
  drawings, as a typed, ID-stable feature graph.
- **Plans the work.** Milling, turning, sheet metal, tube bending, grinding,
  wire EDM and welded assemblies, with heat treatment, coating and welding
  priced from the drawing's callouts.
- **Prices every lot size.** Setup amortises, fixtures amortise once, tooling
  has a finite life, learning compounds — so a quote is a curve, not a number.
- **Learns your shop.** One batch of your own historical costs calibrates the
  engine to your machines, your rates and your reality.
- **Prices by country.** Costing environments price a part country by
  country, on versioned reference values per cost region ·
  [costing environments](https://arcnm.io/docs/concepts/costing-environments-and-versions).
- **Finds shops.** [ARCNM Atlas](https://arcnm.io/atlas) finds manufacturing
  shops by need, place or part, from what their own websites state. Free in a
  browser; agents pay per call · [find shops](https://arcnm.io/docs/atlas/find-shops).

---

<sub>Built by [rattle mng GmbH](https://arcnm.io/legal-notice) in Überlingen,
Germany · EU-hosted · [arcnm.io](https://arcnm.io) ·
[hello@arcnm.io](mailto:hello@arcnm.io)</sub>

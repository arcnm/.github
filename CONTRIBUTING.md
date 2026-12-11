# Contributing

Issues and pull requests are welcome in every ARCNM repository. Each one
describes the ARCNM API and MCP servers as they run today, so a change must
match what they serve: the
[API description](https://api.arcnm.io/api/v1/openapi-public.json) and the
[documentation](https://arcnm.io/docs) are the reference.

Report a vulnerability privately, never in an issue: see
[the security policy](https://github.com/arcnm/.github/blob/main/SECURITY.md).

## What each repository takes

| Repository | Takes | Checks to run before a pull request |
|---|---|---|
| [arcnm-examples](https://github.com/arcnm/arcnm-examples) | Fixes to an example; new examples for operations the API serves | The steps of `.github/workflows/contract.yml`: the syntax checks, then `python .github/check_contract.py` and `python .github/check_links.py` |
| [langchain-arcnm](https://github.com/arcnm/langchain-arcnm) | Bug fixes and tools for the LangChain toolkit | `uv sync --all-groups`, then `make lint` and `make test` |
| [n8n-nodes-arcnm](https://github.com/arcnm/n8n-nodes-arcnm) | Bug fixes and operations for the n8n node | `npm ci`, then `npm run lint`, `npm test` and `npm run build` |
| [arcnm-mcp](https://github.com/arcnm/arcnm-mcp) | Corrections to the setup guide and the registry manifests. ARCNM hosts the server; its code is not here | None |
| [.github](https://github.com/arcnm/.github) | Corrections to the organization profile and these files | None |

`check_contract.py` and `check_links.py` read the live API description and
the pages the examples link to. They need no key and start no calculation.

## Keys and costs

Never commit an API key, a webhook secret or a wallet key. Examples read them
from environment variables.

A calculation is billed when it succeeds; reading a result costs nothing.
Say in an example what it costs to run, if it costs anything.

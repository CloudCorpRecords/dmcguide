# Changelog

## 0.1.0 (2026-10-28)

- First release: a forwarding client for the hosted Kratons boutique destination-management MCP server. Six of the server's eight captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `get_company_facts`, `list_destinations`, `search_experiences`, `list_sample_itineraries`, `get_reviews`, `how_to_request_a_proposal` — the vendor's published catalogue reads: company identity and policy, destinations with counts, the tours and tickets catalogue search, published sample itineraries, aggregate rating and traveller reviews, and the published checklist for requesting a proposal.
- Deliberately not included: `request_a_proposal` (submits a person's contact details and trip request to the vendor) and `get_proposal_request_status` (exists only to track a request submitted through that tool). Neither name exists in this package at any level.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `dmcguide error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The upstream endpoint can be overridden via `KRATONS_MCP_URL`. The registry record declares no headers on the remote, so no auth header is ever sent.

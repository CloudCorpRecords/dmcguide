# BUILD REPORT — dmcguide

Clean-room rebuild of `com.kratons/public` v1.1.0
(remote-only MCP server at `https://api.kratons.com/api/mcp`),
built 2026-10-28 as a forwarding client. Package: `@reneturcios/dmcguide`
0.1.0, registry name `io.github.CloudCorpRecords/dmcguide`.

## Surface built

**LABELLED SUBSET: 6 of the 8 captured tools built**;
two omissions recorded below.

| Tool | Title as served | Required fields as served |
|------|-----------------|---------------------------|
| `get_company_facts` | Kratons company facts | *(none — no `required` key in the capture, served verbatim)* |
| `list_destinations` | Destinations with experiences | *(none)* |
| `search_experiences` | Search experiences | *(none)* |
| `list_sample_itineraries` | Sample itineraries | *(none)* |
| `get_reviews` | Traveller reviews | *(none)* |
| `how_to_request_a_proposal` | How to request a proposal | *(none)* |

Each served tool carries exactly the keys `name`,
`title`, `description`, `inputSchema` — the capture
carries a `title` key per tool, so the fixture carries
it and it is served verbatim. Every kept tool carries
NO `required` key. `search_experiences`,
`list_sample_itineraries` and `get_reviews` carry
`additionalProperties: false` and the `inputSchema.$schema`
marker (`http://json-schema.org/draft-07/schema#`)
exactly as captured; `get_company_facts`,
`list_destinations` and `how_to_request_a_proposal`
carry neither key — none was captured, none was
invented. Property shapes are served verbatim,
including `search_experiences`' `country`/`city`
(1..60 chars), `q` (1..100 chars) and `limit` (integer
1..50), and `get_reviews`' `limit` (integer 1..20).
The tool literals were generated programmatically from
`harness/fixtures/kratons-tools-original.json` by the
script at `/tmp/laneb9-dmcguide-scratch/gen.py`
(parse + re-serialise, spliced into `src/guide.ts`
between the TOOL_DEFS_GENERATED markers) — never
retyped — and the generator's round-trip check confirmed
the spliced block parses back deep-equal to the
fixture's 6 tool objects, in order. Tools are
registered via the MCP SDK low-level Server API
(`ListToolsRequestSchema` / `CallToolRequestSchema`
handlers), not McpServer+zod.

The kept surface is the vendor's published catalogue:
company facts (legal identity, address, contact
channels, countries, services, pricing policy),
destinations, the tours/tickets catalogue search,
published sample itineraries, aggregate rating and
traveller reviews, and `how_to_request_a_proposal` —
a published documentation read describing the proposal
checklist and how a human advisor follows up (published
documentation about a submission flow is keepable; the
submission itself is not).

## Omitted tools (asserted absent in tests)

- `request_a_proposal` — submits a structured proposal
  request to the vendor on behalf of a traveller or
  agent, carrying the person's `contact` details, trip
  dates, travellers and budget, for a human advisor to
  reply by e-mail. A send-a-person's-details tool (the
  request_quote family).
- `get_proposal_request_status` — looks up a submitted
  request by the reference returned when it was
  submitted; it exists only to operate the omitted
  submission flow, so it is omitted with it. The rebuild
  can never hold such a reference of its own.

Tests assert absence at all three levels: registry
(`TOOL_DEFS` / `TOOL_NAMES` / `isKnownTool`), MCP layer
(`handleCallTool` rejects both with MethodNotFound and
an in-memory-transport MCP `tools/call` for either is
rejected, with zero upstream calls in both cases), and
CLI (both names print usage and exit 2).

## Fixture conflicts

**None.** The spec and the fixture agree on the tools'
names, titles, descriptions, the absence of any
`required` key on all 6 kept tools, the two omissions,
and the property shapes.

## Labelled reconstructions (from the spec's Wire section)

- Upstream endpoint pinned: `https://api.kratons.com/api/mcp`.
- Env override `KRATONS_MCP_URL` — labelled reconstruction.
- The registry record declares NO headers on the remote: no auth
  header is ever sent, under any environment. Tests assert that no
  `Authorization` header (and no `X-API-Key` header) is sent with an
  empty environment, with a `KRATONS_API_KEY`-style variable
  present, and with `AUTHORIZATION` / `API_KEY` /
  `KRATONS_TOKEN` variables present.
- Error rendering `dmcguide error:` text for upstream failures
  — labelled reconstruction.
- Upstream results pass through verbatim, including `isError` and
  extra fields. tools/call is forwarded as streamable-HTTP JSON-RPC:
  initialize (protocolVersion `2025-03-26`) →
  notifications/initialized → tools/call, honouring `Mcp-Session-Id`
  when issued; plain-JSON and SSE replies are both parsed. The
  forwarding core takes an injectable fetch; tests stub the
  upstream — no live network calls in tests, and no live call is
  claimed beyond the coordinator's tools/list capture.

## Deviations

**None.** No write-guard workaround was needed in this session:
the lockfile, `npm ci`, `tsc` build and test suite all ran
through the normal routes (direct `node_modules/.bin/tsc` /
`tsx` binaries), and `dist/` is the direct output of
`tsc` on the validated sources.

## Lockfile

Generated clean from birth (Route 3, clean dir, no
`node_modules`, no pre-existing lockfile):
`npm install --package-lock-only --ignore-scripts --offline`
→ success. Parses as JSON; `name` == `@reneturcios/dmcguide`;
exactly **128** package entries; sha256
`c53b42c788a8571e52d3ebaac95a359d83b75bfe5c7dea136923133ae94f817a`.
`npm ci --ignore-scripts --offline` then succeeded and the
lockfile sha256 was re-verified **unchanged** afterwards.

## server.json

- Description exactly: "Boutique DMC catalogue: company facts, destinations, experiences, itineraries, reviews." — **87 characters**.
- npm package entry carries `"version": "0.1.0"`; the OCI entry
  (`ghcr.io/cloudcorprecords/dmcguide:0.1.0`) carries **no**
  `version` field. Both entries carry packageArguments
  `[{type: positional, value: mcp}]` and transport stdio. Dockerfile
  (node:20-alpine, both stages) carries the label
  `io.modelcontextprotocol.server.name="io.github.CloudCorpRecords/dmcguide"`.
  Container workflow `IMAGE` is `ghcr.io/cloudcorprecords/dmcguide`
  and its smoke test asserts the server name `dmcguide`.

## Verification (run 2026-10-28, builder session)

1. `npm install --package-lock-only --ignore-scripts --offline`
   → success; lockfile parses, name `@reneturcios/dmcguide`,
   128 package entries (see Lockfile).
2. `npm ci --ignore-scripts --offline` → success; lockfile
   sha256 unchanged.
3. `tsc --noEmit` (direct `node_modules/.bin/tsc`) → exit 0.
4. `tsc` build → exit 0; `node dist/cli.js --version` → `0.1.0`.
5. Full suite (`tsx --test test/*.test.ts`, direct
   `node_modules/.bin/tsx`) → **75 tests,
   75 pass, 0 fail** (registration-integrity suite deep-equals
   the served tools/list against the fixture's 6 tools, in
   order, at both the registry level and through an
   in-memory-transport MCP `tools/list`, plus per-tool schema
   detail assertions including the verbatim titles and the
   no-required-key check; a dedicated omission suite asserting
   `request_a_proposal` and `get_proposal_request_status` are
   absent at registry, MCP-layer and CLI level; session
   handling/reuse, env override, the no-Authorization-header
   assertions under every environment, verbatim argument
   forwarding for all 6 tools and result pass-through
   including upstream isError, SSE parsing, error rendering,
   MCP-layer validation, and CLI behaviour).
6. Parity (harness, tools-file mode):
   `python3 /home/hatch/workspace/mcp-rebuild-100/harness/parity.py --original /home/hatch/workspace/mcp-rebuild-100/harness/fixtures/kratons-tools-original.json --rebuild "stdio:node /home/hatch/workspace/mcp-rebuild-100/builds/dmcguide/dist/cli.js mcp" --out /home/hatch/workspace/mcp-rebuild-100/builds/dmcguide/parity-out/`
   → **verdict PASS, parity 100.0** (6/6 identical, 0 missing,
   0 extra, no schema diffs). Output in `parity-out/`.

# BUILD REPORT — helpfolio

Clean-room rebuild of `com.emeditor/help` v1.0.0
(remote-only MCP server at `https://help.emeditor.com/mcp`),
built 2026-10-28 as a forwarding client. Package:
`@reneturcios/helpfolio` 0.1.0, registry name
`io.github.CloudCorpRecords/helpfolio`.

## Surface built

Full surface: **2 of 2 captured tools built**, none omitted.

| Tool | Required fields as served |
|------|---------------------------|
| `read_document` | `path` |
| `search` | `query` |

Each served tool carries exactly the keys `name`, `title`,
`description`, `inputSchema`, exactly as captured: the capture's
tools carry `title` keys and they are served verbatim. The tool
literals were generated programmatically from
`harness/fixtures/emeditor-tools.json` by the script at
`/tmp/b52-helpfolio-scratch/gen.py` (parse + re-serialise; the
generator's round-trip assertions confirmed the emitted literal
parses back to the fixture's tool objects) — never retyped — and
the registration-integrity test suite plus the parity harness
confirmed the served literals deep-equal the fixture's tool
objects. Tools are registered via the MCP SDK low-level Server
API (`ListToolsRequestSchema` / `CallToolRequestSchema`
handlers), not McpServer+zod.

## Fixture conflicts

**None.** The spec and the fixture agree on the tool names,
titles, descriptions, required fields and property shapes for
both tools. One spec/fixture alignment note (not a conflict):
the spec states the capture's `annotations` and `outputSchema`
keys were dropped at fixture slimming, and the fixture's
`_source` records the same; the rebuild serves exactly what
the fixture carries. The fixture's `inputSchema` objects carry
a `$schema` key (`https://json-schema.org/draft/2020-12/schema`);
it is served verbatim, and a registration test asserts it.

## Labelled reconstructions (from the spec's Wire section)

- Upstream endpoint pinned: `https://help.emeditor.com/mcp`.
- Env override `HELPFOLIO_MCP_URL` — labelled reconstruction.
- The registry record declares NO headers on the remote: no auth
  header is ever sent. Tests assert that no `Authorization`
  header is sent under any environment — including with key-like
  env vars (`HELPFOLIO_API_KEY`, `API_KEY`, `AUTHORIZATION`)
  set — and that no `X-API-Key` header is ever sent; upstream
  requests carry only `Content-Type`, `Accept` and, when issued,
  `Mcp-Session-Id`.
- Error rendering `helpfolio error:` text for upstream
  failures — labelled reconstruction.
- Upstream results pass through verbatim, including
  `structuredContent`, `isError` and extra fields. tools/call is
  forwarded as streamable-HTTP JSON-RPC: initialize
  (protocolVersion `2025-03-26`) → notifications/initialized →
  tools/call, honouring `Mcp-Session-Id` when issued; plain-JSON
  and SSE replies are both parsed. The forwarding core takes an
  injectable fetch; tests stub the upstream — no live network
  calls in tests.

## Deviations

**None.**

## Lockfile

- Route: Route 3 (offline) succeeded on the first attempt:
  `npm install --package-lock-only --ignore-scripts --offline`,
  generated clean from birth in the build dir with no
  `node_modules` and no pre-existing lockfile.
- Parses as JSON; `name` == `@reneturcios/helpfolio`.
- Package entries: **128**.
- sha256: `9852de33279112cd09c628f7434fef7c022c800d29bbc7af4a11321ee72c831e`
  (re-verified unchanged after the subsequent full `npm install`).

## server.json

- Description exactly: "EmEditor help reader: search the published help pages and read any help page in full." —
  **85 characters** (verified programmatically from the file).
- npm package entry carries `"version": "0.1.0"`; the OCI entry
  (`ghcr.io/cloudcorprecords/helpfolio:0.1.0`) carries **no**
  `version` field. Both entries carry packageArguments
  `[{type: positional, value: mcp}]` and transport stdio.
  Dockerfile (node:20-alpine, both stages) carries the label
  `io.modelcontextprotocol.server.name="io.github.CloudCorpRecords/helpfolio"`.
  Container workflow `IMAGE` is `ghcr.io/cloudcorprecords/helpfolio`
  and its smoke test asserts the server name `helpfolio`.

## Verification (all run 2026-10-28)

1. `tsc --noEmit` (direct binary) → exit 0.
2. `tsc` build → exit 0; real `dist/` produced (cli, forward,
   index, mcp, types — .js, .d.ts, .js.map each).
3. `node dist/cli.js --version` → `0.1.0`.
4. Tests (`tsx --test test/*.test.ts`, fake-fetch only) →
   **54 tests, 54 pass, 0 fail** (registration-integrity suite
   deep-equals the served tools/list against the fixture's 2
   tools, including title/description verbatim checks,
   required-key exactness and the fixture's `$schema` key
   served verbatim, plus session handling/reuse, env
   override, the no-Authorization / no-X-API-Key assertions
   under any environment, verbatim argument forwarding for
   both tools and result pass-through including
   structuredContent and upstream isError, SSE parsing, error
   rendering for both the JSON-RPC-error and transport-failure
   paths, MCP-layer validation, and CLI behaviour including a
   working subcommand for each of the 2 tools against a local
   stub server).
5. Parity: `python3 /home/hatch/workspace/mcp-rebuild-100/harness/parity.py --original /home/hatch/workspace/mcp-rebuild-100/harness/fixtures/emeditor-tools.json --rebuild "stdio:node /home/hatch/workspace/mcp-rebuild-100/builds/helpfolio/dist/cli.js mcp" --out /home/hatch/workspace/mcp-rebuild-100/builds/helpfolio/parity-out` → **verdict PASS, parity 100.0**
   (2/2 identical, 0 missing, 0 extra, no schema diffs). Output in
   `parity-out/`.

# TeamingIndex MCP server

Connect Claude, Cursor and other AI agents to **TeamingIndex**, the teaming index of U.S. federal, defense and aerospace contractors. Agents can find and vet teaming partners, read capability statements with provenance, find recompetes and live SAM.gov opportunities, check team fit against a solicitation and run FAR 52.219-14 workshare math. Every answer cites the TeamingIndex profile it came from.

This repository holds documentation and client configuration only. The server is hosted by TeamingIndex; there is nothing to install or run.

TeamingIndex is 100% free for everyone. Usage limits apply.

| | |
|---|---|
| Endpoint | `https://teamingindex.com/api/mcp` |
| Transport | Streamable HTTP, stateless, JSON responses (POST only; GET and DELETE return 405 because there are no sessions or event streams) |
| Authentication | Organization API key: `Authorization: Bearer ti_live_…` (or the `x-api-key` header) |
| Discovery file | [`https://teamingindex.com/.well-known/mcp.json`](https://teamingindex.com/.well-known/mcp.json) |
| Full documentation | [teamingindex.com/developers#mcp](https://teamingindex.com/developers#mcp) |
| Provider | HILARTECH, LLC, Tampa, Florida |

## Get a key

1. Create a free account at [teamingindex.com/get-started](https://teamingindex.com/get-started) with your company email address and claim your company's profile ([teamingindex.com/claim](https://teamingindex.com/claim)).
2. An organization admin opens the API page in the dashboard ([teamingindex.com/dashboard/api](https://teamingindex.com/dashboard/api)) and creates a key. The full key is shown once: keep it in a secret manager or an environment variable, never in source code or a URL.
3. Check the key: `curl -sS https://teamingindex.com/api/v1/me -H "Authorization: Bearer $TEAMINGINDEX_API_KEY"` returns your organization, this month's usage and what your account can use.

The same key works for the REST API (`/api/v1`) and the MCP server.

## Usage limits

- One usage meter for REST and MCP. Each MCP `tools/call` counts once; `initialize`, `tools/list` and `ping` are not counted.
- Protocol messages: up to 120 per minute per key. Tool calls share the REST burst limit of 60 per minute per key.
- Send one `tools/call` per HTTP request (batched tool calls are refused). Request bodies are capped at 256 KiB.
- Every response carries `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset`; a 429 carries `Retry-After`. When a limit is reached the answer is a 429 with the code `usage_limit_reached` and the reset time. Nothing is charged automatically.
- Your current limits are shown in your account.

## Tools

All tools are read-only. `tools/list` returns the tools your key can use. The first eleven are listed in the public discovery file; the last five depend on your account and appear in `tools/list` when they are available to your key.

| Tool | What it does | Main parameters |
|---|---|---|
| `search_contractors` | Faceted directory search: CMMC 2.0 level, blind SPRS bracket, contract vehicle, socio-economic status, NAICS, size, ISO/AS, ITAR/EAR, FedRAMP, SBIR history, state. 20 companies a page, each with a profile URL. | `q`, `sectors[]`, `cmmc` (L1, L2, L2C3PAO, L3), `sprs` (0, 50, 70, 85, 95, 105, 110), `vehicles[]` (slug, optional `.prime`/`.subcontractor`…), `socio[]`, `naics[]`, `smallFor`, `state`, `itar`, `ear`, `iso[]`, `accepting` (`sub`, `prime_jv`), `hasSbirAwards`, `fedramp`, `claimedOnly`, `verifiedOnly`, `includeInactive`, `sort`, `page` |
| `get_contractor_profile` | One company's Markdown capability statement plus key facts, each fact with its provenance (verified by TeamingIndex, self-attested, SAM.gov, USAspending). | `uei` |
| `list_contract_vehicles` | GWACs, multiple-award contracts, GSA MAS, IDIQs, OT consortia and SBIR/STTR programs, with holder and prime-seat counts. | `type`, `q` |
| `get_vehicle_holders` | Who holds a vehicle, in which role and pool, with CMMC, SPRS bracket and SAM exclusion status. | `slug`, `role`, `limit` |
| `get_naics_directory` | Companies under a six-digit NAICS code, who is small under it, and the codes most often listed with it. | `code`, `page`, `pageSize`, `includeInactive` |
| `find_recompetes` | Expiring incumbent awards from USAspending: incumbent, agency, NAICS, set-aside, value, recompete date. | `naics`, `agency`, `setAside`, `q`, `fromMonths`, `toMonths`, `sort`, `page`, `limit` |
| `list_teaming_opportunities` | Open posts on the RFP Teaming Board, where primes and subcontractors advertise teaming gaps. | `naics[]`, `agency`, `q`, `seeking`, `page`, `limit` |
| `search_live_rfps` | Open SAM.gov solicitations and sources-sought notices, soonest deadline first, with the SAM.gov link. | `q`, `naics[]`, `setAside[]`, `noticeType[]`, `state`, `agency`, `dueWithinDays`, `postedWithinDays`, `page`, `limit` |
| `evaluate_team_fit` | Gate-by-gate eligibility and a 0-100 fit score for up to 25 candidate partners against a solicitation's requirements. | `ueis[]` (1-25), `requirements` (naics, cmmcLevel, requireThirdPartyCmmc, minSprsScore, vehicles, socio, smallForNaics, technicalTags, targetAgency, placeOfPerformanceState, requireItar, seekingRole) |
| `check_limitations_on_subcontracting` | FAR 52.219-14 (13 CFR 125.6) workshare math for a set-aside team, member by member. Planning aid, not legal advice. | `workType`, `setAside`, `naics`, `members[]` (uei or name, role, worksharePercent, socio, smallFor, subcontractNaics) |
| `search_hot_jobs` | Open job openings at federal contractors by contract vehicle, the clearance a candidate needs, state and employment type. | `q`, `vehicle`, `clearance`, `state`, `remote`, `naics`, `type`, `company`, `sort`, `page`, `limit` |
| `get_integrity_signals` | Due-diligence indicators of one company from public federal records, with reason codes, evidence and sources. A review aid, never a finding of wrongdoing. Account-dependent. | `uei` |
| `get_company_network` | A company's primes, subcontractors, parent and related registrations within 1 to 3 links, from reported sub-awards. Account-dependent. | `uei`, `tiers`, `kinds[]`, `limit` |
| `get_company_network_metrics` | One company's sub-award dollars in and out, influence, bridging, concentration and teaming ecosystem. Account-dependent. | `uei` |
| `get_ecosystem_members` | The companies of one teaming ecosystem, most influential first. Account-dependent. | `ecosystemId`, `page`, `limit` |
| `find_shortest_connection` | The shortest chain of links between two companies, at most 4 links. Account-dependent. | `from`, `to` |

Identify companies by their 12-character SAM.gov UEI. The descriptions the agent reads (when to use each tool, what comes back) are published on [teamingindex.com/developers#mcp](https://teamingindex.com/developers#mcp).

## Connect a client

### Claude Code

```bash
claude mcp add --transport http teamingindex https://teamingindex.com/api/mcp \
  --header "Authorization: Bearer $TEAMINGINDEX_API_KEY"
```

Or a project `.mcp.json` that reads the key from the environment:

```json
{
  "mcpServers": {
    "teamingindex": {
      "type": "http",
      "url": "https://teamingindex.com/api/mcp",
      "headers": { "Authorization": "Bearer ${TEAMINGINDEX_API_KEY}" }
    }
  }
}
```

### Claude Desktop

Claude Desktop reaches key-authenticated remote servers through the open-source [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) bridge (Node.js 18 or later). Settings → Developer → Edit Config:

```json
{
  "mcpServers": {
    "teamingindex": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://teamingindex.com/api/mcp", "--header", "Authorization:${TEAMINGINDEX_AUTH_HEADER}"],
      "env": { "TEAMINGINDEX_AUTH_HEADER": "Bearer ti_live_YOUR_API_KEY" }
    }
  }
}
```

### Cursor

`~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "teamingindex": {
      "url": "https://teamingindex.com/api/mcp",
      "headers": { "Authorization": "Bearer ti_live_YOUR_API_KEY" }
    }
  }
}
```

### Any other client

Point a Streamable HTTP client at `https://teamingindex.com/api/mcp` and send the `Authorization` header (or `x-api-key`). TeamingIndex uses organization API keys, not OAuth; if a client only offers OAuth for remote servers, connect through `mcp-remote` as shown for Claude Desktop.

### Try it from a terminal

```bash
curl -sS https://teamingindex.com/api/mcp \
  -H "Authorization: Bearer $TEAMINGINDEX_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

## Privacy and Zero CUI

- **Zero CUI.** Never put Controlled Unclassified Information, classified markings or export-controlled technical data in tool arguments. The core tools check free-text arguments and refuse text that carries CUI markings.
- **Blind SPRS brackets.** NIST SP 800-171 SPRS scores are shown only as brackets such as "SPRS ≥ 85". Agents are told not to guess exact scores.
- **Facility clearances** are never published on public pages (NISPOM 32 CFR 117.9).
- **Provenance.** Every compliance fact says who vouches for it. Treat self-attested facts as unverified and confirm them with the company before teaming or award.
- Companies with an active SAM.gov exclusion are flagged and are not eligible to team.

## Errors

Errors are JSON-RPC error objects; `error.data.code` carries the same code as the REST API (`missing_api_key`, `invalid_api_key`, `revoked_api_key`, `api_access_not_included` (403: the account does not have API/MCP access yet), `rate_limited`, `usage_limit_reached`, `quota_exceeded`, `payload_too_large`, `invalid_request`, `feature_disabled`, `internal_error`). Every response carries `X-Request-Id`; quote it when you contact support.

## Links

- Developer documentation: https://teamingindex.com/developers
- REST API and OpenAPI document: https://teamingindex.com/developers#endpoints
- Discovery file: https://teamingindex.com/.well-known/mcp.json
- Contact: https://teamingindex.com/contact

TeamingIndex is an independent platform owned and operated by HILARTECH, LLC. It is not affiliated with or endorsed by the U.S. Department of Defense (DoD), the General Services Administration (GSA), or SAM.gov.

## License

The documentation and example configuration in this repository are released under the MIT License (see `LICENSE`). The TeamingIndex service, its data and its trademarks are not covered by this license; use of the service is governed by the [TeamingIndex terms](https://teamingindex.com/terms).

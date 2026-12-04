---
name: uspto-epo-patent-ip-mcp
description: Connect to and use the hosted USPTO & EPO Patent Claims, Family & Federal IP Litigation MCP server on Apify. Use when looking up patents by publication or application number, parsing structured independent vs. dependent claims (EP/WO), retrieving worldwide DOCDB patent families and INPADOC legal status events via EPO OPS v3.2, inspecting USPTO Open Data Portal prosecution history, continuity, and Patent Term Adjustment (PTA), searching patents by keyword, assignee, inventor, CPC code, or date, checking US federal patent litigation dockets (CourtListener v4 RECAP Nature of Suit 830), or reading live zero-key USPTO Federal Register notices and PTAB announcements.
---

# USPTO, EPO Patent Claims, Family & IP Litigation MCP

Hosted Streamable HTTP MCP server over official patent and court APIs — EPO Open Patent Services (OPS v3.2), USPTO Open Data Portal (ODP), CourtListener v4 RECAP (Nature of Suit 830), and the US Federal Register — with zero Google Patents scraping.

- **Streamable HTTP Endpoint:** `https://hgreene624--uspto-epo-patent-ip-mcp.apify.actor/mcp`
- **Apify Store:** `https://apify.com/hgreene624/uspto-epo-patent-ip-mcp`
- **Official MCP Registry:** `io.github.hgreene624/uspto-epo-patent-ip-mcp`
- **Glama Connector:** `https://glama.ai/mcp/connectors/io.github.hgreene624/uspto-epo-patent-ip-mcp`
- **Protocol Versions:** `2025-03-26`, `2025-06-18`

> **Informational Legal Notice:** Returns public patent, prosecution, and federal court docket metadata for research only. Register data may lag official offices, and output is not legal advice, Freedom-to-Operate clearance, or a patentability opinion.

## Connection Configuration

Requires an Apify API token (`Authorization: Bearer ${APIFY_TOKEN}`). Works out-of-the-box with built-in hosted provider credentials (where enabled) and zero-key US Federal Register notices; optionally pass Bring-Your-Own-Key (BYOK) HTTP headers for dedicated per-provider quotas:

- `X-EPO-Consumer-Key` and `X-EPO-Consumer-Secret` (optional BYOK EPO OPS OAuth2)
- `X-USPTO-Api-Key` (optional BYOK USPTO Open Data Portal API key)
- `X-CourtListener-Token` (optional BYOK CourtListener v4 API token)

```json
{
  "mcpServers": {
    "uspto-epo-patent-ip-mcp": {
      "type": "streamable-http",
      "url": "https://hgreene624--uspto-epo-patent-ip-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_TOKEN}"
      }
    }
  }
}
```

For Claude Code CLI:

```bash
claude mcp add --transport http uspto-epo-patent-ip-mcp \
  https://hgreene624--uspto-epo-patent-ip-mcp.apify.actor/mcp \
  --header "Authorization: Bearer ${APIFY_TOKEN}"
```

## When to Use

- Looking up complete patent bibliography, parsed independent vs. dependent claims (EP/WO in EN/DE/FR, excluding cancelled claims), worldwide DOCDB family equivalents, and INPADOC legal status events.
- Inspecting USPTO file wrapper prosecution history, parent/child continuity chains, and Patent Term Adjustment (PTA) days.
- Running structured, injection-safe patent searches by keyword, title, abstract, assignee, inventor, CPC classification prefix, or publication date across EPO OPS and USPTO ODP.
- Checking whether a patent or company is involved in US federal patent infringement or validity litigation (CourtListener v4 RECAP, NOS 830).
- Monitoring live, zero-key official USPTO rulemaking, fee updates, and PTAB policy announcements from the US Federal Register.

## MCP Tools

Parameters accept either camelCase (shown below) or snake_case (`extra="forbid"`).

### 1. `lookup_patent_biblio_claims`
Multi-source patent lookup combining EPO OPS v3.2 (biblio, structured independent/dependent claims for EP/WO, DOCDB family, INPADOC legal status), USPTO ODP (prosecution, continuity, PTA), and CourtListener v4 NOS-830 litigation. Also available at `POST /api/v1/patent/lookup`.

- `patentNumber` (`string`, **required**): Publication or application number (e.g. `"EP1000000"`, `"EP1000000A1"`, `"US10000000B2"`, `"16/123,456"`, `"PCT/US2020/012345"`).
- `includeClaims` (`boolean`, default `true`): Parse structured independent vs. dependent claims via EPO OPS (EP/WO/covered authorities; not available for US full-text claims).
- `includeFamily` (`boolean`, default `true`): Include DOCDB simple family equivalents and INPADOC legal status events.
- `includeUsptoProsecution` (`boolean`, default `true`): Include USPTO ODP prosecution history, continuity, and PTA.
- `includeLitigation` (`boolean`, default `true`): Include CourtListener v4 NOS-830 federal patent litigation dockets.
- `includeFederalRegister` (`boolean`, default `false`): Attach recent live zero-key USPTO Federal Register notices.
- `allowAnonymousEpo` (`boolean`, default `false`): Opt-in single polite anonymous EPO OPS probe when EPO credentials are absent.
- `allowSampleFallback` (`boolean`, default `false`): Opt-in `$0` public-domain reference fixture when live credentials are absent.

### 2. `search_patents`
Structured, injection-safe patent search across EPO OPS v3.2 and/or USPTO ODP. Also available at `POST /api/v1/patent/search`.

- `query` (`string`, default `""`): Keyword/phrase searched across title & abstract (or validated CQL when `advancedQuery: true`).
- `title` (`string`, default `""`): Title filter (`ti`).
- `abstract` (`string`, default `""`): Abstract filter (`ab`).
- `assignee` (`string`, default `""`): Applicant/assignee filter (`pa`).
- `inventor` (`string`, default `""`): Inventor filter (`in`).
- `cpcCode` (`string`, default `""`): CPC classification prefix (e.g. `"G01S17"`).
- `publicationDate` (`string`, default `""`): `YYYY`, `YYYYMM`, `YYYYMMDD`, or range `YYYYMMDD:YYYYMMDD`.
- `advancedQuery` (`boolean`, default `false`): Treat `query` as validated CQL using allowlisted fields (`ti`, `ab`, `pa`, `in`, `cpc`, `pd`, `txt`).
- `sources` (`("epo_ops" | "uspto_odp")[]`, default `["epo_ops", "uspto_odp"]`): Upstream search engines to query.
- `limit` (`integer`, default `10`, range `1–25`): Maximum hits returned.
- `allowAnonymousEpo` (`boolean`, default `false`)

### 3. `get_patent_family_legal_status`
Retrieve DOCDB simple family members/equivalents and INPADOC legal status events via EPO OPS v3.2. Also available at `POST /api/v1/patent/family-legal`.

- `patentNumber` (`string`, **required**): Patent publication number (e.g. `"EP1000000"`, `"US10000000B2"`).
- `allowAnonymousEpo` (`boolean`, default `false`)
- `allowSampleFallback` (`boolean`, default `false`)

### 4. `search_patent_litigation`
Search federal patent litigation dockets via CourtListener v4 RECAP. Also available at `POST /api/v1/patent/litigation`.

- `patentNumber` (`string`, default `""`): Optional patent number (auto-queries both comma-formatted and compact digits, e.g. `"US10000000B2"`).
- `query` (`string`, default `""`): Optional party name, case title, or search phrase when `patentNumber` is omitted.
- `nos830Only` (`boolean`, default `true`): Restrict to federal Nature of Suit 830 (Patent).
- `limit` (`integer`, default `10`, range `1–25`): Maximum dockets returned.

### 5. `search_uspto_federal_register`
Live zero-key search of official USPTO rulemaking, notices, and PTAB announcements from the US Federal Register. Also available at `POST /api/v1/patent/uspto-notices`.

- `term` (`string`, default `"patent"`): Search term for USPTO notices and rules.
- `limit` (`integer`, default `5`, range `1–25`): Maximum notices returned.

## Pricing Transparency (Apify Pay-Per-Event)

Billed through your Apify account with up to 35% volume tier discounts on higher Apify plans. **You pay $0 on missing keys, invalid IDs, unavailable US full-text claims, zero search hits, or `$0` sample fallbacks.**

| Event | Price | Applies To |
|---|---:|---|
| `patent-biblio-lookup` | `$0.005` / lookup or hit | Live biblio lookup, per live `search_patents` hit (max 25), or `search_uspto_federal_register` (`>= 1` notice) |
| `patent-claims-family-analysis` | `+$0.010` / patent | Live EPO structured claims or `get_patent_family_legal_status` when live non-empty |
| `patent-prosecution-litigation-enrichment` | `+$0.012` / patent or call | Live USPTO ODP prosecution/PTA enrichment or `search_patent_litigation` (`>= 1` docket) |

Free Apify accounts include up to 25 MCP calls per 24 hours (capped at 5 live preview calls when using built-in shared provider credentials; supply optional BYOK headers or upgrade to a paid Apify plan for full quotas).

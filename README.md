# Apify Hosted MCP Server Skills (`hgreene624`)

Agent Skills ([`skills.sh`](https://skills.sh)) and Streamable HTTP Model Context Protocol (MCP) client configurations for 5 live, commercial-clean hosted MCP servers on [Apify](https://apify.com/hgreene624):

- **B2B Hiring Intent, ATS Compensation & SaaS Tech-Stack Intelligence** (Greenhouse, Ashby, Lever, SmartRecruiters, Workable, DNS SaaS, SEC Form D)
- **Website Tech Stack, DNS/Email-Auth, RDAP, TLS & BGP OSINT** (160+ web tech signatures, 65+ SaaS TXT records, SPF/DMARC/BIMI/DKIM, RDAP, TLS, BGP/ASN, CT)
- **Zero-LLM PDF Table & Document to JSON, CSV & Markdown** (merged cells, multi-page table stitching, RAG sections, formula-safe CSV)
- **Transatlantic KYB, GLEIF LEI Ownership & Sovereign Sanctions Screening** (FR/UK/NO/FI/GLEIF/US SEC registries, OFAC/UN/UK/EU sanctions XML, single EU VIES VAT)
- **USPTO & EPO Patent Claims, Family & Federal IP Litigation** (EPO OPS v3.2, USPTO Open Data Portal, CourtListener v4 NOS-830, US Federal Register)

All 5 servers run over **Streamable HTTP** (`2025-03-26` & `2025-06-18`), are listed in the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=hgreene624) under `io.github.hgreene624/*`, are indexed on [Glama Connectors](https://hgreene624.github.io/studio-docs/mcp/), use transparent **Pay-Per-Event** billing on Apify Store, and charge **$0 on invalid inputs or unresolved misses**.

> **Full quickstart & comparison portal:** [https://hgreene624.github.io/studio-docs/mcp/](https://hgreene624.github.io/studio-docs/mcp/)
> **1-line `npx` stdio MCP launcher:** [`hgreene624/apify-mcp-launcher`](https://github.com/hgreene624/apify-mcp-launcher) (`npx -y github:hgreene624/apify-mcp-launcher --list`)

---

## Install Agent Skills (`skills.sh`)

Install all 5 skills into Claude Code, Cursor, Codex, Antigravity, or any Agent Skills-compatible coding agent:

```bash
npx skills add hgreene624/apify-mcp-skills
```

Or install a single skill:

```bash
npx skills add hgreene624/apify-mcp-skills --skill b2b-hiring-techstack-intent
npx skills add hgreene624/apify-mcp-skills --skill domain-techstack-dns-osint
npx skills add hgreene624/apify-mcp-skills --skill pdf-table-json
npx skills add hgreene624/apify-mcp-skills --skill transatlantic-kyb-sanctions
npx skills add hgreene624/apify-mcp-skills --skill uspto-epo-patent-ip-mcp
```

---

## Hosted Streamable HTTP MCP Server Catalog

| Skill & Server | Primary Use Case | Base Price (PPE) | Streamable HTTP `/mcp` Endpoint | Links |
|---|---|---|---|---|
| [`b2b-hiring-techstack-intent`](skills/b2b-hiring-techstack-intent/SKILL.md) | Live Greenhouse, Ashby, Lever, SmartRecruiters, Workable, Workday & BambooHR hiring velocity, salary/equity bands, buying triggers, DNS SaaS & SEC Form D | From `$0.0025` / resolve, `$0.015` / quick signals, `$0.050` / 360 dossier | `https://hgreene624--b2b-hiring-techstack-intent.apify.actor/mcp` | [Apify Store](https://apify.com/hgreene624/b2b-hiring-techstack-intent) · [Glama](https://glama.ai/mcp/connectors/io.github.hgreene624/b2b-hiring-techstack-intent) · [Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.hgreene624%2Fb2b-hiring-techstack-intent) |
| [`domain-techstack-dns-osint`](skills/domain-techstack-dns-osint/SKILL.md) | Live 160+ website tech signatures, 65+ DNS SaaS TXT footprints, SPF/DMARC/BIMI/DKIM deliverability grade, RDAP age, TLS & BGP/ASN | From `$0.003` / DNS audit, `$0.006` / core profile, `+$0.010` / deep OSINT | `https://hgreene624--domain-techstack-dns-osint.apify.actor/mcp` | [Apify Store](https://apify.com/hgreene624/domain-techstack-dns-osint) · [Glama](https://glama.ai/mcp/connectors/io.github.hgreene624/domain-techstack-dns-osint) · [Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.hgreene624%2Fdomain-techstack-dns-osint) |
| [`pdf-table-json`](skills/pdf-table-json/SKILL.md) | Zero-LLM deterministic PDF table extraction from digital and scanned PDFs (built-in local OCR) with merged-cell reconstruction, multi-page stitching, Markdown, RAG sections & formula-safe CSV | `$0.005` / preflight or `$0.010` / MCP call `+ $0.001` / digital page or `$0.005` / OCR page | `https://hgreene624--pdf-table-json.apify.actor/mcp` | [Apify Store](https://apify.com/hgreene624/pdf-table-json) · [Glama](https://glama.ai/mcp/connectors/io.github.hgreene624/pdf-table-json) · [Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.hgreene624%2Fpdf-table-json) |
| [`transatlantic-kyb-sanctions`](skills/transatlantic-kyb-sanctions/SKILL.md) | Official FR, UK, NO, FI, GLEIF & US SEC corporate registries, GLEIF Level 2 ownership trees, OFAC/UN/UK/EU sanctions & single EU VIES VAT | `$0.015` / registry, `+$0.010` / LEI tree, `+$0.018` / sanctions, `$0.008` / VAT | `https://hgreene624--transatlantic-kyb-sanctions.apify.actor/mcp` | [Apify Store](https://apify.com/hgreene624/transatlantic-kyb-sanctions) · [Glama](https://glama.ai/mcp/connectors/io.github.hgreene624/transatlantic-kyb-sanctions) · [Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.hgreene624%2Ftransatlantic-kyb-sanctions) |
| [`uspto-epo-patent-ip-mcp`](skills/uspto-epo-patent-ip-mcp/SKILL.md) | Official EPO OPS v3.2, USPTO Open Data Portal, CourtListener v4 NOS-830 patent litigation & zero-key US Federal Register USPTO notices | `$0.005` / biblio or search hit, `+$0.010` / claims & family, `+$0.012` / litigation | `https://hgreene624--uspto-epo-patent-ip-mcp.apify.actor/mcp` | [Apify Store](https://apify.com/hgreene624/uspto-epo-patent-ip-mcp) · [Glama](https://glama.ai/mcp/connectors/io.github.hgreene624/uspto-epo-patent-ip-mcp) · [Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.hgreene624%2Fuspto-epo-patent-ip-mcp) |

### Official MCP Registry IDs

- `io.github.hgreene624/b2b-hiring-techstack-intent`
- `io.github.hgreene624/domain-techstack-dns-osint`
- `io.github.hgreene624/pdf-table-json`
- `io.github.hgreene624/transatlantic-kyb-sanctions`
- `io.github.hgreene624/uspto-epo-patent-ip-mcp`

### Glama Connector Badges

- [![B2B Hiring Intent MCP connector](https://glama.ai/mcp/connectors/io.github.hgreene624/b2b-hiring-techstack-intent/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.hgreene624/b2b-hiring-techstack-intent) [b2b-hiring-techstack-intent](https://glama.ai/mcp/connectors/io.github.hgreene624/b2b-hiring-techstack-intent)
- [![Domain Tech-Stack OSINT MCP connector](https://glama.ai/mcp/connectors/io.github.hgreene624/domain-techstack-dns-osint/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.hgreene624/domain-techstack-dns-osint) [domain-techstack-dns-osint](https://glama.ai/mcp/connectors/io.github.hgreene624/domain-techstack-dns-osint)
- [![PDF Table Extractor MCP connector](https://glama.ai/mcp/connectors/io.github.hgreene624/pdf-table-json/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.hgreene624/pdf-table-json) [pdf-table-json](https://glama.ai/mcp/connectors/io.github.hgreene624/pdf-table-json)
- [![KYB & OFAC Sanctions MCP connector](https://glama.ai/mcp/connectors/io.github.hgreene624/transatlantic-kyb-sanctions/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.hgreene624/transatlantic-kyb-sanctions) [transatlantic-kyb-sanctions](https://glama.ai/mcp/connectors/io.github.hgreene624/transatlantic-kyb-sanctions)
- [![USPTO & EPO Patent Search MCP connector](https://glama.ai/mcp/connectors/io.github.hgreene624/uspto-epo-patent-ip-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.hgreene624/uspto-epo-patent-ip-mcp) [uspto-epo-patent-ip-mcp](https://glama.ai/mcp/connectors/io.github.hgreene624/uspto-epo-patent-ip-mcp)

---

## Authentication

All 5 servers authenticate with a standard [Apify API token](https://console.apify.com/settings/integrations) passed as a Bearer token in the `Authorization` header:

```text
Authorization: Bearer ${APIFY_TOKEN}
```

Set `APIFY_TOKEN` in your local shell environment (`export APIFY_TOKEN="your-apify-token"`) rather than committing credentials to repository files. Free Apify accounts include daily MCP preview calls on every server; paid Apify plans unlock full rate limits and up to 35%–60% volume tier discounts.

---

## Copy-Paste MCP Client Configurations

### Claude Code (`.mcp.json` or CLI)

Add any or all servers to `.mcp.json`:

```json
{
  "mcpServers": {
    "b2b-hiring-techstack-intent": {
      "type": "http",
      "url": "https://hgreene624--b2b-hiring-techstack-intent.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_TOKEN}"
      }
    },
    "domain-techstack-dns-osint": {
      "type": "http",
      "url": "https://hgreene624--domain-techstack-dns-osint.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_TOKEN}"
      }
    },
    "pdf-table-json": {
      "type": "http",
      "url": "https://hgreene624--pdf-table-json.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_TOKEN}"
      }
    },
    "transatlantic-kyb-sanctions": {
      "type": "http",
      "url": "https://hgreene624--transatlantic-kyb-sanctions.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_TOKEN}"
      }
    },
    "uspto-epo-patent-ip-mcp": {
      "type": "http",
      "url": "https://hgreene624--uspto-epo-patent-ip-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_TOKEN}"
      }
    }
  }
}
```

Or register a single server with the Claude Code CLI:

```bash
claude mcp add --transport http pdf-table-json \
  https://hgreene624--pdf-table-json.apify.actor/mcp \
  --header "Authorization: Bearer ${APIFY_TOKEN}"
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "b2b-hiring-techstack-intent": {
      "type": "streamable-http",
      "url": "https://hgreene624--b2b-hiring-techstack-intent.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_TOKEN}"
      }
    },
    "domain-techstack-dns-osint": {
      "type": "streamable-http",
      "url": "https://hgreene624--domain-techstack-dns-osint.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_TOKEN}"
      }
    },
    "pdf-table-json": {
      "type": "streamable-http",
      "url": "https://hgreene624--pdf-table-json.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_TOKEN}"
      }
    },
    "transatlantic-kyb-sanctions": {
      "type": "streamable-http",
      "url": "https://hgreene624--transatlantic-kyb-sanctions.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_TOKEN}"
      }
    },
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

### Claude Desktop (`claude_desktop_config.json` via thin `npx` launcher)

Use the zero-dependency [`hgreene624/apify-mcp-launcher`](https://github.com/hgreene624/apify-mcp-launcher) package (forwards `APIFY_TOKEN` and optional BYOK env vars over Streamable HTTP with zero transitive dependencies):

```json
{
  "mcpServers": {
    "pdf-table-json": {
      "command": "npx",
      "args": [
        "-y",
        "github:hgreene624/apify-mcp-launcher",
        "pdf-table-json"
      ],
      "env": {
        "APIFY_TOKEN": "apify_api_your_token_here"
      }
    }
  }
}
```

Replace `pdf-table-json` with any of the 5 server slugs from the catalog table above (`b2b-hiring-techstack-intent`, `domain-techstack-dns-osint`, `pdf-table-json`, `transatlantic-kyb-sanctions`, or `uspto-epo-patent-ip-mcp`), or run `npx -y github:hgreene624/apify-mcp-launcher --list` to inspect all servers and shorthand binaries. (Standard `npx -y mcp-remote https://hgreene624--<slug>.apify.actor/mcp --header "Authorization: Bearer ${APIFY_TOKEN}"` also works.)

### OpenAI Codex CLI (`~/.codex/config.toml`)

```toml
[mcp_servers.b2b_hiring_techstack_intent]
url = "https://hgreene624--b2b-hiring-techstack-intent.apify.actor/mcp"
bearer_token_env_var = "APIFY_TOKEN"

[mcp_servers.domain_techstack_dns_osint]
url = "https://hgreene624--domain-techstack-dns-osint.apify.actor/mcp"
bearer_token_env_var = "APIFY_TOKEN"

[mcp_servers.pdf_table_json]
url = "https://hgreene624--pdf-table-json.apify.actor/mcp"
bearer_token_env_var = "APIFY_TOKEN"

[mcp_servers.transatlantic_kyb_sanctions]
url = "https://hgreene624--transatlantic-kyb-sanctions.apify.actor/mcp"
bearer_token_env_var = "APIFY_TOKEN"

[mcp_servers.uspto_epo_patent_ip_mcp]
url = "https://hgreene624--uspto-epo-patent-ip-mcp.apify.actor/mcp"
bearer_token_env_var = "APIFY_TOKEN"
```

### n8n (MCP Client Tool Node or Direct Standby REST API)

- **n8n MCP Client Tool node:** Select **HTTP Streamable** transport, set **Endpoint** to `https://hgreene624--<slug>.apify.actor/mcp`, and set **Authentication** to **Header Auth** (`Authorization: Bearer ${APIFY_TOKEN}`).
- **Direct Standby REST API (n8n HTTP Request / Make / Zapier):** Each server also exposes matching synchronous `POST` REST endpoints alongside `/mcp` (documented inside each `SKILL.md`).
- **Hosted Apify MCP Gateway:** `https://mcp.apify.com?tools=hgreene624/<slug>`

---

## Repository Scope

This repository intentionally contains **only public Agent Skills (`SKILL.md`) and MCP connection documentation** — no Actor source code and no secrets. See each skill file for exact tool names, input schemas, optional BYOK headers, and transparent Pay-Per-Event pricing.

## License

[MIT](LICENSE)

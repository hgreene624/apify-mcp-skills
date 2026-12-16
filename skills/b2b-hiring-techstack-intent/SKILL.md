---
name: b2b-hiring-techstack-intent
description: Connect to and use the hosted B2B Hiring Intent, ATS Compensation & SaaS Tech-Stack Intelligence MCP server on Apify. Use when resolving company domains to live Greenhouse, Ashby, Lever (US/EU), SmartRecruiters, Workable, Workday, or BambooHR job boards, measuring 7-day and 30-day hiring velocity, extracting salary and equity bands, detecting GTM/SOC 2/HIPAA buying triggers, inspecting DNS SaaS footprints and RDAP domain age, checking SEC EDGAR Form D private funding, searching filtered live job postings, or benchmarking competitor hiring side-by-side.
---

# B2B Hiring Intent, ATS Compensation & SaaS Tech-Stack Intelligence MCP

Hosted Streamable HTTP MCP server for real-time B2B hiring intent, live ATS job-board resolution, salary/equity bands, buying triggers, DNS SaaS footprints, RDAP domain age, and SEC Form D funding.

- **Streamable HTTP Endpoint:** `https://hgreene624--b2b-hiring-techstack-intent.apify.actor/mcp`
- **Apify Store:** `https://apify.com/hgreene624/b2b-hiring-techstack-intent`
- **Official MCP Registry:** `io.github.hgreene624/b2b-hiring-techstack-intent`
- **Glama Connector:** `https://glama.ai/mcp/connectors/io.github.hgreene624/b2b-hiring-techstack-intent`
- **Protocol Versions:** `2025-03-26`, `2025-06-18`

## Connection Configuration

Requires an Apify API token passed via `Authorization: Bearer ${APIFY_TOKEN}`.

```json
{
  "mcpServers": {
    "b2b-hiring-techstack-intent": {
      "type": "streamable-http",
      "url": "https://hgreene624--b2b-hiring-techstack-intent.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_TOKEN}"
      }
    }
  }
}
```

For Claude Code CLI:

```bash
claude mcp add --transport http b2b-hiring-techstack-intent \
  https://hgreene624--b2b-hiring-techstack-intent.apify.actor/mcp \
  --header "Authorization: Bearer ${APIFY_TOKEN}"
```

## When to Use

- Qualifying B2B target accounts by live hiring surges (7-day and 30-day velocity) instead of stale databases.
- Extracting published base salary bands (USD median min/max) and equity offer percentages from live Greenhouse, Ashby, Lever, SmartRecruiters, Workable, Workday, and BambooHR boards (7 ATS platforms).
- Spotting GTM and compliance buying triggers (Enterprise AE/SDR expansion, SOC 2, ISO 27001, HIPAA) alongside 90+ DNS-detected SaaS vendors and SEC Form D private funding filings.
- Searching filtered open roles across up to 10 target domains or benchmarking 2 to 5 competitors side-by-side.

## MCP Tools

All parameters use exact camelCase names. Personal emails, phone numbers, LinkedIn URLs, and recruiter names are redacted automatically.

### 1. `resolve_company_ats`
Resolve a company domain to its verified Greenhouse, Ashby, Lever (US/EU), SmartRecruiters, Workable, Workday (public CXS JSON), or BambooHR job board. Also available at `POST /api/v1/resolve-ats`.

- `domain` (`string`, **required**, 3–255 chars): Target company domain (e.g. `"ramp.com"`).
- `strictDomainMatch` (`boolean`, default `true`): Verify that any discovered board belongs to the target company before billing.
- `allowLiveDiscovery` (`boolean`, default `true`): Allow live career-page lookup when not in the bundled verified index.

### 2. `get_hiring_intent_signals`
Fast account hiring intent card: ATS velocity (7d/30d), department/org mix %, seniority mix, DNS SaaS footprint, and RDAP domain age. Also available at `POST /api/v1/account-signals`.

- `domain` (`string`, **required**): Target company domain (e.g. `"stripe.com"`).
- `includeDnsAndRdap` (`boolean`, default `true`): Include in-process DNS SaaS & RDAP domain age signals.
- `strictDomainMatch` (`boolean`, default `true`): Verify discovered job boards belong to the target company.
- `includeUnlisted` (`boolean`, default `false`): Include Ashby `isListed: false` roles.
- `maxJobsPerCompany` (`integer`, default `100`, range `1–1000`): Maximum jobs analyzed for the company.

### 3. `get_account_360_dossier`
Full B2B Account 360 dossier adding compensation & equity bands, transient job-description tech keywords, GTM/compliance buying triggers, DNS SaaS + RDAP age, and SEC EDGAR Form D private funding filings. Also available at `POST /api/v1/account-360`.

- `domain` (`string`, **required**): Target company domain (e.g. `"ramp.com"`).
- `includeDnsAndRdap` (`boolean`, default `true`): Include DNS SaaS & RDAP age signals.
- `includeSecFormD` (`boolean`, default `true`): Query SEC EDGAR for Form D private funding filings.
- `extractTechKeywords` (`boolean`, default `true`): Extract tech stack keywords transiently from job descriptions.
- `includeFullDescription` (`boolean`, default `false`): Opt-in HTML-stripped, PII-redacted job description text (up to 15,000 chars).
- `includeUnlisted` (`boolean`, default `false`): Include Ashby `isListed: false` roles.
- `strictDomainMatch` (`boolean`, default `true`): Verify discovered job boards belong to the target company.
- `maxJobsPerCompany` (`integer`, default `100`, range `1–1000`): Maximum jobs analyzed.

### 4. `search_company_jobs`
Search live filtered job postings across 1–10 target domains. Also available at `POST /api/v1/search-jobs`.

- `domains` (`string[]`, **required**, 1–10 items): Target company domains (e.g. `["ramp.com", "stripe.com"]`).
- `titleKeywords` (`string[]`, default `[]`): Optional title/JD keyword filters.
- `workplaceTypes` (`string[]`, default `[]`): Filter by `"remote"`, `"hybrid"`, or `"on_site"`.
- `minSalaryUsd` (`number | null`, default `null`, `>= 0`): Minimum annualized base salary in USD.
- `postedWithinDays` (`integer | null`, default `null`, range `1–3650`): Recency filter in days.
- `limit` (`integer`, default `25`, range `1–25`): Maximum jobs returned.
- `includeFullDescription` (`boolean`, default `false`): Opt-in PII-redacted job description text.
- `includeUnlisted` (`boolean`, default `false`): Include Ashby `isListed: false` roles.
- `strictDomainMatch` (`boolean`, default `true`): Verify discovered boards belong to target domains.

### 5. `compare_competitor_hiring`
Side-by-side benchmarking matrix across 2–5 competitor domains comparing headcount, Engineering/AI vs. GTM mix, median salaries, equity %, and DNS SaaS overlap. Also available at `POST /api/v1/compare-competitors`.

- `domains` (`string[]`, **required**, 2–5 items): Competitor domains to benchmark.
- `includeDnsAndRdap` (`boolean`, default `true`)
- `includeSecFormD` (`boolean`, default `true`)
- `extractTechKeywords` (`boolean`, default `true`)
- `strictDomainMatch` (`boolean`, default `true`)
- `maxJobsPerCompany` (`integer`, default `100`, range `1–1000`)

## Pricing Transparency (Apify Pay-Per-Event)

Billed through your Apify account with up to 40% volume tier discounts on higher Apify plans. **Invalid domains and unresolved misses cost $0.**

| Event | Price | Applies To |
|---|---:|---|
| `ats-domain-resolve` | `$0.0025` / domain | `resolve_company_ats` when resolved (`$0` on miss) |
| `domain-dns-fallback` | `$0.003` / domain | Charged only if no ATS matches, returning live DNS/SaaS signals instead |
| `company-quick-signals` | `$0.015` / company | `get_hiring_intent_signals` when ATS resolved |
| `company-360-dossier` | `$0.050` / company | `get_account_360_dossier` and per resolved domain in `compare_competitor_hiring` |
| `ats-job-record` | `$0.0025` / job | `search_company_jobs` per delivered job (max 25; `$0` if 0 matches) |

Free Apify accounts include up to 5 MCP tool calls per 24-hour window (and up to 25 preview records per batch run); any paid Apify plan unlocks full quotas.

---
name: transatlantic-kyb-sanctions
description: Connect to and use the hosted Transatlantic KYB, GLEIF LEI Ownership & Sovereign Sanctions Screening MCP server on Apify. Use when looking up official company registries in France (SIREN/SIRET), UK (Companies House), Norway (Brønnøysund), Finland (PRH), GLEIF, or US SEC EDGAR/Form D, resolving ISO 17442 LEI Level 2 parent and subsidiary ownership trees, screening entities or officers against official US OFAC, UN, UK FCDO, and EU sovereign sanctions XML lists, running unified KYB dossiers, or validating a single on-demand EU VIES VAT number.
---

# Transatlantic KYB, GLEIF LEI Ownership & Sovereign Sanctions Screening MCP

Hosted Streamable HTTP MCP server querying official government corporate registries (`FR`, `UK`, `NO`, `FI`, `GLEIF`, `US_SEC`), GLEIF Level 2 corporate ownership hierarchies, public sovereign sanctions XML lists (`OFAC`, `UN`, `UK`, `EU`), and single on-demand EU VIES VAT validation.

- **Streamable HTTP Endpoint:** `https://hgreene624--transatlantic-kyb-sanctions.apify.actor/mcp`
- **Apify Store:** `https://apify.com/hgreene624/transatlantic-kyb-sanctions`
- **Official MCP Registry:** `io.github.hgreene624/transatlantic-kyb-sanctions`
- **Glama Connector:** `https://glama.ai/mcp/connectors/io.github.hgreene624/transatlantic-kyb-sanctions`
- **Protocol Versions:** `2025-03-26`, `2025-06-18`

> **Informational Screening Notice:** Returns official registry metadata and explainable fuzzy-match sanctions candidates for research and preliminary KYB triage. Output is not legal advice or a final AML/sanctions clearance determination.

## Connection Configuration

Requires an Apify API token (`Authorization: Bearer ${APIFY_TOKEN}`). Optionally pass `X-UK-Companies-House-Key` for authenticated UK Companies House REST API mode (omit for zero-key fallback).

```json
{
  "mcpServers": {
    "transatlantic-kyb-sanctions": {
      "type": "streamable-http",
      "url": "https://hgreene624--transatlantic-kyb-sanctions.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_TOKEN}"
      }
    }
  }
}
```

For Claude Code CLI:

```bash
claude mcp add --transport http transatlantic-kyb-sanctions \
  https://hgreene624--transatlantic-kyb-sanctions.apify.actor/mcp \
  --header "Authorization: Bearer ${APIFY_TOKEN}"
```

## When to Use

- Verifying counterparty legal existence, statutory IDs (SIREN, SIRET, UK company number, Norwegian orgnr, Finnish Y-tunnus, LEI, SEC CIK), status, and officers across Europe and the US with GDPR sole-trader minimization.
- Mapping direct parents, ultimate parents, reporting exceptions, and direct subsidiaries via GLEIF Level 1 + Level 2 records.
- Screening company or related-party names against official sovereign XML sanctions feeds (US OFAC, UN, UK FCDO, EU FSF) with multi-script transliteration, explainable score breakdowns, and matched aliases.
- Running a single transaction-time EU VIES VAT validation across 27 EU member states + `XI`.

## MCP Tools

Parameters accept either camelCase (shown below) or snake_case.

### 1. `lookup_company_registry`
Search official corporate registries (`FR`, `UK`, `NO`, `FI`, `GLEIF`, `US_SEC`) with GDPR sole-trader and officer minimization. Also available at `POST /api/v1/registry-lookup`.

- `query` (`string`, **required**, 2–200 chars): Company name or statutory ID (SIREN, SIRET, UK company no., NO orgnr, FI Y-tunnus, LEI, or CIK).
- `registries` (`string[]`, default `["FR", "UK", "NO", "FI", "GLEIF", "US_SEC"]`): Subset of supported registry codes to query.
- `includeOwnershipTree` (`boolean`, default `false`): Attach GLEIF Level 2 parent/children ownership hierarchy (`+$0.010` if retrieved).
- `maxMatchesPerRegistry` (`integer`, default `3`, range `1–5`): Maximum matches per queried registry.

### 2. `get_lei_ownership_tree`
Resolve a 20-character ISO 17442 LEI or entity name via GLEIF and retrieve Level 1 profile plus Level 2 direct-parent, ultimate-parent, reporting exceptions, and direct-children hierarchy. Also available at `POST /api/v1/lei-ownership`.

- `leiOrName` (`string`, **required**, 2–200 chars): 20-character ISO 17442 LEI or legal entity name.

### 3. `screen_sanctions_lists`
Screen an entity or individual name against selected public sovereign sanctions XML lists with explainable fuzzy-match scores, matched aliases, and list freshness metadata. Also available at `POST /api/v1/sanctions-screen`.

- `entityName` (`string`, **required**, 2–200 chars): Entity or individual name to screen.
- `sanctionsLists` (`string[]`, default `["OFAC", "UN", "UK", "EU"]`): Sovereign XML feeds to screen.
- `minMatchScore` (`number`, default `0.78`, range `0.50–1.00`): Minimum composite fuzzy match threshold.
- `maxCandidates` (`integer`, default `10`, range `1–50`): Maximum fuzzy-match candidates returned.

### 4. `run_kyb_dossier`
Unified transatlantic KYB dossier combining official registries, optional GLEIF Level 2 ownership tree, and optional sovereign sanctions screening in one call. Also available at `POST /api/v1/kyb-dossier`.

- `query` (`string`, **required**, 2–200 chars): Company name or statutory identifier.
- `registries` (`string[]`, default `["FR", "UK", "NO", "FI", "GLEIF", "US_SEC"]`): Registries to query.
- `includeOwnershipTree` (`boolean`, default `true`): Include GLEIF Level 2 ownership hierarchy.
- `includeSanctions` (`boolean`, default `true`): Run sovereign sanctions screening.
- `sanctionsLists` (`string[]`, default `["OFAC", "UN", "UK", "EU"]`): Sovereign sanctions lists to screen.
- `minMatchScore` (`number`, default `0.78`, range `0.50–1.00`): Minimum sanctions match score.
- `maxSanctionsCandidates` (`integer`, default `10`, range `1–50`): Maximum sanctions candidates returned.
- `screenRelatedParties` (`boolean`, default `false`): Opt-in screening of up to 5 resolved officers, PSCs, and GLEIF parent names (no extra sanctions fee beyond the single `$0.018` entity screen).

### 5. `check_eu_vat_single`
Strictly single, on-demand EU VIES VAT validation (rate-limited to `<= 10/min`; bulk/delimited VAT lists are rejected). Also available at `POST /api/v1/vat-check`.

- `countryCode` (`string`, **required**, 2–4 chars): 2-letter EU member-state code (e.g. `"FR"`, `"DE"`, `"IE"`, `"NL"`, `"EL"`, `"XI"`).
- `vatNumber` (`string`, **required**, 4–24 chars): Single EU VAT number (with or without country prefix).

## Pricing Transparency (Apify Pay-Per-Event)

Billed through your Apify account with up to 35% volume tier discounts on higher Apify plans. **You pay $0 on registry misses, incomplete or stale sanctions screens (100% of requested lists must succeed), or throttled EU VIES VAT checks.**

| Event | Price | Applies To |
|---|---:|---|
| `kyb-registry-lookup` | `$0.015` / entity | `lookup_company_registry`, `get_lei_ownership_tree`, `run_kyb_dossier` (`>= 1` match; `$0` on miss) |
| `kyb-ownership-tree` | `+$0.010` / entity | Additive when GLEIF Level 2 ownership hierarchy is retrieved |
| `kyb-sanctions-screen` | `+$0.018` / entity | `screen_sanctions_lists` or `run_kyb_dossier` (1x per entity even with `screenRelatedParties`, only if 100% of requested lists succeed) |
| `kyb-vies-vat-check` | `$0.008` / check | `check_eu_vat_single` on definitive valid/invalid verdict (`$0` if throttled or invalid format) |

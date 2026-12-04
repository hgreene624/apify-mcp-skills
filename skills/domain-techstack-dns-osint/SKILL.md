---
name: domain-techstack-dns-osint
description: Connect to and use the hosted Domain Tech-Stack, DNS/Email-Auth, RDAP, TLS & BGP OSINT MCP server on Apify. Use when inspecting live website technology stacks (160+ frameworks, CDNs, payments, analytics), auditing email deliverability and security (MX, SPF, DMARC, BIMI, DKIM selectors, CAA, A–F grade), discovering 65+ verified SaaS vendors from DNS TXT records, checking GDPR-safe RDAP domain age and registrar, inspecting TLS/SSL certificates, running vendor TPRM deep OSINT with RIPEstat BGP/ASN and CertSpotter Certificate Transparency subdomains, or comparing 2–10 domains side-by-side.
---

# Domain Tech-Stack, DNS/Email-Auth, RDAP, TLS & BGP OSINT MCP

Hosted Streamable HTTP MCP server for real-time website technology detection, email deliverability grading, DNS SaaS footprints, GDPR-safe RDAP domain age, TLS certificate inspection, and BGP/ASN + Certificate Transparency vendor OSINT.

- **Streamable HTTP Endpoint:** `https://hgreene624--domain-techstack-dns-osint.apify.actor/mcp`
- **Apify Store:** `https://apify.com/hgreene624/domain-techstack-dns-osint`
- **Official MCP Registry:** `io.github.hgreene624/domain-techstack-dns-osint`
- **Glama Connector:** `https://glama.ai/mcp/connectors/io.github.hgreene624/domain-techstack-dns-osint`
- **Protocol Versions:** `2025-03-26`, `2025-06-18`

## Connection Configuration

Requires an Apify API token passed via `Authorization: Bearer ${APIFY_TOKEN}`.

```json
{
  "mcpServers": {
    "domain-techstack-dns-osint": {
      "type": "streamable-http",
      "url": "https://hgreene624--domain-techstack-dns-osint.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_TOKEN}"
      }
    }
  }
}
```

For Claude Code CLI:

```bash
claude mcp add --transport http domain-techstack-dns-osint \
  https://hgreene624--domain-techstack-dns-osint.apify.actor/mcp \
  --header "Authorization: Bearer ${APIFY_TOKEN}"
```

## When to Use

- Auditing outbound email deliverability and spoofing posture (MX provider, SPF, DMARC policy, BIMI, 9 common DKIM selectors, CAA, A–F grade) without touching the target website.
- Profiling live website technology stacks (160+ frameworks, CMS, CDN, payments, analytics), HTTP security header grades, and active vs. historical DNS SaaS vendor footprints (65+ vendors).
- Checking domain age, registrar, and expiry via GDPR-safe RDAP (personal registrant WHOIS contacts are stripped) and verifying pinned-IP SSL/TLS certificate expiry and chain health.
- Running vendor third-party risk management (TPRM) deep OSINT combining BGP/ASN cloud host classification (RIPEstat) and Certificate Transparency subdomain exposure (CertSpotter).
- Benchmarking 2 to 10 prospect or vendor domains side-by-side.

## MCP Tools

Parameters accept either camelCase (`includeDkimSelectors`) or snake_case (`include_dkim_selectors`).

### 1. `audit_email_deliverability_dns`
DNS-only audit via DNS-over-HTTPS: MX/email provider, SPF, DMARC, BIMI, 9 DKIM selectors, CAA, and 65+ SaaS TXT verification records. Also available at `POST /api/v1/dns-email-audit`.

- `domain` (`string`, **required**): Target domain or URL (e.g. `"stripe.com"`).
- `includeDkimSelectors` (`boolean`, default `true`): Probe 9 common DKIM selector TXT records.

### 2. `inspect_domain_techstack`
Core live domain profile: HTTP/HTML website tech stack (160+ signatures), security headers grade, DNS/SaaS/email-auth, GDPR-safe RDAP domain age, and direct pinned-IP TLS certificate audit. Also available at `POST /api/v1/inspect-domain`.

- `domain` (`string`, **required**): Target domain or URL (e.g. `"linear.app"`).
- `includeDkimSelectors` (`boolean`, default `false`): Optionally probe 9 common DKIM selectors.

### 3. `inspect_domain_deep_osint`
Full commercial-clean vendor TPRM OSINT profile: Core profile plus RIPEstat BGP/ASN network ownership and CertSpotter Certificate Transparency subdomain exposure. Also available at `POST /api/v1/inspect-deep-osint`.

- `domain` (`string`, **required**): Target domain or URL.
- `includeDkimSelectors` (`boolean`, default `false`): Optionally probe 9 common DKIM selectors.

### 4. `batch_compare_domains`
Side-by-side comparison matrix for 2 to 10 domains across tech stack, email provider, DMARC enforcement, SaaS TXT overlap, TLS expiry, and RDAP age. Also available at `POST /api/v1/compare-domains`.

- `domains` (`string[]`, **required**, 2–10 items): Domains to compare (e.g. `["stripe.com", "linear.app"]`).
- `includeDkimSelectors` (`boolean`, default `false`): Optionally probe 9 common DKIM selectors per domain.

## Pricing Transparency (Apify Pay-Per-Event)

Billed through your Apify account with up to 35% volume tier discounts on higher Apify plans. **Invalid domains, NXDOMAIN, and SSRF-blocked hosts cost $0.** If both HTTP and TLS probes fail on a core profile, billing automatically downgrades to DNS-only (`$0.003`).

| Event | Price | Applies To |
|---|---:|---|
| `domain-dns-email-audit` | `$0.003` / domain | `audit_email_deliverability_dns` (or automatic DNS-only fallback) |
| `domain-core-profile` | `$0.006` / domain | `inspect_domain_techstack`, base of `inspect_domain_deep_osint`, and per valid domain in `batch_compare_domains` |
| `domain-deep-osint-addon` | `+$0.010` / domain | Additive charge on `inspect_domain_deep_osint` **only** when both BGP/ASN and CertSpotter CT succeed (waived on upstream 429/errors) |

Free Apify accounts include up to 5 MCP calls per 24-hour window (and up to 25 preview domains per batch run); any paid Apify plan unlocks full quotas.

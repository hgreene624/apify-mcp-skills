---
name: pdf-table-json
description: Connect to and use the hosted Zero-LLM PDF Table & Document to JSON, CSV & Markdown MCP server on Apify. Use when extracting structured tables from digital or scanned PDFs (built-in local OCR; invoices, financial reports, 10-K schedules, research papers, statements) without LLM hallucinations, reconstructing horizontal and vertical merged cells (colspan/rowspan), stitching multi-page continuation tables, producing reading-order Markdown, heading-grouped RAG sections, or formula-safe CSV, or preflighting PDF page count, encryption, and scanned-page ratio from a public URL or Base64 upload.
---

# PDF Table & Document to JSON, CSV & Markdown MCP

Hosted Streamable HTTP MCP server for deterministic, zero-LLM PDF table extraction from digital and scanned PDFs (built-in local RapidOCR ONNX, Apache-2.0, no external OCR API) with merged-cell reconstruction, multi-page table stitching, reading-order Markdown, heading-grouped RAG sections, and spreadsheet-safe CSV.

- **Streamable HTTP Endpoint:** `https://hgreene624--pdf-table-json.apify.actor/mcp`
- **Apify Store:** `https://apify.com/hgreene624/pdf-table-json`
- **Official MCP Registry:** `io.github.hgreene624/pdf-table-json`
- **Glama Connector:** `https://glama.ai/mcp/connectors/io.github.hgreene624/pdf-table-json`
- **Protocol Versions:** `2025-03-26`, `2025-06-18`

## Connection Configuration

Requires an Apify API token passed via `Authorization: Bearer ${APIFY_TOKEN}`.

```json
{
  "mcpServers": {
    "pdf-table-json": {
      "type": "streamable-http",
      "url": "https://hgreene624--pdf-table-json.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_TOKEN}"
      }
    }
  }
}
```

For Claude Code CLI:

```bash
claude mcp add --transport http pdf-table-json \
  https://hgreene624--pdf-table-json.apify.actor/mcp \
  --header "Authorization: Bearer ${APIFY_TOKEN}"
```

## When to Use

- Extracting numeric/financial tables from digital PDFs (invoices, 10-K/10-Q filings, bank statements, price lists, research papers) where vision-LLM hallucinations are unacceptable.
- Rebuilding complex `colspan`/`rowspan` merged header and body cells and stitching multi-page tables while deduplicating repeated headers.
- Converting digital PDFs into reading-order Markdown, heading-grouped RAG chunks (`sections`), and formula-sanitized CSV for Excel/Sheets/SQL ingestion.
- Extracting tables from scanned image-only PDFs (scanned invoices, faxed statements): `ocr_mode: "auto"` (default) OCRs scanned pages locally inside the worker; `"force"` OCRs every page; `"off"` skips scanned pages.
- Processing private or password-protected PDFs directly via `base64_pdf` and optional `pdf_password` without hosting files publicly.
- Preflighting an unknown PDF with `inspect_pdf_metadata` first to verify page count, encryption, scanned-image ratio, and estimated extraction cost.

## MCP Tools

**Important:** This server uses strict `snake_case` parameter names (`extra="forbid"`). Provide **exactly one** of `url` or `base64_pdf` on every call. Standby MCP limits per call: up to 25 pages, 10 MB decoded file size, 40s timeout (use Apify Batch mode for PDFs up to 500 pages / 50 MB).

### 1. `inspect_pdf_metadata`
Fast isolated preflight returning total page count, encryption status, digital vs. scanned image ratio, document outline/bookmarks, and estimated extraction cost without full table parsing.

- `url` (`string`, optional): Direct public `http(s)` URL to a PDF.
- `base64_pdf` (`string`, optional): Base64-encoded PDF bytes (`<= 10 MB` decoded).
- `file_name` (`string`, optional): Display-only filename.
- `pdf_password` (`string`, optional): Password for encrypted PDFs (unlocked in memory only; never logged).

### 2. `extract_pdf_tables`
Extract structured tables from a PDF URL or Base64 payload with merged-cell reconstruction, multi-page stitching, confidence scores, key-value records, Markdown, and optional CSV.

- `url` (`string`, optional) or `base64_pdf` (`string`, optional): **Exactly one required.**
- `file_name` (`string`, optional): Display-only filename.
- `pdf_password` (`string`, optional): Optional password for encrypted PDFs.
- `page_range` (`string`, default `""`): Optional 1-indexed pages/ranges, e.g. `"1-5,10"`.
- `table_strategy` (`"auto" | "lattice" | "stream" | "hybrid"`, default `"auto"`): Table detection strategy.
- `ocr_mode` (`"auto" | "force" | "off"`, default `"auto"`): Built-in local OCR for scanned pages. `auto` OCRs only scanned pages, `force` OCRs every page, `off` skips scanned pages.
- `stitch_multipage_tables` (`boolean`, default `true`): Stitch continuation tables across pages.
- `fill_merged_cells` (`"lattice_only" | "never" | "aggressive"`, default `"lattice_only"`): Merged-cell fill policy.
- `merged_cell_mode` (`"repeat" | "first_only"`, default `"repeat"`): Representation of spanned cells across rows.
- `header_separator` (`string`, default `" > "`): Separator for flattened multi-row headers.
- `parse_numbers` (`boolean`, default `false`): Opt-in column-locale numeric parsing.
- `normalize_unicode` (`"ligatures_only" | "nfkc"`, default `"ligatures_only"`): Unicode normalization mode.
- `markdown_table_format` (`"gfm" | "html" | "auto_html_on_merge"`, default `"gfm"`): Markdown table rendering.
- `min_confidence` (`number`, default `0.35`, range `0.0–1.0`): Minimum table confidence threshold.
- `include_raw_grid` (`boolean`, default `false`): Include lossless unfilled `raw_grid`.
- `include_csv` (`boolean`, default `false`): Include formula-sanitized CSV string per table.
- `strip_running_headers_footers` (`boolean`, default `true`): Remove repeating page headers/footers.
- `sanitize_csv_formulas` (`boolean`, default `true`): Neutralize spreadsheet formula prefixes (`=`, `+`, `-`, `@`).
- `max_pages` (`integer`, default `25`, range `1–25`): Maximum pages to extract in one MCP call.

### 3. `extract_pdf_document`
Extract structured tables **plus** full reading-order document Markdown, heading-grouped RAG `sections[]`, and document metadata. Also available at `POST /v1/extract`.

- Accepts all `extract_pdf_tables` parameters above, plus:
- `include_markdown` (`boolean`, default `true`): Include full reading-order document Markdown.
- `include_sections` (`boolean`, default `true`): Include heading-grouped RAG `sections[]`.

## Pricing Transparency (Apify Pay-Per-Event)

Billed through your Apify account with up to 60% volume tier discounts on higher Apify plans. Scanned pages are OCR'd locally and billed only when OCR extracts text; `ocr_mode: "off"` skips them at `$0`.

| Event | Price | Applies To |
|---|---:|---|
| `pdf-document-processed` | `$0.005` / call | `inspect_pdf_metadata` flat preflight fee (or per PDF in Batch mode) |
| `mcp-extract-call` | `$0.010` / call | Base fee for `extract_pdf_tables` or `extract_pdf_document` via MCP/REST |
| `pdf-page-extracted` | `$0.001` / page | Per digital text page extracted |
| `pdf-page-ocr-extracted` | `$0.005` / page | Per scanned page extracted via built-in local OCR (`$0` when `ocr_mode: "off"` or on OCR failure) |

Free Apify accounts include up to 5 MCP calls per 24-hour window (up to 25 pages / 10 MB per call); any paid Apify plan unlocks full quotas.

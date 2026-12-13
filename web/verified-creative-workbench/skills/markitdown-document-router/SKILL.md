---
name: markitdown-document-router
description: Use Microsoft MarkItDown selectively to convert text-oriented PDF, Word, PowerPoint, Excel and other supported formats to Markdown for low-token analysis, while preserving layout-critical originals.
---
# MarkItDown document conversion and cost routing

Official repository: https://github.com/microsoft/markitdown
Verify current official documentation, package metadata, license and format support before installing. This is a workflow skill, NOT the installed Python package or a live MCP connection.

## Selection
- Prefer conversion for primarily textual PDFs, DOCX, PPTX, XLSX, and supported files where headings and paragraphs matter more than exact visual layout.
- Preserve and inspect original PDFs for genealogy with vertical Hanja, uncertain OCR, figures, images, footnotes, charts, tables, equations, forms, contracts and layout-dependent interpretation. Do not use Markdown as sole evidence for these.
- For large documents, convert once, cache results, send only needed sections to Claude/Codex, and retain source-page references. Compare conversion output against originals before trusting.
- For spreadsheet analysis, retain native cell types, formulas and formatting where relevant; Markdown is a lossy interchange format.
- Never overwrite original. Store output in a distinct .md path.

## Install and run (only with authorization and an actual terminal)
Check Python version and official instructions. Example shell:
python -m pip install 'markitdown[all]'
markitdown input.pdf > output.md
Use a dedicated virtual environment where possible. Pin versions for repeatability. `[all]` may add many optional dependencies; prefer narrow extras for limited needs when documented.
Check exit status, encoding, file size and meaningful text before declaring success. PDF with embedded scanned images may require OCR tools.

## MCP and Claude
Do not assert MarkItDown MCP or Claude Code integration is active until installed, configured, authorized and tested. Confirm actual server entry point and transport in official docs; avoid invented configuration.

## Cost and safety
No universal claim that PDF input always costs 2x or that a specific per-page token range applies to all Claude models. Compare actual token counts if available. Do not upload private genealogical documents to unapproved external services. No automatic installation, network access, or paid API usage.

## Project routing
Genealogy: use only as optional text extraction; retain originals and verify person boundaries.
KAKABA: convert text-heavy manuals to Markdown and select relevant sections for HTML content updates; preserve source data and multilingual fidelity.
Translation: preserve paragraph structure and verify against original, especially LDS official scripture quotes.
Reports/PPT: use extracted text as drafting aid, verify figures, charts and speaker notes from source.

Report installed status, converted files, source verification, actual tests and token savings only when measured.

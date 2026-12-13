# Handwriting AI MCP Server

Official remote Model Context Protocol (MCP) server for [Handwriting AI](https://handwriting-ai.com/en) — a browser-based **text to handwriting** converter built around exclusive real handwriting fonts across multiple languages, built-in letterform variants and realism controls, custom photo paper, handwritten LaTeX formulas, and handwritten tables.

- **Website**: https://handwriting-ai.com/en
- **Text to Handwriting Converter**: https://handwriting-ai.com/text-to-handwriting-converter
- **Remote MCP Endpoint (Streamable HTTP)**: `https://handwriting-ai.com/mcp`
- **MCP Registry ID**: `com.handwriting-ai/handwriting-mcp`
- **Auth**: None required (free, read-only public tools)

---

## Why Handwriting AI

Most text-to-handwriting tools apply a handful of uniform open-source fonts to a flat page. Handwriting AI focuses on realistic handwritten pages:

- **Exclusive real handwriting fonts across 13+ languages** (English, German, Spanish, French, Italian, Portuguese, Turkish, Russian, Arabic, Hindi, Chinese, Japanese, Korean), continuously expanding.
- **Realism controls and built-in letterform variants**: exclusive handwriting fonts include alternate letterforms and Shuffle variation so repeated letters do not look identical, plus baseline jitter, ink variation, and page texture.
- **Custom photo paper**: write naturally onto built-in photographed notebooks or upload photos of your own physical notebook, exam pad, or stationery.
- **Handwritten LaTeX formulas and tables**: format notes with headings, lists, handwritten tables, LaTeX math/science formulas, highlighter, custom images, and freehand markup.
- **Watermark-free exports**: export JPEG, multi-page ZIP, or print-ready PDF (Free plan includes 6 monthly watermark-free export credits at 150 DPI).

> **Product boundary**: Creating an installable personal TTF font from a photo of your own handwriting belongs to the separate product [FontKind AI](https://font.handwriting-ai.com) (with its own credits and subscription). Finished FontKind AI fonts can be previewed and used in Handwriting AI with the same account.

---

## Available Tools

All tools are read-only (`readOnlyHint: true`, `idempotentHint: true`).

| Tool | Description |
| --- | --- |
| `list_handwriting_fonts` | Browse and filter built-in fonts by origin (`original` exclusive real handwriting vs `open-source`), language (13+ languages), and style (`print`, `cursive`, `casual`, `messy`, etc.), returning descriptions and live converter preview URLs. |
| `get_realism_and_paper_options` | Inspect realism controls, built-in letterform variants, 16 fixed paper styles, 14 page sizes, ink colors, photo paper options, and rich formatting (LaTeX formulas, tables, images, PDF/DOCX import). |
| `prepare_handwriting_document` | Analyze user text (language, LaTeX formulas, tables, estimated page count), recommend an exclusive handwriting font and realism setup, and return a **pre-filled converter URL** (`https://handwriting-ai.com/text-to-handwriting-converter?text=...&font=...`). |
| `plan_custom_photo_paper` | Practical shooting and lighting checklist for writing onto your own photographed notebook, grid sheet, or greeting card. |
| `build_practice_worksheet` | Plan printable handwriting, cursive, name tracing, letter tracing, or weekly spelling practice worksheet packets (with free answer keys). |

---

## Quick Setup

### Cursor / Windsurf / Generic MCP JSON Config

```json
{
  "mcpServers": {
    "handwriting-ai": {
      "type": "http",
      "url": "https://handwriting-ai.com/mcp"
    }
  }
}
```

### VS Code (`mcp.json`)

```json
{
  "servers": {
    "handwriting-ai": {
      "type": "http",
      "url": "https://handwriting-ai.com/mcp"
    }
  }
}
```

### Quick Test via `curl`

```bash
curl -X POST https://handwriting-ai.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

---

## Links

- Homepage: https://handwriting-ai.com/en
- Text to Handwriting Converter: https://handwriting-ai.com/text-to-handwriting-converter
- Spelling Worksheet Generator: https://handwriting-ai.com/spelling-worksheet-generator
- Personal Handwriting Font Maker (separate product): https://font.handwriting-ai.com
- Contact: support@handwriting-ai.com

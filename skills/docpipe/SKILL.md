---
name: docpipe
description: Parse PDFs, scans, images, DOCX and text files into clean Markdown or page-level JSON, locally, with page numbers and bounding boxes for citations. Use when the user wants to read, extract, summarize, search or quote a document file, pull tables out of a PDF, OCR a scan, or prepare documents for RAG.
---

# Docpipe

Docpipe runs on the user's machine. Files are never uploaded anywhere.

## Setup (once)

Check whether it is installed:

```bash
docpipe --help
```

If the command is missing, install it with the PDF extra:

```bash
pip install "docpipe-core[pdf]"
```

Add the other extras only when they are needed:

- `docpipe-core[docx]` for Word files
- `docpipe-core[ocr]` for scans and images. This also needs the Tesseract binary (`brew install tesseract` or `apt install tesseract-ocr`).
- `docpipe-core[all]` for everything

## Usage

```bash
docpipe <file> --format markdown   # readable text and tables
docpipe <file> --format json --pretty   # structure, pages, bboxes
docpipe <file> --format text       # plain text only
docpipe <file> --ocr force         # scan or image-only PDF
docpipe <file> --ocr off           # skip OCR
```

Choose the format for the task:

- **Summarize, answer questions or rewrite:** use `markdown`.
- **Cite sources, extract fields, process tables or validate data:** use `json`.
- **Large files:** write the output to a file (`> out.json`) and read only the pages you need, instead of loading everything into context.

## Reading the JSON

- `pages[]` are 1-based. `pages[].elements` holds the blocks in reading order (multi-column layouts are handled).
- Each block has `type` (`text` or `table`), `page` and `bbox` = `[x0, y0, x1, y1]` in PDF points, with the origin at the top left.
- Each table cell carries its own `page` and `bbox`. Fragments of one table that runs across pages share a `table_id` and are linked by `continued_from_previous_page` / `continues_on_next_page`.
- `bbox` is `null` for DOCX, plain text and OCR'd images. Never cite a location when `bbox` is null.
- Check `warnings` in the output. If it mentions missing OCR or a missing backend, tell the user which extra to install.

## Citing

When answering from a document, quote the text and give the page, for example "(p. 3)". Only add a region when `bbox` is present.

## Do not

- Do not send document contents to any external service unless the user asks you to.
- Do not invent text that the parser did not return. If a page comes back empty, say so and suggest `--ocr force`.

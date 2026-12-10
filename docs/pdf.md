# Output: the PDF

By default `<yaml-name>.pdf` is written next to the YAML file; use `-o` to choose name and location.

## What it contains

- A **PDF/A-3b** file in an invoice layout (header with seller, recipient, billing period, line table, totals, payment term, signature, footer with IBAN and bank).
- The **XML is embedded** (attachment `factur-x.xml`). E-invoice software reads the XML, people read the PDF.
- Metadata (title "Rechnung <number>", author = seller).

## How it is produced

1. reportlab draws the PDF (font: Helvetica Neue, else Arial, else Vera).
2. Ghostscript converts it to PDF/A-3b (ICC profile `default_rgb.icc` from Ghostscript).
3. The `factur-x` library embeds the XML and checks it against the XSD.

## Validating

```bash
erechnung --validate-pdf invoice.pdf
```

This checks XSD, EN 16931 Schematron and PDF/A.
A PDF that was not produced by `erechnung` (for example a Numbers export) is invalid here, because it is neither PDF/A-3 nor contains XML.

The embedded XML can be extracted, see [XML](xml.md).

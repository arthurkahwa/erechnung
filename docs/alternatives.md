# Alternative output formats for the PDF

`erechnung` always produces a PDF/A-3b with embedded XML. That is the format a ZUGFeRD e-invoice needs. The following variations are possible.

## 1. Different name or folder

```bash
erechnung invoice.yaml -o ~/Invoices/2026/INV-2026-11.pdf
```

## 2. The XML on its own

The XML can be used standalone, for example to upload it to a portal:

```bash
erechnung invoice.yaml --xml
```

The PDF is still created; the XML is written next to it as `<name>.xml`.

## 3. A different look for the PDF

The layout lives in the `render_pdf` function in the script (reportlab). Fonts, spacing, footer and logo can be changed there. The signature can be changed without touching code, using `--signature image.png` or `signature_image:` in the YAML.
After any change, `erechnung --validate-pdf` must still report "VALID".

## 4. Using your own PDF (embedding only the XML)

If you already have a finished PDF (for example from Numbers or Word), you can embed the XML from `--xml` with the `facturx-pdfgen` program of the `factur-x` library. The PDF must be PDF/A-3 beforehand; Ghostscript can do the conversion (see `to_pdfa3` in the script). This route has not been tested here. Afterwards check with `erechnung --validate-pdf`.

## 5. No PDF/A, no XML

A plain PDF without embedded XML is not an e-invoice and is not produced by the script.

# Output: the XML

The XML is embedded in the PDF. To save it as a separate file:

```bash
erechnung invoice.yaml --xml     # additionally writes invoice.xml next to the PDF
```

## Format

- UN/CEFACT **Cross Industry Invoice (CII)**, **EN 16931** profile (`urn:cen.eu:en16931:2017`, "COMFORT" in ZUGFeRD).
- Compatible with ZUGFeRD 2.0.1 and later, and Factur-X.
- Amounts with two decimal places, dates in format `102` (`YYYYMMDD`).
- It is not the XRechnung (UBL) syntax and has no XRechnung Leitweg profile; whether a recipient portal accepts CII / EN 16931 has to be checked there.

## Validating

```bash
erechnung --validate-xml invoice.xml
```

This checks XSD and EN 16931 Schematron; the output names every violated rule with its identifier (for example `BR-CO-26`).

## Extracting the XML from a PDF

The `factur-x` library ships a command-line program for this (not tested here):

```bash
uvx --from factur-x facturx-pdfextractxml invoice.pdf
```

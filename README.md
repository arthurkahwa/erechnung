# erechnung

Command-line tool that turns a **YAML file** into an **e-invoice in ZUGFeRD / Factur-X format** (EN 16931 profile).
The result is a **PDF/A-3b** with an embedded **CII XML**, automatically validated with Mustang (XSD, EN 16931 Schematron, PDF/A).

## What the script does

1. Reads the YAML and checks required fields, the IBAN and the arithmetic (lines, VAT, totals).
2. Checks the invoice number. If it is missing, invalid or already used, the next free number is inserted automatically and written back to the YAML after successful validation.
3. Generates the XML (UN/CEFACT CII, EN 16931 profile).
4. Draws the PDF with reportlab, converts it to PDF/A-3b with Ghostscript and embeds the XML (`factur-x` library).
5. Validates the result with Mustang.

A number is only assigned after successful validation. The number list lives in `~/.config/erechnung/numbers.json`. Optional MongoDB support is disabled in this copy, see [MongoDB](docs/mongodb.md).

## Installing the prerequisites (macOS)

| Component | Purpose | Installation |
|---|---|---|
| [uv](https://docs.astral.sh/uv/) | runs the script and installs its Python packages (`pyyaml`, `lxml`, `reportlab`, `factur-x`) automatically | `brew install uv` |
| Ghostscript (`gs`) | conversion to PDF/A-3b | `brew install ghostscript` |
| Java (JRE 11+) | Mustang validation | `brew install openjdk` |
| Mustang CLI | validation | downloaded on first run to `~/.local/share/erechnung/Mustang-CLI.jar` |
| Signature (optional) | PNG shown on the invoice | `~/.config/erechnung/signature.png` or `--signature` |

Without Java the script still runs, but only the `factur-x` library's XSD check is performed and the exit code is 3.

## Installing the prerequisites (Windows)

Not tested. The script was written and run on macOS; the steps below follow the tools' own Windows packages.

In PowerShell:

```powershell
winget install astral-sh.uv                    # uv
winget install ArtifexSoftware.GhostScript     # Ghostscript
winget install EclipseAdoptium.Temurin.21.JRE  # Java
```

Mustang is downloaded on first run to `%USERPROFILE%\.local\share\erechnung\Mustang-CLI.jar`. This needs `curl`, which ships with Windows 10 and 11.

Things to know:

- The script looks for an executable called `gs`, but Ghostscript for Windows installs `gswin64c.exe`. Put a copy named `gs.exe` next to it (in `C:\Program Files\gs\gs<version>\bin`) and add that folder to `PATH`.
- The `#!` line does not work on Windows. Run the script through uv: `uv run erechnung invoice.yaml`.
- Fonts: the Helvetica/Arial lookup uses macOS paths and falls back to the Vera font bundled with reportlab, so the layout differs from macOS.
- The Ghostscript ICC profile (`default_rgb.icc`) is searched in a `share\ghostscript` folder next to Ghostscript's `bin` folder; on Windows this may need adjusting in `to_pdfa3`.

## Installing the prerequisites (Linux)

Not tested. The steps below are for Debian and Ubuntu; use your distribution's equivalent packages elsewhere.

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh      # uv
sudo apt install ghostscript default-jre-headless curl
```

Mustang is downloaded on first run to `~/.local/share/erechnung/Mustang-CLI.jar`.

Things to know:

- The scripts in `~/.local/bin` work as on macOS (see "Install the script" below); make sure `~/.local/bin` is on your `PATH`.
- Fonts: the Helvetica/Arial lookup uses macOS paths and falls back to the Vera font bundled with reportlab, so the layout differs from macOS.
- The Ghostscript ICC profile (`default_rgb.icc`) is searched under `<prefix>/share/ghostscript`, for example `/usr/share/ghostscript`. If your distribution keeps it elsewhere (for example `/usr/share/color/icc/ghostscript`), adjust `to_pdfa3` in the script.

## Installing the script

On macOS and Linux:

```bash
git clone <this-repo>
cd erechnung
mkdir -p ~/.local/bin
cp erechnung ~/.local/bin/erechnung   # or: ln -s "$PWD/erechnung" ~/.local/bin/erechnung
chmod +x ~/.local/bin/erechnung
```

`~/.local/bin` must be on your `PATH`.
On Windows run `uv run erechnung invoice.yaml` from the repository folder, or give the full path to the script.
All console messages and `--help` are in English. The text printed on the invoice itself (PDF and XML, e.g. "Rechnungsnummer", "Zahlbar ohne Abzug bis") stays German, because the invoice goes to a German recipient.

## Usage

```bash
erechnung --create-yaml                       # create a scaffold: Rechnung.<YYYY.MM>.yaml in the current folder
erechnung --create-yaml path/invoice.yaml     # scaffold at another location
erechnung invoice.yaml                        # generate the PDF and validate it
erechnung invoice.yaml -o output.pdf          # different name / location
erechnung invoice.yaml --xml                  # additionally save <name>.xml
erechnung invoice.yaml --check-only           # only check the YAML, write nothing
erechnung invoice.yaml --no-mustang           # skip Mustang validation
erechnung --validate-pdf file.pdf             # validate an existing PDF
erechnung --validate-xml file.xml             # validate an existing XML
```

Exit codes: `0` ok, `1` errors in the YAML, `2` file missing / already exists, `3` Mustang or Java unavailable, `4` validation failed.

## Documentation

- [Input: the YAML file](docs/yaml.md)
- [Output: the PDF](docs/pdf.md)
- [Output: the XML](docs/xml.md)
- [Alternative output formats for the PDF](docs/alternatives.md)
- [MongoDB number list (disabled)](docs/mongodb.md)
- [Example YAML](examples/rechnung.beispiel.yaml)

## Notes

- Seller identifier: rule BR-CO-26 requires a VAT ID (`tax_registration.vat_id`), a seller identifier (`seller.id`) or a legal registration identifier. The tax number alone is not enough. Without a VAT ID, set `seller.id` (for example to the tax number).
- The sample data in this repository is fictional.

## License

[MIT](LICENSE)

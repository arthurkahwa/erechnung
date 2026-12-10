# Input: the YAML file

All values live under the key `invoice:`.
`erechnung --create-yaml` creates a scaffold; a complete example is in [`examples/rechnung.beispiel.yaml`](../examples/rechnung.beispiel.yaml).
The numbers in brackets (BT-…) are the field numbers of the EN 16931 standard.

## Header

| Key | Required | Meaning |
|---|---|---|
| `number` | no | Invoice number (BT-1), format `YYYYMMDD-####` (at least 4 digits). Empty or `auto`: next free number, date = end of the billing period. Invalid or already used: replaced automatically. |
| `issue_date` | yes | Invoice date (BT-2) |
| `type_code` | yes | `"380"` = invoice (BT-3) |
| `currency` | yes | e.g. `EUR` (BT-5) |
| `buyer_reference` | yes | Buyer reference / order (BT-10) |
| `billing_period.start`, `.end` | yes | Billing period (BT-73, BT-74) |
| `signature_image` | no | Path to the signature (PNG); default `~/.config/erechnung/signature.png` |

## `seller`

| Key | Required | Meaning |
|---|---|---|
| `id` | see below | Seller identifier (BT-29) |
| `name`, `address.street/postal_code/city/country` | yes | Name and address |
| `tax_registration.tax_number` | yes | Tax number (BT-32) |
| `tax_registration.vat_id` | see below | VAT ID (BT-31) |
| `contact.phone`, `contact.email` | yes | Contact |
| `payment.iban` | yes | IBAN, checksum is verified (BT-84) |
| `payment.bank_name` | yes | shown in the PDF footer |
| `payment.terms_days` | no | Payment term in days, default 7 |
| `payment.due_date` | no | Fixed due date, takes precedence over `terms_days` |

At least one of `seller.id` and `tax_registration.vat_id` must be set, otherwise validation fails (rule BR-CO-26).

## `buyer`

`name`, `contact_name` (attention of), `contact_mail`, `address.street/postal_code/city/country` are required.
`cc_mail` is optional.

## `lines`

Per line:

| Key | Required | Meaning |
|---|---|---|
| `id` | yes | Running number as text |
| `name` | yes | Title |
| `description` | no | Details; separate parts with `;` |
| `quantity` | yes | Quantity |
| `unit_code` | yes | UN/ECE unit, `C62` = piece, `HUR` = hour |
| `unit_price` | yes | Net unit price |
| `line_net` | yes | Quantity × unit price |
| `vat_category` | yes | `S` (standard), `Z`, `E`, `AE`, `K`, `G`, `O`, `L`, `M` |
| `vat_rate` | yes | VAT rate in percent; only `0` for `Z`, `E`, `AE`, `K`, `G`, `O` |

## `totals`

`net`, `vat_rate`, `vat_amount`, `gross`. The script recalculates them and reports any deviation as an error.

# blood-invoice

`blood-invoice` turns an invoice written as JSON into a clean, printable PDF. It's one small native binary written in [Blood](https://github.com/anomalyco/blood). It calculates line totals, subtotal, tax and total in exact decimal arithmetic, and refuses invalid input with a non-zero exit status and a message that names the bad field.

It doesn't use a browser, a network connection, an account or any hosted service. The PDF uses the standard Helvetica fonts that every PDF reader has, so nothing is embedded or fetched, and the same JSON always gives the same PDF bytes.

![A rendered sample invoice](docs/sample-invoice.png)

> [!WARNING]
> **Blood is pre-alpha.** The language and its standard library change between releases with no backward compatibility before 1.0. This project is built and tested with **Blood 0.0.24**, pinned in `package.blood`. Treat this tool as early software too.

## Build

You need Linux x86-64 (glibc 2.27+, a Haswell/Zen or newer CPU) or macOS 15+ on Apple Silicon, plus Clang 16 or newer.

```sh
# Install the Blood toolchain (see https://github.com/anomalyco/blood for details).
curl -fsSL -o install.sh https://raw.githubusercontent.com/anomalyco/blood/v0.0.24/tools/install/install.sh
sh install.sh --version 0.0.24
export PATH="$HOME/.blood/bin:$PATH"

git clone https://github.com/coreyhaines31/blood-invoice && cd blood-invoice
blood pkg fetch                       # the test-only `pdf` package, verified against package.lock
blood test                            # unit tests
blood build -o build/blood-invoice    # native binary
```

`package.blood` pins `toolchain: "0.0.24"`, so a different installed Blood version switches to (or asks to download) 0.0.24 before building.

## Run

```sh
build/blood-invoice fixtures/basic.json invoice.pdf
# wrote invoice.pdf
# invoice INV-1001: 3 items, subtotal USD 3,864.88, tax USD 318.85, total USD 4,183.73

build/blood-invoice --check fixtures/basic.json   # validate and print totals, write nothing
```

| Exit status | Meaning |
|---|---|
| 0 | Success |
| 1 | Invalid invoice: malformed JSON, a missing or unknown field, a bad value. Nothing is written. |
| 2 | Usage error |
| 3 | The input couldn't be read or the output couldn't be written |

Errors go to stderr, such as `error: in.json: items[1].quantity: must be greater than zero`. The PDF is written atomically, so a failed run never leaves a half-written file.

## Input format

```json
{
  "invoice_number": "INV-1001",
  "issue_date": "2026-12-01",
  "due_date": "2026-12-31",
  "currency": "USD",
  "seller": {
    "name": "Northwind Studio LLC",
    "address": ["100 Market Street, Suite 4", "San Francisco, CA 94105"],
    "email": "billing@northwind.example",
    "tax_id": "12-3456789"
  },
  "buyer": { "name": "Contoso Coffee Co.", "address": "22 Bean Avenue\nPortland, OR 97201" },
  "items": [
    { "description": "Website redesign", "quantity": 1, "unit_price": 2500.00 },
    { "description": "Consulting hours", "quantity": 7.5, "unit_price": "150" }
  ],
  "tax": { "label": "Sales tax", "rate": 8.25 },
  "notes": "Payment by bank transfer within 30 days.",
  "page_size": "Letter"
}
```

| Field | Required | Rules |
|---|---|---|
| `invoice_number` | yes | Up to 40 bytes |
| `issue_date`, `due_date` | yes | Real calendar dates as `YYYY-MM-DD`; the due date can't be before the issue date |
| `currency` | yes | Three capital letters (ISO 4217). Sets the decimal places: 2 for most, 0 for JPY, KRW and others, 3 for KWD, BHD and others |
| `seller`, `buyer` | yes | `name` is required. Optional `address` (string with line breaks, or array of lines), `email`, `phone`, `tax_id` |
| `items` | yes | 1 to 1,000 items, each with `description`, `quantity` (above zero, up to 3 decimal places) and `unit_price` (zero or more, no more decimal places than the currency has) |
| `tax` | no | `rate` is a percentage from 0 to 100 with up to 3 decimal places; `label` defaults to `Tax` |
| `notes` | no | Free text; line breaks are kept |
| `page_size` | no | `Letter` (default) or `A4` |

Numbers can be JSON numbers or strings (`12.5` or `"12.50"`). They're read from their exact digits, never through floating point. Unknown fields and repeated keys are refused, so a typo like `tax_rate` fails loudly instead of being ignored.

### How totals are calculated

1. Each line amount is quantity × unit price, rounded half up to the currency's minor unit.
2. The subtotal is the sum of the rounded line amounts.
3. Tax is subtotal × rate, rounded half up.
4. The total is subtotal + tax.

## Tests

- `blood test` runs the unit tests. They check parsing and rounding against hand-computed totals, refuse every file in `fixtures/invalid/`, and read every rendered PDF back with Blood's own `pdf` package. That checks the header, cross-reference table, page tree and content streams, and confirms the totals appear in the page text. Other tests check that each xref offset points at its object, that different invoices give different files, and that the same invoice gives identical bytes.
- `tests/e2e.sh build/blood-invoice` runs the built binary on the fixtures, validates each PDF with `qpdf --check`, reads its text with poppler's `pdftotext`, and checks exit codes. It needs `qpdf` and `poppler-utils`.

All tests use the local files in `fixtures/`. None touch the network.

CI (`.github/workflows/ci.yml`) installs Blood 0.0.24, fetches packages, and runs the unit tests, `blood check`, `blood lint`, a build and the end-to-end script.

## Limits of v1

- **Text is WinAnsi only.** English and most Western European text prints correctly (é, ü, ß, €, curly quotes). Characters outside Windows-1252, such as CJK, Cyrillic, Greek or emoji, print as `?`. Fixing that needs an embedded Unicode font.
- **One tax rate on the whole invoice.** There are no per-line tax rates, compound taxes, discounts, credits, negative lines, shipping lines or partial payments.
- **No branding.** There's no logo, color theme or custom font, and the layout is fixed.
- **No currency symbols.** Amounts show the ISO code, such as `USD 1,234.50`, with comma thousands separators and a period for decimals, whatever the locale.
- **Widths outside ASCII are estimates.** Accented letters use approximate widths when wrapping text, so a line of accented capitals can sit slightly off.
- **Limits on size:** up to 1,000 items, 2,000 bytes per text field, and amounts that fit in 64-bit integers.
- **Plain output.** The PDF is uncompressed PDF 1.4 with no PDF/A conformance, tagging for screen readers, signatures or e-invoicing formats such as Factur-X or UBL.

## License

MIT. See [LICENSE](LICENSE).

## Related

If you want a full invoicing app rather than a command-line renderer, [Invoice Command](https://invoicecommand.com/) is a free, open-source invoicing app with PDF export.

## Other Blood primitives

Other small open-source tools in the same set of Blood primitives:

- [blood-analytics](https://github.com/coreyhaines31/blood-analytics): a small self-hosted collector for pageviews and custom events
- [blood-seo-crawler](https://github.com/coreyhaines31/blood-seo-crawler): crawls a site and reports SEO problems
- [blood-forms](https://github.com/coreyhaines31/blood-forms): a single-binary endpoint that stores HTML form submissions
- [blood-links](https://github.com/coreyhaines31/blood-links): a short-link and UTM redirector with click reports
- [blood-email-verifier](https://github.com/coreyhaines31/blood-email-verifier): checks whether an email address can receive mail
- [blood-sitemap](https://github.com/coreyhaines31/blood-sitemap): checks sitemaps and robots.txt, and generates sitemaps
- [blood-structured-data](https://github.com/coreyhaines31/blood-structured-data): checks a page's JSON-LD structured data
- [blood-og-image](https://github.com/coreyhaines31/blood-og-image): writes 1200x630 Open Graph PNG images
- [blood-link-preview](https://github.com/coreyhaines31/blood-link-preview): reads a page's title, description, and Open Graph and Twitter tags
- [blood-uptime](https://github.com/coreyhaines31/blood-uptime): checks a site's status, response time, and TLS certificate expiry
- [blood-webhooks](https://github.com/coreyhaines31/blood-webhooks): stores incoming webhooks and forwards them with retries
- [blood-email-auth](https://github.com/coreyhaines31/blood-email-auth): checks a domain's SPF, DMARC, and DKIM records
- [blood-llms-txt](https://github.com/coreyhaines31/blood-llms-txt): checks that a site's llms.txt exists and has the usual shape

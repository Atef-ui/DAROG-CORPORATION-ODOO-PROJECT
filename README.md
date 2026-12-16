# Darog Corporation — Export Documents for Odoo 18

![Odoo 18](https://img.shields.io/badge/Odoo-18.0-714B67)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB)
![Tests](https://img.shields.io/badge/tests-15-brightgreen)

A custom Odoo 18 app that turns **one export order into the complete back-to-back L/C document set**:
seven bank-ready PDFs, numbered, totalled, printed on the company letterhead and emailed from Odoo.

Built for, and in daily use at, **Darog Corporation**, a Bangladeshi supplier of garment accessories
(poly bags, tissue paper, card board, gum tape) to export garment factories.

---

## The problem

Every export order shipped under a back-to-back Letter of Credit needs the same seven documents, and the bank
rejects the set if one figure disagrees with another:

| # | Document | Printed on letterhead |
|---|---|---|
| 1 | Proforma Invoice | ✅ |
| 2 | Commercial Invoice | ✅ |
| 3 | Bill of Exchange | — |
| 4 | Delivery Challan | ✅ |
| 5 | Packing List | ✅ |
| 6 | Certificate of Origin | — |
| 7 | Transportation document | — |

Typed by hand in Word and Excel, that meant re-entering the same L/C numbers, dates, line items, totals and the
amount in words seven times per order, and tracking invoice numbers per customer in a notebook.

## The solution

Enter the order once. Odoo works out everything else and prints all seven documents from the same data,
so they always agree.

- **Orders** — recipient (L/C opener), buyer, banks, L/C and export L/C numbers and dates, P.O. / styling / booking numbers, weights, and order lines.
- **Automatic invoice numbering** — per recipient, per year (`DC/2026/007`, `DC/CI/2026/007`). A recipient's first year continues from its old paper numbering; every new year restarts at 1. One button renumbers the whole history.
- **Derived dates** — the delivery challan date and delivery date follow from the L/C issuing date.
- **Three kinds of order line** — standard items (L × W), poly bags (L + adhesive × W) and gum tape (rolls or yards). The line type is guessed from the item name, picks which size fields to show, and decides how the line counts in the totals (dozens vs. rolls/yards).
- **Amount in words** — in the exact wording the bank expects: `... DOLLARS & CENTS ... ONLY`.
- **Regulatory numbers on demand** — per order, choose which of the recipient's TIN, BIN, IRC, ERC, Bond Reg, Bank BIN and reference numbers appear on the documents.
- **Profit report** — each order line keeps its own cost price in local currency; Odoo converts it at the company's exchange rate and shows revenue, cost, profit and margin, grouped by recipient, buyer, month or status, with totals.
- **Letterhead** — four documents are printed on the company pad (a PDF letterhead), so printed and emailed copies look identical.
- **Always one page** — long orders are shrunk evenly until the document fits on one page (see below).
- **Send by Email** — one window emails any of the seven PDFs to the customer, To pre-filled, documents ticked, files named like `Commercial Invoice - DC-CI-2026-006.pdf`.
- **PDFs open in a new tab** instead of downloading.

## Screenshots

<!-- Add screenshots taken on a database with demo data, never real customer orders. -->

| Order form | Commercial Invoice (PDF) | Profit report |
|---|---|---|
| ![Order form](docs/screenshots/order-form.png) | ![Commercial Invoice](docs/screenshots/commercial-invoice.png) | ![Profit report](docs/screenshots/profit.png) |

## Technical highlights

What makes this more than a set of QWeb templates:

**One-page auto-fit by binary search** (`DAROG/models/ir_actions_report.py`).
wkhtmltopdf has no "fit to page" option. When a document runs over one page, the module renders it again with a
CSS `zoom` injected into the HTML, and narrows the scale with a bounded binary search: a document spread over *n*
pages fits at roughly 1/*n* to 1/(*n*−1) of its size, so four extra renders find the largest size that fits to
within about 3 %. A 40-line order prints at about 75 %, a 100-line order at about 45 %. Orders that already fit
are rendered once; below 35 % (`MIN_SCALE`) it stays readable and continues on a second page.

**PDF letterhead merge.** After rendering, each page is laid over a fresh copy of `Pad.pdf`, whose crop box is
scaled to cover the page. It runs on PyPDF2 1.x, PyPDF2 2.x and pypdf, all supported by Odoo, and a broken
pad file logs an error instead of stopping printing. The **DAROG Pad** paper format keeps text clear of the
letterhead's header and footer.

**Invoice numbering that survives migration.** Numbers are assigned in `create()` per (recipient, year), batch-safe
for `create_multi`, seeded from a recipient's paper-era starting number, with a backfill action that rebuilds
the sequence chronologically.

**Reporting with stored computes.** Profit, cost and margin are stored computed fields with `sum` / `avg`
aggregators on a dedicated `darog.profit` model, so the Profit screen groups and totals without custom SQL.
A data hook backfills rows for orders created before the feature existed.

**Costs frozen per order.** An order line copies the item's default cost when the item is chosen
(`precompute` + editable compute); changing an item's price later never alters past orders.

**Frontend.** A small JavaScript handler in Odoo's report-handler registry (`DAROG/static/src/js/open_pdf_in_tab.js`) opens Darog reports in a new tab and
falls back to Odoo's download when pop-ups are blocked.

**Tested.** 15 `TransactionCase` tests cover numbering, totals and words, dates, profit grouping, rendering
every report, the letterhead merge, one-page fitting of long orders, and the email wizard.

## Data model

```mermaid
erDiagram
    DAROG_COMPANY ||--o{ DAROG_ORDER : issues
    DAROG_RECIPIENT ||--o{ DAROG_ORDER : "opens L/C for"
    DAROG_RECIPIENT ||--o{ DAROG_BANK : "banks with"
    DAROG_BUYER ||--o{ DAROG_ORDER : "buys"
    DAROG_ORDER ||--o{ DAROG_MEASUREMENT : "order lines"
    DAROG_ORDER ||--o{ DAROG_BOOKING : "P.O. / booking nos"
    DAROG_ORDER ||--|| DAROG_PROFIT : "profit row"
    DAROG_ITEM ||--o{ DAROG_MEASUREMENT : "item on line"
```

| Model | Purpose |
|---|---|
| `darog.order` | Export order: parties, L/C data, dates, totals, numbering, profit |
| `darog.measurement` | Order line: item, size, quantity, unit price, cost price |
| `darog.item` | Product, line type, default cost |
| `darog.reciepent` | L/C opener with TIN/BIN/IRC/ERC/Bond numbers and starting invoice no. (spelling kept so existing databases keep their data) |
| `darog.company` | Issuing company: HS code, Certificate of Origin banner, exchange rate, email sender name |
| `darog.bank`, `darog.buyer`, `darog.booking` | Supporting records |
| `darog.profit` | One row per order for the Profit report |
| `darog.send.documents` | Send by Email wizard |

## Installation

Requirements: Odoo 18 (Community is enough), PostgreSQL, and
[wkhtmltopdf 0.12.6 (patched Qt)](https://github.com/wkhtmltopdf/packaging/releases), as for any Odoo PDF report.
The module depends only on `base` and `web`.

```bash
# 1. Get the code (the module is the DAROG/ folder)
git clone https://github.com/Atef-ui/DAROG-CORPORATION-ODOO-PROJECT.git

# 2. Add the cloned folder to the addons path and install the module
./odoo-bin -c odoo.conf -d <database> \
    --addons-path=<odoo>/addons,/path/to/DAROG-CORPORATION-ODOO-PROJECT -i DAROG
```

Then open **Darog** in the Odoo app menu and fill in **Configuration > Companies** (name, address, logo,
Certificate of Origin banner, HS code, exchange rate) before the first order.

### Upgrading

Model and field names are stable, so existing data carries over:

```bash
./odoo-bin -c odoo.conf -d <database> -u DAROG --stop-after-init
```

## Using it

1. **Configuration** — add your company, items (with default cost), banks and buyers.
2. **Recipients** — add each L/C opener with its registration numbers, email and **Starting Invoice No**.
3. **Orders > New** — pick the recipient, enter L/C details and order lines. The invoice number, dates, totals and amount in words fill in automatically.
4. **Print** — choose any of the seven documents; the PDF opens in a new tab.
5. **Send by Email** — tick the documents and send them to the customer.
6. **Profit** — group by recipient, buyer or month to see revenue, cost, profit and margin.

## Configuration notes

### Invoice numbers
Numbers run per recipient and per year of the proforma invoice date. A recipient's first year continues
from its **Starting Invoice No**; every new year restarts at 1. **Renumber All Invoices** on the order form
rebuilds every number from scratch.

### Letterhead (pad)
Proforma Invoice, Commercial Invoice, Delivery Challan and Packing List are printed on
`DAROG/static/src/img/Pad.pdf`, placed behind every page after the PDF is made, so printed and emailed copies both
have it. The **DAROG Pad** paper format uses a 45 mm top margin (the pad's header ends at 40.6 mm) and a 23 mm
bottom margin (its footer starts at 279.2 mm).

To use another letterhead, replace `Pad.pdf` (its crop box is scaled to cover the A4 page) and restart Odoo.
If the new header or footer is taller, raise the margins in `DAROG/reports/darog_pad.xml`.
Printing on pre-printed pad paper? The PDF already contains the pad, so use plain paper.

### Email
Mail goes out through the first server in **Configuration > Outgoing Email Server** (admins only).
For Gmail: host `smtp.gmail.com`, port 465, SSL/TLS, username = the Gmail address, password = a 16-letter
[App Password](https://myaccount.google.com/apppasswords) (2-Step Verification must be on). Use
**Test Connection** to check it. **Email Sender Name** on the company sets the name customers see.

### Printing troubleshooting
If printing hangs, wkhtmltopdf can't reach the server at `web.base.url`. Set the system parameter
`report.url` to an address the server itself can reach, e.g. `http://127.0.0.1:8069`.
If the browser blocks the new tab, Odoo downloads the PDF instead.

## Running the tests

```bash
./odoo-bin -c odoo.conf -d <test database> -i DAROG --test-enable --test-tags=/DAROG --stop-after-init
```

Use a throwaway database: installing the module there with `--test-enable` runs the tests in rolled-back
transactions, but it still installs the module.

## Project layout

| Path | What it does |
| --- | --- |
| `DAROG/models/darog_order.py` | Orders: parties, L/C dates, totals, amount in words, profit, invoice numbering |
| `DAROG/models/darog_measurement.py` | Order lines (item, size, quantity, price, cost) |
| `DAROG/models/darog_item.py` | Items and their line type |
| `DAROG/models/darog_recipient.py` | Recipients, registration numbers, banks, starting invoice number |
| `DAROG/models/darog_company.py` | Company: HS code, Certificate of Origin banner, exchange rate |
| `DAROG/models/darog_profit.py` | Profit report rows |
| `DAROG/models/ir_actions_report.py` | Letterhead merge and one-page auto-fit |
| `DAROG/models/darog_bank.py`, `darog_booking.py`, `darog_buyer.py` | Supporting records |
| `DAROG/wizard/darog_send_documents.py` | **Send by Email** window |
| `DAROG/views/` | Screens and menus |
| `DAROG/reports/darog_reports*.xml` | Paper formats and Print menu entries |
| `DAROG/reports/darog_templates*.xml` | The seven QWeb document templates, one file each |
| `DAROG/reports/darog_pad.xml` | **DAROG Pad** paper format |
| `DAROG/static/src/js/open_pdf_in_tab.js` | Open reports in a new tab |
| `DAROG/static/src/css/`, `DAROG/static/fonts/` | Report fonts (Tinos, metric-compatible with Times New Roman) and pad styles |
| `DAROG/tests/test_darog.py` | Automated tests |

## Need something like this?

This module was designed and built by **Atef** — requirements, data model, reports, PDF processing and tests.

I build custom Odoo modules: document generation and QWeb reports, PDF letterheads and stamps, workflow apps,
numbering and accounting rules, email automation, and data migration from spreadsheets into Odoo.
If your business still types the same data into several documents, get in touch:

- GitHub: [@Atef-ui](https://github.com/Atef-ui)
- LinkedIn: `<your LinkedIn>`
- Upwork / Fiverr: `<your profile>`
- Email: `<your contact email>`

## License

See [LICENSE](LICENSE). The bundled Tinos fonts are under
[`DAROG/static/fonts/LICENSE.txt`](DAROG/static/fonts/LICENSE.txt) (Apache 2.0).

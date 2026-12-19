# Pharmacy Sales Analyzer

Free open-source pharmacy sales analyzer for doctor-wise prescription quantities and inventory reporting.

**Live demo:** https://sinusynopsis-web.github.io/pharmacy-sales-analyzer/

Pharmacy Sales Analyzer is a single-file web app (`index.html`) for small pharmacies, clinics, and dispensaries that keep sales or dispensing records in spreadsheets. It turns a CSV export into clear doctor-wise, medicine-wise, and inventory reports — without a server, account, database, or installation.

> **Private by design:** files are processed only in your browser. Nothing is uploaded to a server. Do not paste patient-identifiable information into reports you share; this tool is designed for aggregated sales and inventory data.

## Demo / screenshot description

Open the live demo and click **Load sample data**. You will see:

1. A blue **Pharmacy Sales Analyzer** heading with a privacy notice.
2. An **Add sales data** card with a CSV file picker, **Load sample data**, **Clear**, a paste-CSV text area, **Analyze**, and **Download CSV template**.
3. A **Filter** card to search by doctor or medicine and limit results by date.
4. **Summary** cards for rows analyzed, total quantity, revenue, doctors, medicines, low/out-of-stock items, and date range.
5. A **Doctor-wise prescription quantities** table with lines, total quantity, distinct medicines, revenue, quantity share, and a relative-quantity bar.
6. **Medicine totals** and **Inventory report** tables, with **OK**, **Low stock**, and **Out of stock** badges.
7. Export buttons for doctor, medicine, inventory, and cleaned-data CSV files, plus **Print / save PDF report**.

With the built-in sample data, the analyzer reports 10 rows, 353 total quantity, 3 doctors, and 5 medicines, and flags items such as Salbutamol Inhaler as out of stock.

## Features

- **Upload or paste CSV** — drag your spreadsheet export into the file picker or paste CSV text directly.
- **Sample data** — one click loads realistic example rows so you can try every report immediately.
- **Doctor-wise prescription quantities** — prescription lines, total quantity, distinct medicines, revenue, and quantity share per doctor, with a visual bar.
- **Medicine totals** — lines, total quantity, distinct doctors, revenue, and average unit price per medicine.
- **Inventory reporting** — latest stock on hand, reorder level, OK / low-stock / out-of-stock status, and a suggested order quantity.
- **Summary dashboard** — rows, total quantity, revenue, doctor and medicine counts, low-stock count, and date range.
- **Filters** — search by doctor or medicine and filter by from/to date.
- **Sortable tables** — click any column heading to sort ascending or descending.
- **CSV exports** — download doctor summary, medicine totals, inventory report, or cleaned data as CSV.
- **CSV template** — download a ready-to-fill template with the recommended columns.
- **Print / PDF** — print a clean report or save it as PDF from the browser.
- **Helpful validation** — missing required columns are reported, and invalid rows are skipped with row-number warnings.
- **Column aliases** — common headers such as `qty`, `product`, `price`, `prescriber`, and `stock` are recognized automatically.
- **No dependencies** — plain HTML, CSS, and JavaScript in one file; works offline after download.

## Quick start

### Use the live demo

Visit https://sinusynopsis-web.github.io/pharmacy-sales-analyzer/ and click **Load sample data**, or upload your own CSV.

### Run locally

1. Download or clone this repository.
2. Open `index.html` in any modern browser.
3. Click **Load sample data** to explore, or add your own CSV.

No build step, package manager, or web server is required.

## Usage

1. Export sales/dispensing data from your pharmacy system or spreadsheet as CSV.
2. Open the analyzer and either choose the CSV file or paste its contents.
3. Click **Analyze**.
4. Optionally search or set a date range, then click **Apply filters**.
5. Review the summary, doctor-wise, medicine, and inventory tables. Click headings to sort.
6. Export any report as CSV, or print/save the page as PDF.

## CSV format

### Required columns

| Column | Meaning |
| --- | --- |
| `doctor` | Prescribing doctor or prescriber name |
| `medicine` | Medicine/product name, ideally including strength/form |
| `quantity` | Quantity sold/dispensed on that line |

### Recommended columns

| Column | Meaning |
| --- | --- |
| `date` | Sale/prescription date, preferably `YYYY-MM-DD` |
| `unit_price` | Price per unit, used for revenue |
| `stock_on_hand` | Current stock for that medicine; the latest value in the file is used |
| `reorder_level` | Minimum stock level that should trigger reordering |

### Example

```csv
date,doctor,medicine,quantity,unit_price,stock_on_hand,reorder_level
2026-12-01,Dr. Aisha Khan,Paracetamol 500mg,40,0.50,140,50
2026-12-01,Dr. Aisha Khan,Amoxicillin 250mg,21,0.80,18,30
2026-12-02,Dr. Omar Farouk,Metformin 500mg,60,0.35,220,80
```

### Recognized aliases

- Doctor: `doctor_name`, `prescriber`, `physician`
- Medicine: `medicine_name`, `product`, `item`, `drug`
- Quantity: `qty`, `units`, `quantity_sold`
- Unit price: `price`, `rate`
- Stock: `stock`, `inventory`, `on_hand`, `closing_stock`
- Reorder level: `reorder`, `minimum_stock`, `min_stock`
- Date: `sale_date`, `prescription_date`

Quoted CSV fields containing commas are supported.

## How inventory status is calculated

For each medicine, the report uses the **latest** `stock_on_hand` and `reorder_level` values found in the file:

- **Out of stock** — stock is 0 or below.
- **Low stock** — stock is above 0 but at or below the reorder level.
- **OK** — stock is above the reorder level.
- **Unknown** — no stock value was provided.
- **Suggested order quantity** — when stock is at or below the reorder level, enough units to bring stock toward twice the reorder level: `max(0, reorder_level × 2 − stock_on_hand)`.

Always verify suggested quantities against physical stock, expiry dates, supplier pack sizes, and local regulations before ordering.

## Privacy and safety

- All analysis happens locally in the browser; no data is sent to a server.
- Avoid including patient names or other identifiable information in CSV files.
- This is a reporting aid, not medical, accounting, tax, or regulatory advice.
- Check totals and stock figures before making purchasing or clinical decisions.

## Roadmap

- [ ] Charts for quantity and revenue trends over time
- [ ] Doctor-by-medicine matrix view
- [ ] Expiry-date and batch reporting
- [ ] Supplier/pack-size aware reorder suggestions
- [ ] Saved column mappings for common pharmacy systems
- [ ] Multi-currency formatting options
- [ ] Import from Excel (`.xlsx`) in addition to CSV
- [ ] Automated tests for CSV parsing and report calculations
- [ ] Accessibility and mobile-layout improvements based on user feedback

## Contributing

Issues and pull requests are welcome. Useful contributions include:

- Example (anonymized) CSV exports from pharmacy systems that do not parse correctly
- Bug reports with steps to reproduce
- Documentation improvements
- New reports that help small pharmacies understand prescribing and stock patterns

Please do not include real patient data in issues, examples, or pull requests.

## License

MIT — see [LICENSE](LICENSE). You may use, copy, modify, and distribute this software under the terms of the MIT License.

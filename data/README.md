# Sample data — Phase C
All files contain synthetic examples, not actual company records. The first six fixtures support foundation chapter notes; the other four support Chapter 7; foundation_question_samples.json mirrors one selected hard exercise per foundation chapter. Use inline data in exercises until Chapter 15 teaches file reading. When viewing imported_order_fields.csv in spreadsheet software, preserve order_code as text to retain leading zeros.

- import_audit.csv — Chapter 1 row reconciliation.
- order_corrections.csv — Chapter 2 before/after values.
- imported_order_fields.csv — Chapter 3 textual order fields.
- monthly_kpis.csv — Chapter 4 KPI report.
- discount_example.csv — Chapter 5 discounted sale and tax calculation.
- customer_review.json — Chapter 6 missing and invalid data checks.
- daily_sales.csv, weekly_revenue.csv, regional_sales.csv and sales_quality.json — matching Chapter 7 exercises.

## Phase D additions
- messy_customers.csv: names in the Strings business example.
- order_lines.csv: quantity and price in the Lists case.
- budget_records.csv: fixed-format Tuple rows.
- campaign_customers.csv: Sets campaign reach case.
- customer_order_lookup.json: Dictionaries inner join case.
- structure_question_samples.json: selected literal collections extracted from Hard solutions (not a full runnable input schema). All question inputs remain inline.

## Phase E
- `comprehension_orders.csv`: discount report example, one row per order.
- `function_regional_sales.csv`: group valid sales; empty amount means None, not zero.
- `functional_question_samples.json`: literal inputs for the 20 hard questions, keyed by question ID.
All records are synthetic. Use inline examples until Chapter 15.

## Phase F: file and exception handling

Run the file-based examples from the project root (the directory containing `data/`). Input files are read-only by convention; write separate `practice_*` files.

| File | Contents |
|---|---|
| `file_sales.csv` | Six orders, quantity, price, region, and status |
| `file_customers.csv` | Four customer rows, including whitespace, a quoted comma and a blank name |
| `file_orders.json` | Four order records, including null and an unmatched customer |
| `file_payments.json` | Three payment records for reconciliation |
| `file_feedback.txt` | Five physical lines, including a blank and inconsistent case |
| `file_quoted.csv` | Two comments with CSV quoting |
| `invalid_orders.csv` | Seven rows: invalid numeric text, blank price, negative quantity, valid zero and infinity |
| `file_bad_json.txt` | Intentionally malformed JSON (trailing comma) |
| `sales.csv` | 200 synthetic order lines for additional practice; quantity, unit price, cost, status, region, category and month |
| `customer_feedback.txt` | 50 synthetic feedback lines for additional practice |

The two larger datasets are deterministic teaching data, not observed commercial records. The eight small fixtures are also reproduced in the relevant workbooks and HTML notes.

## Phase G files

- `object_sales.json` (3 records): OOP grouped totals.
- `module_deliveries.csv` (3 rows): date parsing and delivery durations.
- `bridge_sales.csv` (5 rows): plain Python / pandas comparison; one missing amount and one valid zero.

## Larger practice datasets (synthetic)

These 14 files have 1,936 records total, separate from the 31 small fixed teaching fixtures. The two `_large` files preserve the earlier small fixed examples. All names and values are generated for practice; these are not real customer or business records. Amounts are synthetic currency units.

| File | Records | Use |
|---|---:|---|
| `sales.csv` | 200 | Revenue, cost and profit |
| `customers.csv` | 100 | Customer segments and lookup keys |
| `products.csv` | 50 | Product catalogue and unit prices |
| `orders.csv` | 300 | Order detail; join on customer_id and product_id |
| `employees.csv` | 100 | HR metrics |
| `survey_responses.csv` | 150 | Survey response frequencies |
| `messy_customers_large.csv` | 100 | Whitespace, case and missing email cleaning |
| `transactions.json` | 200 | Transaction amount and status |
| `website_logs.csv` | 300 | Website event analysis |
| `monthly_revenue.csv` | 36 | Paid order revenue by calendar month |
| `inventory.csv` | 100 | Product stock by warehouse |
| `invalid_orders_large.csv` | 100 | Invalid quantity and price validation |
| `delivery_records.csv` | 150 | Order-to-delivery durations |
| `customer_feedback.txt` | 50 | Text frequency analysis |

`orders.csv` links to `customers.csv` and `products.csv`; `delivery_records.csv` links to order IDs; `monthly_revenue.csv` sums gross_amount for paid orders only. `sales.csv` is a separate exercise dataset, not another representation of `orders.csv`. CSV headers are excluded from row counts. JSON count is the number of objects. The fixed fixtures are used in published worked answers; the larger files are for additional exploration.

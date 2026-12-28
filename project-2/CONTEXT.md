# CONTEXT.md - Supplier invoice checker

## Goal
Build one web page for KhanaBox that compares every supplier invoice with our purchase order and marks each invoice OK or CHECK, with the reason. KhanaBox is paying too much because invoice mistakes are not caught before payment.

## Who uses it
One accounts / office person at KhanaBox on a laptop. They pick the two CSV files, read the invoice table and the summary, and then a person decides what to do with each CHECK invoice. The app only points out what to check.

## Data files
- `project-2/data/invoices.csv` — the supplier bills. Columns: `invoice_no, date, supplier, po_no, item, qty, unit_price, total`. 15 rows. Some values have quotes, for example the total `"18,000"` (the comma inside quotes means eighteen thousand, not two fields). One field may be repeated on purpose (duplicate) and one PO number may not exist.
- `project-2/data/purchase_orders.csv` — what we agreed to buy. Columns: `po_no, supplier, item, qty, unit_price, po_type`. 10 rows. `po_type` is `ONE-TIME` (we ordered it once) or `MONTHLY` (a service we pay for every month).

## Rules
1. Every invoice gets a verdict: `OK` or `CHECK`. Every CHECK invoice must show at least one short reason.
2. Mark `CHECK` when:
   - the total is not qty x unit price;
   - the unit price is different from the PO unit price;
   - the supplier or the item on the invoice is different from the PO;
   - we are billed for more than we ordered (add up all invoices on that PO in file order first; a ONE-TIME PO is fine while the running qty stays inside the PO qty, so partial deliveries are allowed, and the row that pushes the running total over the PO qty is the CHECK row);
   - the PO number does not exist in purchase_orders.csv;
   - the invoice is a duplicate by my duplicate rule below.
3. My duplicate rule (1 to 3 lines): An invoice is a duplicate only if the same `invoice_no` appears on an earlier row, or if the same PO number, invoice date, item, qty, unit price and total all appear together on an earlier row. A MONTHLY PO billed in a different month is a normal new invoice, not a duplicate, and a partial delivery on the same PO with its own invoice number is not a duplicate. Only the later repeating row is flagged, never the first one.
4. MONTHLY POs are services billed every month, so do not add up their quantities across months. Still check their total, unit price, supplier and item.
5. Read numbers correctly: `"18,000"` is 18000, and a comma inside quotes must not split a CSV field (quote-aware parser).
6. Summary box: number of OK invoices, number of CHECK invoices and the total rupees of the OK invoices. Extra: also show the total rupees of the CHECK invoices.
7. Toolbar: a "Show only CHECK" button, and a "Reviewed by me" checkbox/toggle on each CHECK row. Reviewed status stays in the page only and never changes the verdict.
8. The app must never say "Approved" or "Paid". A person decides that.

## Do not
- one file called index.html, only HTML, CSS and JavaScript, do not install anything, do not change the CSV files.
- Do not say "Approved" or "Paid" anywhere in the page.
- Do not use a CDN, a library, the internet or fetch; the page must work from file:// with the two file pickers and FileReader.
- Do not hard-code the 15 answers; every verdict must come from the two CSV files.
- Do not write the 15 answers in this CONTEXT.md.

## Done when
- Both CSV files load from the two file pickers and all 15 invoices appear in the table.
- Every invoice shows OK or CHECK with the reason(s); the summary is correct; "Show only CHECK" works; each CHECK row has a "Reviewed by me" toggle.
- I can explain every CHECK in the app and my duplicate rule.

## Done so far
- Hand check of all 15 rows and the duplicate rule written (in my log).
- Part A built: two file pickers, quote-aware CSV parser, invoice table, OK/CHECK with reasons for every invoice.
- Part B built: summary box (OK count, CHECK count, OK rupees, CHECK rupees), "Show only CHECK" filter, "Reviewed by me" toggle on each CHECK row.
- Compared the app's 15 verdicts with my hand check: all 15 match.
- Checked offline from file://: no external files, no installs.

## Next
- Step 5: fix any difference between my hand check and the app (none open right now), re-check all 15 after any change, fill part E of my log.
- Make the ZIP of the project folder and submit it where the lead says.

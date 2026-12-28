# KhanaBox — 3 Web Apps (SMIT BootCamp 8.0)

Three small, offline web apps built for KhanaBox, a made-up food delivery shop in Karachi. Each app is a single `index.html` with only HTML, CSS and JavaScript (no libraries, no CDN, no install, no server). They all open directly from `file://` by double-clicking.

## 1. Project 1 — Food order billing (QuickSlip)

- **Open:** `project-1/real-app/index.html` (double-click in Chrome, Edge or Firefox).
- **What it does:** staff choose menu items and quantities (1 to 20), enter customer name and area, and get an order slip.
- **Client rules used:** delivery Rs 150, free when food + drinks reach Rs 2,000 before any discount; 10% off food only when the food total is more than Rs 3,000 (drinks never discounted); name, area and a non-empty cart are required for a slip; the slip shows name, area, items, food total, drinks total, discount, delivery and final total.
- **Extras:** Print Slip button and a mobile-friendly layout.
- **Data:** `project-1/data/menu.csv` and `project-1/data/test_orders.csv`.
- **Also here:** `project-1/blind-build/index.html` is the first blind AI build, kept unchanged for comparison. Use `real-app/index.html`.

## 2. Project 2 — Supplier invoice checker

- **Open:** `project-2/index.html`, then choose the two CSV files from `project-2/data/`:
  1. `invoices.csv`
  2. `purchase_orders.csv`
- **What it does:** compares every supplier invoice with its purchase order and marks it **OK** or **CHECK** with the reason(s). It checks the total (`qty x unit price`), the PO unit price, supplier, item, quantity billed against the PO (partial deliveries allowed while the running total is inside a one-time PO), missing POs and duplicates (same invoice number, or same PO + date + item + qty + price + total; monthly bills in a different month and partial deliveries are not duplicates).
- **Also:** summary box (OK count, CHECK count, total rupees of OK invoices, total rupees of CHECK invoices), a "Show only CHECK" button and a "Reviewed by me" checkbox on each CHECK row. The verdicts are only OK or CHECK — a person makes the final decision.
- **Notes:** `project-2/CONTEXT.md` explains the rules, data and the duplicate rule.

## 3. Project 3 — Support ticket desk

- **Open:** `project-3/index.html`, then choose `project-3/data/tickets.csv`.
- **What it does:** rule-based sorting (no AI inside) of 20 customer messages in English and Roman Urdu into type and urgency, High urgency first. Health and safety tickets and unsure ("Needs human") tickets go into a separate **Human queue**. OTPs and card numbers are hidden on screen. Each ticket shows who handles it (Human queue / Manager for a refund above Rs 2,000 / Support agent) and a short polite reply labelled **Auto reply** or **Human replies**. Refunds are never confirmed by the app.
- **Tester box:** type any new message at the bottom and see how the rules sort it and what the reply would look like.
- **Notes:** `project-3/CONTEXT.md` explains the rules, the health/auto-reply clash assumption and the privacy rules. This is a demo: nothing is sent anywhere.

## How to run everything

1. Keep the folder structure as it is (each `index.html` sits next to its `data` folder).
2. Double-click the `index.html` of the project you want.
3. In project 2 and project 3, use the page's file picker to choose the CSV file(s) from that project's `data` folder. Nothing is uploaded or installed; files stay on your computer.

The task-sheet logs for each project are in `my-logs/`.

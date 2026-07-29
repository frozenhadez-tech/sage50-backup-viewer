# Sage 50 Backup Viewer

A free, **read-only** Windows viewer for Sage 50&nbsp;US `.ptb` backup files. Open a
backup and browse the chart of accounts, customers, vendors, employees, and items,
plus every transaction — with Sage-style reports and click-through drill-down to the
source transactions. It never modifies your backups.

## Download & install

Get the latest from **[Releases](../../releases/latest)**:

| File | What it is |
|------|------------|
| **Sage50BackupViewerSetup.exe** | One-click installer (per-user, no admin). Adds Desktop + Start Menu shortcuts. |
| **Sage50BackupViewer-Portable.zip** | No install — unzip anywhere and run `PtbViewer.exe`. |

Runs on Windows 10/11 (uses .NET Framework 4.8, already built into current Windows).

## What it shows

- Chart of accounts with balances; customer, vendor, employee, and item lists
- Sales invoices, purchases, payments and receipts — each opens a detail window
- Reports: **Balance Sheet, Income Statement, Statement of Cash Flow, Trial Balance,
  General Ledger, Aged Receivables/Payables, Customer / Vendor / Job ledgers**, and the
  journals (Cash Receipts, Sales, Purchase, Cash Disbursements, General Journal, …)
- Drill-down everywhere: click an **Account ID → its ledger**, a **Reference → the
  transaction**, a **cash-flow line → the accounts behind it**
- Export any report to CSV / Excel

## Sign-in

On first launch you set a local username and password (stored only on your PC). This
gates the app's UI; the `.ptb` files themselves stay as-is on disk.

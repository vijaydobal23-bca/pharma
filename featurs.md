# PharmaFlow: Features

A list of what the system can do, grouped by role and by module. For the code behind each feature, see [workflow.md](workflow.md).

**Status:** ✅ works · ⚠️ works with a limit · ❌ not available yet. "Gap" numbers refer to [section 12 of workflow.md](workflow.md#12-known-gaps-in-the-current-code).

## 1. Features by role

### Admin features

An admin can do everything an employee can, plus:

| Feature | What the admin can do | Status |
|---|---|:---:|
| Business dashboard | See revenue, profit, number of sales and average bill | ✅ |
| Date filter | Today, this week, this month, this year, or custom dates | ✅ |
| Monthly trend | Compare revenue and profit for the last 6 months | ✅ |
| Staff list | Search and filter employees, see the sales count of each | ✅ |
| Create accounts | Add an employee or another admin, with a photo | ✅ |
| Edit accounts | Change name, phone, address and role | ✅ |
| Change photo of an existing employee | The new photo is not saved | ❌ Gap 5 |
| Reset password | Set a new password for an employee | ✅ |
| Activate / deactivate | The status changes, but a deactivated employee can still log in | ⚠️ Gap 3 |
| Employee activity | See an employee's recent bills, cancellations and refunds | ✅ |

### Employee features

| Feature | What the employee can do | Status |
|---|---|:---:|
| Shift dashboard | See own sales today, own recent bills and stock alerts | ✅ |
| Billing | Create bills and print invoices | ✅ |
| Sales history | View all invoices, cancel bills, process returns | ✅ |
| Medicines | Add, edit and deactivate medicines | ✅ |
| Inventory | Add batches, adjust stock, see the stock log | ✅ |
| Customers | Add and edit customers, see their purchase history | ✅ |

An employee **cannot** open the business dashboard or manage staff. Both the website and the API block this.

## 2. Features by module

### Login and security

| Feature | Status |
|---|:---:|
| Register, log in, log out | ✅ |
| Passwords stored as bcrypt hashes | ✅ |
| Access token (15 minutes) and refresh token (7 days, httpOnly cookie) | ✅ |
| Session renews automatically without a new login | ✅ |
| Protected pages and role checks | ✅ |
| Rate limiting, secure headers, NoSQL injection protection, CORS | ✅ |
| Registration limited to employees: anyone can choose "admin" | ❌ Gap 2 |
| Reset a forgotten password by email | ❌ |

### Billing (POS)

| Feature | Details | Status |
|---|---|:---:|
| Medicine search | By name, composition or manufacturer, with stock and expiry. F2 jumps to the search box | ✅ |
| Quick add buttons | Up to 6 medicines, first in alphabetical order | ✅ |
| Cart | Change quantity, remove items, limited to available stock | ✅ |
| Customer | Choose, register new, or walk-in | ✅ |
| Allergy warning | Compares text only, so related medicines can be missed | ⚠️ Gap 7 |
| Automatic batch choice (FEFO) | Sells the batch that expires first. Expired stock is never sold | ✅ |
| Discount | 0, 5, 10 or 15% on the whole bill | ✅ |
| Tax | 0, 5, 12 or 18% on the whole bill | ✅ |
| Payment method | Cash with change, UPI, Card. Recorded only, no real payment or real QR code | ⚠️ |
| Invoice | Automatic number such as `INV-2026-00012`, and printing | ✅ |
| Profit per bill | Uses the real cost of the batch sold | ✅ |
| Prescription rule | Shows an "Rx" label but does not stop the sale | ⚠️ Gap 8 |
| Barcode scanning | Mentioned on screen, but there is no barcode field | ❌ |

### Sales, cancellations and returns

| Feature | Details | Status |
|---|---|:---:|
| Invoice list | Search, filter by status and payment method, pages | ✅ |
| View and print again | Full invoice details | ✅ |
| Cancel a bill | Reason required. Stock goes back to the same batch | ✅ |
| Return items | Choose the quantity per item. The refund includes discount and tax | ✅ |
| Second return on the same bill | The button is hidden after the first partial return | ⚠️ |
| Dashboard after a partial refund | The whole sale is removed from revenue | ⚠️ Gap 14 |

### Medicines

| Feature | Details | Status |
|---|---|:---:|
| Catalog | Name, category, manufacturer, composition, prices, unit, image | ✅ |
| Live stock | Added up from all valid batches | ✅ |
| Search and filters | By text, category and manufacturer | ✅ |
| Image upload | Stored on ImageKit, up to 5 MB from the website | ✅ |
| First stock with a new medicine | Optional batch and expiry in the same form | ✅ |
| Deactivate | Hidden from sale, old invoices stay correct | ✅ |
| Reactivate | No button | ❌ |
| Manage categories | API only. The form has a fixed list of 7 categories | ⚠️ |

### Inventory

| Feature | Details | Status |
|---|---|:---:|
| Batch tracking | Batch number, dates, cost, price, quantity, location, supplier | ✅ |
| Expiry entry | As days (30, 60, 90...) or as a date | ✅ |
| Stock adjustment | Add or subtract with a reason | ✅ |
| Stock log | Who changed what, when and why | ✅ |
| Alerts | Low stock and expiry within 60 days. The bell updates every minute | ✅ |
| Expired and out-of-stock alerts | Calculated by the API but not shown in the alerts | ⚠️ Gap 9 |
| Edit a batch | API only | ⚠️ |

### Customers

| Feature | Details | Status |
|---|---|:---:|
| Customer records | Name, phone, email, address, allergies | ✅ |
| Purchase history | All invoices and total spending | ✅ |
| Automatic totals | Spending and visits update with each bill | ✅ |
| Long lists | Only the first 15 are shown. Use search to find others | ⚠️ |

### Suppliers and purchases

| Feature | Details | Status |
|---|---|:---:|
| Choose a supplier for a batch | Dropdown on the inventory page | ✅ |
| Add or edit suppliers | API only, no page | ⚠️ |
| Purchase orders | Code exists, but the API is not connected and there is no page | ❌ Gap 4 |

## 3. Ideas for later

1. Fix the three security gaps (gaps 1 to 3 in workflow.md).
2. Connect the purchase API and build supplier and purchase pages.
3. Use database transactions for billing.
4. Check allergies by drug group, and require confirmation for prescription medicines.
5. Barcode scanning, real payments, password reset by email.
6. Export reports to PDF or Excel.

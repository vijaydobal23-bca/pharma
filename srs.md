# Software Requirements Specification (SRS)

**Project:** PharmaFlow, Pharmacy Management System
**Version:** 1.0
**Date:** 10 December 2026
**Structure:** based on IEEE 830

This SRS was written from the existing code. The **Status** column shows whether the code meets each requirement today: **Done**, **Partial** or **Not done**. "Gap" numbers refer to [section 12 of workflow.md](workflow.md#12-known-gaps-in-the-current-code).

---

## 1. Introduction

### 1.1 Purpose
This document describes what PharmaFlow must do and how well it must do it. It is for developers, testers, project evaluators and the pharmacy owner.

### 1.2 Scope
PharmaFlow is a web application for one pharmacy. It handles billing, medicines, batch-wise stock, customers, employees and business reports. Its main goals are to:

- make billing fast and correct,
- reduce waste by selling the stock that expires first,
- prevent the sale of expired medicine,
- keep a record of who did what,
- show the owner real revenue and profit.

**Out of scope for version 1.0:** online ordering by customers, real payment processing, several branches, insurance claims, and accounting or tax filing.

### 1.3 Definitions

| Term | Meaning |
|---|---|
| POS | Point of Sale, the billing screen |
| FEFO | First Expiry, First Out: sell the batch that expires first |
| Batch | A group of the same medicine with one expiry date and cost |
| Rx | Prescription medicine |
| JWT | JSON Web Token, used to prove who is logged in |
| RBAC | Role-Based Access Control |
| Soft delete | Mark as inactive instead of removing |

### 1.4 References
- [workflow.md](workflow.md): technical workflow and API details
- [featurs.md](featurs.md): feature list

---

## 2. Overall description

### 2.1 Product perspective
A three-layer web application:

```mermaid
flowchart TB
    A[Presentation: React website] -->|HTTPS, JSON| B[Application: Node.js and Express REST API]
    B --> C[(Data: MongoDB)]
    B --> D[ImageKit: image storage]
```

### 2.2 User classes

| User | Description | Access |
|---|---|---|
| Admin | Owner or manager | Everything, including staff and business reports |
| Employee | Pharmacist or cashier | Billing, sales, medicines, inventory, customers |
| Customer | Buys medicine | Does not use the system; only their details are stored |

### 2.3 Operating environment

| Part | Requirement |
|---|---|
| Client | A modern browser with JavaScript and cookies enabled |
| Server | Node.js with Express 5 |
| Database | MongoDB (Mongoose 9) |
| Hosting | Frontend on Vercel, backend on Render |

### 2.4 Constraints
- Frontend and backend are on different domains, so production needs HTTPS and cross-site cookies.
- JSON requests are limited to 10 KB. Images must be uploaded as files.
- Amounts are shown in US dollars ($).

### 2.5 Assumptions and dependencies
- The pharmacy has a stable internet connection. There is no offline mode.
- Staff enter correct batch numbers and expiry dates.
- MongoDB and ImageKit are available.

---

## 3. Use cases

```mermaid
flowchart LR
    E((Employee))
    A((Admin))
    E --> U1[Log in and out]
    E --> U2[Create bill]
    E --> U3[Cancel bill or return items]
    E --> U4[Manage medicines]
    E --> U5[Manage stock]
    E --> U6[Manage customers]
    A --> U7[View business dashboard]
    A --> U8[Manage employees]
    A --> U9[View employee activity]
    A -. can also do everything<br/>an employee can .-> E
```

### UC-1: Create a bill

| | |
|---|---|
| **Actor** | Employee or admin |
| **Before** | Logged in; the medicine has valid stock |
| **Main flow** | 1. Search for a medicine and add it to the cart. 2. Set the quantity. 3. Choose a customer or walk-in. 4. Choose discount, tax and payment method. 5. Complete the sale. 6. The system chooses batches by FEFO, reduces stock and saves the invoice. 7. Print the invoice |
| **Other flows** | No stock: the item is not added. Stock sold by someone else meanwhile: the sale is refused and stock stays the same. Allergy match: a warning is shown |
| **After** | Invoice saved, stock reduced, stock log and activity log written |

### UC-2: Return items

| | |
|---|---|
| **Actor** | Employee or admin |
| **Before** | A completed invoice exists |
| **Main flow** | 1. Find the invoice. 2. Enter the quantity to return for each item. 3. Confirm. 4. The system restores stock to the same batch and calculates the refund |
| **Other flows** | Quantity higher than what was sold: refused |
| **After** | Status is `refunded` or `partially_refunded` |

### UC-3: Cancel a bill

| | |
|---|---|
| **Actor** | Employee or admin |
| **Main flow** | 1. Open the invoice. 2. Enter a reason. 3. Confirm. 4. The system restores all stock |
| **Other flows** | Already cancelled: refused |
| **After** | Status is `cancelled`; the reason is saved |

### UC-4: Add stock

| | |
|---|---|
| **Actor** | Employee or admin |
| **Before** | The medicine is in the catalog |
| **Main flow** | 1. Choose the medicine. 2. Enter batch number, quantity, prices and expiry. 3. Save |
| **Other flows** | Expiry date in the past: refused |
| **After** | Batch created and available for sale; stock log written |

### UC-5: Manage an employee

| | |
|---|---|
| **Actor** | Admin |
| **Main flow** | 1. Open the Employees page. 2. Create, edit or deactivate an account, or view its activity |
| **Other flows** | Email already used: refused |
| **After** | Account saved |

---

## 4. Functional requirements

### 4.1 Authentication and access

| ID | The system shall... | Status |
|---|---|---|
| FR-01 | let a user log in with email and password | Done |
| FR-02 | store passwords only as bcrypt hashes | Done |
| FR-03 | issue a 15-minute access token and a 7-day refresh token at login | Done |
| FR-04 | keep the refresh token in an httpOnly cookie and replace it at each refresh | Done |
| FR-05 | renew an expired access token without asking the user to log in | Done |
| FR-06 | cancel the refresh token at logout | Done |
| FR-07 | allow only admins to manage staff and view the business dashboard | Done |
| FR-08 | allow only an existing admin to create an admin account | Not done (Gap 2) |
| FR-09 | refuse access to deactivated accounts | Not done (Gap 3) |

### 4.2 Medicines

| ID | The system shall... | Status |
|---|---|---|
| FR-10 | let staff add, edit and deactivate medicines | Done |
| FR-11 | search by name, composition and manufacturer, and filter by category and manufacturer | Done |
| FR-12 | calculate stock from active, unexpired batches | Done |
| FR-13 | store a medicine image | Done |
| FR-14 | let staff manage categories | Partial (API only) |

### 4.3 Inventory

| ID | The system shall... | Status |
|---|---|---|
| FR-15 | store stock by batch with expiry date, cost and price | Done |
| FR-16 | refuse a new batch with a past expiry date | Done |
| FR-17 | let staff adjust stock with a reason, never below zero | Done |
| FR-18 | record every stock change with user, reason, and old and new quantity | Partial (editing a batch by API is not recorded) |
| FR-19 | warn about low stock and batches expiring within 60 days | Done |
| FR-20 | warn about expired and out-of-stock items | Partial (Gap 9) |

### 4.4 Billing

| ID | The system shall... | Status |
|---|---|---|
| FR-21 | choose batches by FEFO and use several batches if needed | Done |
| FR-22 | never sell expired stock | Done |
| FR-23 | prevent two users from selling the same last item | Done |
| FR-24 | calculate subtotal, discount, tax, total and profit on the server | Partial (the price comes from the browser, Gap 12) |
| FR-25 | give each invoice a unique number in the form `INV-YYYY-NNNNN` | Partial (can fail for bills at the same moment, Gap 11) |
| FR-26 | record the payment method: Cash, UPI or Card | Done |
| FR-27 | print an invoice | Done |
| FR-28 | warn if a medicine matches a customer's allergy | Partial (text match only, Gap 7) |
| FR-29 | require a prescription check for Rx medicines | Not done (Gap 8) |
| FR-30 | save a bill completely or not at all | Partial (Gap 11) |

### 4.5 Sales

| ID | The system shall... | Status |
|---|---|---|
| FR-31 | list invoices with search, filters and pages | Done |
| FR-32 | cancel a bill and restore its stock | Done |
| FR-33 | accept full and partial returns and calculate the refund | Done |
| FR-34 | refuse to return more than was sold | Done |

### 4.6 Customers

| ID | The system shall... | Status |
|---|---|---|
| FR-35 | let staff add, edit and search customers | Done |
| FR-36 | refuse a new customer with an existing phone number | Done |
| FR-37 | show a customer's invoices and total spending | Done |

### 4.7 Employees and reports

| ID | The system shall... | Status |
|---|---|---|
| FR-38 | let an admin create and edit employees and reset passwords | Partial (photo change not saved, Gap 5) |
| FR-39 | show an admin the activity of each employee | Done |
| FR-40 | show revenue, profit, sales count and average bill for a chosen period | Partial (partly refunded sales are left out, Gap 14) |
| FR-41 | show a monthly trend for the last 6 months | Done |
| FR-42 | show each employee their own sales for today | Done |

### 4.8 Suppliers and purchases

| ID | The system shall... | Status |
|---|---|---|
| FR-43 | let staff manage suppliers | Partial (API only) |
| FR-44 | let staff create, receive and cancel purchase orders | Not done (Gap 4) |

---

## 5. Non-functional requirements

Speed and availability targets below are **proposed**. They were not measured.

| ID | Type | Requirement | Status |
|---|---|---|---|
| NFR-01 | Security | All protected APIs check the token and the role on the server | Done |
| NFR-02 | Security | Passwords and refresh tokens are never sent in API user data | Done |
| NFR-03 | Security | Protection against NoSQL injection, brute force and scanners | Done |
| NFR-04 | Security | Secrets are not stored in the code repository | Not done (Gap 1) |
| NFR-05 | Performance | Normal pages load data within 2 seconds | Not measured |
| NFR-06 | Performance | Lists use pages, and common searches use indexes | Partial (employee, supplier and category lists have no pages) |
| NFR-07 | Capacity | Several billing computers can work at the same time from one shop | Partial (request limit per IP, Gap 16) |
| NFR-08 | Reliability | Stock never becomes negative | Done for sales and adjustments |
| NFR-09 | Availability | 99% during opening hours | Not measured |
| NFR-10 | Usability | Works on desktop and mobile widths, and shows loading and empty states | Done (layout not tested on devices) |
| NFR-11 | Usability | Error messages explain the problem | Partial (Gap 6) |
| NFR-12 | Maintainability | Code is separated into routes, controllers, services and models | Done |
| NFR-13 | Audit | Bills, cancellations, refunds and stock changes are linked to a user | Done |

---

## 6. External interfaces

| Interface | Description |
|---|---|
| User interface | 9 screens: login, register, dashboard (2 versions by role), POS, medicines, inventory, sales, customers, employees |
| Software: REST API | JSON under `/api`, 44 active endpoints. See [workflow.md, section 9](workflow.md#9-api-to-frontend-map) |
| Software: MongoDB | Through Mongoose |
| Software: ImageKit | Image upload through its SDK |
| Hardware | Any printer supported by the browser |
| Communication | HTTPS in production, `Authorization: Bearer` header and httpOnly cookie |

---

## 7. Data requirements

| Entity | Key rules |
|---|---|
| User | Unique email; role is `admin`, `employee` or the older `user` |
| Medicine | Name, category, manufacturer, composition and prices required; prices not negative |
| InventoryBatch | Belongs to one medicine; expiry date required; quantity not negative |
| Customer | Name and phone required |
| Sale | Unique invoice number; at least one item; keeps copies of names and prices |
| StockMovement | Belongs to one medicine; has type, quantity and reason |
| EmployeeActivity | Belongs to one user |
| Category | Unique name |
| Supplier | Name and phone required |
| Purchase | Unique order number; at least one item |

The relationship diagram is in [workflow.md, section 7](workflow.md#7-database-collections-and-references).

**Keeping data:** medicines and suppliers are soft deleted. Sales, stock movements and activity logs have no delete API.

**Sale status:**

```mermaid
stateDiagram-v2
    [*] --> completed: bill created
    completed --> cancelled: cancel
    completed --> partially_refunded: some items returned
    completed --> refunded: all items returned
    partially_refunded --> refunded: the rest returned (API only)
```

---

## 8. Business rules

| ID | Rule |
|---|---|
| BR-1 | Stock is sold in order of expiry date |
| BR-2 | Expired stock cannot be sold |
| BR-3 | Low stock means stock at or below the medicine's minimum level (default 20) |
| BR-4 | Near expiry means 60 days or less |
| BR-5 | Tax is calculated after the discount |
| BR-6 | Profit = (selling price − batch cost) × quantity − discount |
| BR-7 | Returned stock goes back to its original batch |
| BR-8 | Old invoices do not change when a medicine changes |

---

## 9. Acceptance tests

| ID | Test | Expected result |
|---|---|---|
| AT-1 | Log in with a wrong password | `401`, "Invalid email or password" |
| AT-2 | Employee opens `/employees` | Sent to `/dashboard`; the API returns `403` |
| AT-3 | Two batches: A (5 units, expires first) and B (10 units). Sell 8 | 5 from A and 3 from B; A becomes `depleted` |
| AT-4 | Sell 2 × $8.00 with 5% discount and 5% tax | Total $15.96 |
| AT-5 | Sell more than the available stock by API | `400`, stock unchanged |
| AT-6 | Cancel a bill | Stock is the same as before the sale |
| AT-7 | Return 1 of 2 units | Stock +1, status `partially_refunded` |
| AT-8 | Add a batch with yesterday's expiry date by API | `400` |
| AT-9 | Wait 15 minutes, then open a page | Works without a new login |
| AT-10 | Register with `role: "admin"` by API | Should be refused. **Fails today** (Gap 2) |
| AT-11 | Deactivated employee logs in | Should be refused. **Fails today** (Gap 3) |

These results are expected from reading the code. The tests have not been run.

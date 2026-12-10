# PharmaFlow: Complete Project Workflow

This file explains how the project works, from a click in the browser to the data saved in MongoDB. It describes the code as it is today, including parts that are unfinished (see [section 12](#12-known-gaps-in-the-current-code)).

Related files: [featurs.md](featurs.md) (features by role) and [srs.md](srs.md) (requirements).

## Contents

1. [Big picture](#1-big-picture)
2. [How the backend starts and handles a request](#2-how-the-backend-starts-and-handles-a-request)
3. [Authentication: users, tokens and cookies](#3-authentication-users-tokens-and-cookies)
4. [Authorization: who can do what](#4-authorization-who-can-do-what)
5. [How the frontend works](#5-how-the-frontend-works)
6. [Where data is stored](#6-where-data-is-stored)
7. [Database collections and references](#7-database-collections-and-references)
8. [Mongoose methods used](#8-mongoose-methods-used)
9. [API to frontend map](#9-api-to-frontend-map)
10. [Every API explained](#10-every-api-explained)
11. [Frontend pages explained](#11-frontend-pages-explained)
12. [Known gaps in the current code](#12-known-gaps-in-the-current-code)
13. [Full example: one sale from start to end](#13-full-example-one-sale-from-start-to-end)

---

## 1. Big picture

```mermaid
flowchart LR
    U[User in browser] --> R[React pages]
    R --> A["*.api.js files"]
    A --> X[axiosInstance<br/>adds access token]
    X -->|HTTP /api/...| E[Express app.js<br/>security middleware]
    E --> RT[Routes]
    RT --> M[authenticateToken<br/>and authorize]
    M --> C[Controllers]
    C --> S[Services]
    C --> D[(MongoDB)]
    S --> D
    C --> I[ImageKit<br/>image storage]
```

| Part | Technology | Folder |
|---|---|---|
| Frontend | React 19, Vite, React Router 7, Axios, Tailwind CSS 4 | `frontend/src` |
| Backend | Node.js, Express 5 | `backend/src` |
| Database | MongoDB with Mongoose 9 | `backend/src/models` |
| Login security | JWT (`jsonwebtoken`) and password hashing (`bcryptjs`) | `backend/src/utils/token.utils.js` |
| Images | Multer receives the file, ImageKit stores it | `backend/src/services/imagekit.service.js` |

What each backend folder does:

| Folder | Job |
|---|---|
| `routes/` | Connects a URL and HTTP method to a controller, and chooses which middleware runs first |
| `middlewares/` | Checks that run before the controller: login, role, file upload |
| `controllers/` | Reads the request, validates it, sends the JSON response |
| `services/` | Business logic that is bigger than one query: billing, stock, purchases, images |
| `models/` | The shape of each MongoDB collection |
| `utils/` | Token creation, sample data (`seed.js`), API test script (`test-api.js`) |

---

## 2. How the backend starts and handles a request

**Startup (`backend/server.js`):**

1. `dotenv` loads the values in `.env`.
2. `connectDB()` connects to MongoDB. If this fails, the process exits.
3. `app.listen(PORT)` starts the server (port 5000 by default).

**Every request passes through `backend/src/app.js` in this order:**

| # | Middleware | What it does |
|---|---|---|
| 1 | `helmet` | Adds secure HTTP headers |
| 2 | `express.json` / `urlencoded` | Parses the body. The limit is 10 KB, otherwise `413` |
| 3 | `hpp` | Intended to block duplicated parameters (see gap 17) |
| 4 | `slowDown` | After 50 requests in 15 minutes from one IP, each request waits 500 ms |
| 5 | `globalLimiter` | More than 100 requests in 15 minutes from one IP returns `429` |
| 6 | User-agent filter | Blocks scanners such as sqlmap and nikto with `403` |
| 7 | `sanitizeNoSQL` | Removes body keys that start with `$` or contain `.`, to stop NoSQL injection |
| 8 | `cors` | In production, only the listed frontend URLs may call the API. `credentials: true` allows cookies |
| 9 | `cookieParser` | Makes cookies available as `req.cookies` |
| 10 | Routes | `/api/auth` also has `authLimiter`: 20 requests in 15 minutes |
| 11 | 404 handler | For unknown URLs |
| 12 | Error handler | Returns a JSON error |

**After that, a protected route runs like this:**

```
router → authenticateToken → authorize(role) → multer (image routes only) → controller → service → model → MongoDB
```

**Response format used by almost all APIs:**

```json
{ "success": true, "message": "...", "data": {}, "pagination": { "total": 40, "page": 1, "limit": 15, "totalPages": 3 } }
```

**Status codes:** `200` OK, `201` created, `400` bad input, `401` not logged in, `403` not allowed, `404` not found, `409` already exists, `413` body too big, `429` too many requests, `500` server error.

---

## 3. Authentication: users, tokens and cookies

### 3.1 Two ways a user is created

| | Self registration | Created by admin |
|---|---|---|
| API | `POST /api/auth/register` | `POST /api/employees` |
| Page | `/register` | `/employees` |
| Who | Anyone (public) | Admin only |
| Logged in after? | Yes, tokens are issued | No, the employee logs in themselves |

Both save to the same `users` collection, and both hash the password with bcrypt. The real password is never stored.

### 3.2 The two tokens

| | Access token | Refresh token |
|---|---|---|
| Purpose | Proves who you are on every request | Gets a new access token |
| Contains | `id`, `email`, `role` | `id` only |
| Lifetime | 15 minutes | 7 days |
| Signed with | `ACCESS_TOKEN_SECRET` | `REFRESH_TOKEN_SECRET` |
| Sent to browser in | JSON response body | `Set-Cookie` header |
| Stored in browser | `localStorage` key `accessToken` | httpOnly cookie `refreshToken` |
| Stored in database | No | Yes, in `user.refreshToken` |
| Sent back as | `Authorization: Bearer <token>` | Cookie, sent automatically |

### 3.3 How the cookie is set

`res.cookie('refreshToken', refreshToken, getCookieOptions())`, with options from `token.utils.js`:

| Option | Value | Why |
|---|---|---|
| `httpOnly` | `true` | JavaScript cannot read it, so an XSS attack cannot steal it |
| `secure` | `true` in production | Sent over HTTPS only |
| `sameSite` | `none` in production, `lax` in development | Frontend (Vercel) and backend (Render) are on different domains |
| `maxAge` | 7 days | Same as the token lifetime |

The browser accepts and sends this cookie because axios uses `withCredentials: true` and the backend CORS uses `credentials: true`.

### 3.4 Login flow

```mermaid
sequenceDiagram
    participant P as Login.jsx
    participant H as useAuth
    participant A as auth.api.js
    participant B as auth.controller.js
    participant D as users collection
    P->>H: handleLogin(email, password)
    H->>A: login(payload)
    A->>B: POST /api/auth/login
    B->>D: findOne by email
    B->>B: bcrypt.compare(password, hash)
    B->>B: create access and refresh tokens
    B->>D: save refreshToken on the user
    B-->>A: cookie refreshToken + JSON user, accessToken
    A->>A: save accessToken in localStorage
    H->>H: setUser(user) in AuthContext
    P->>P: navigate to /dashboard
```

A wrong email and a wrong password give the same message, "Invalid email or password", so nobody can find out which emails exist.

### 3.5 Checking each request (`authenticateToken`)

1. Read the token from the `Authorization` header. If there is none, try a cookie named `accessToken` (the backend never sets that cookie, so the header is what is really used).
2. No token: `401`.
3. `jwt.verify` checks the signature and expiry. Expired gives `401` with code `TOKEN_EXPIRED`. Invalid gives `401` with code `TOKEN_INVALID`.
4. Load the user from the database, without the password. User deleted: `401`.
5. Put the user in `req.user` and continue.

The role is read from the database, not from the token. If an admin changes someone's role, it applies on their next request.

### 3.6 Automatic refresh

When the access token expires, the user does not notice. The axios **response interceptor** in `auth.api.js` handles it:

```mermaid
sequenceDiagram
    participant F as Any page
    participant X as axiosInstance
    participant B as Backend
    F->>X: GET /api/medicines
    X->>B: request with expired token
    B-->>X: 401
    X->>B: POST /api/auth/refresh-token (cookie sent)
    B->>B: verify token, compare with user.refreshToken
    B->>B: create new access AND new refresh token
    B-->>X: new cookie + new accessToken
    X->>X: save accessToken in localStorage
    X->>B: repeat GET /api/medicines
    B-->>F: data
```

- **Rotation:** each refresh replaces the old refresh token, so the old one stops working.
- **Queue:** if several requests fail together, only one refresh call is made. The others wait in `failedQueue` and are retried with the new token.
- **No endless loop:** a retried request is marked `_retry`, and login, register and refresh calls are skipped.
- **One session per user:** the database keeps only one refresh token. Logging in on a second device ends the first device's session when its access token expires.

### 3.7 Page reload

React state is lost on reload. `AuthContextProvider` then:

1. Reads `accessToken` from `localStorage`. If there is none, the user is treated as logged out.
2. Otherwise calls `GET /api/auth/profile` and saves the result with `setUser`.
3. Sets `loading` to `false`. Until then, `ProtectedRoute` shows a spinner.

### 3.8 Logout

`Sidebar.jsx` → `handleLogout()` → `POST /api/auth/logout`. The backend sets `user.refreshToken` to `null` and clears the cookie. The frontend removes `accessToken` from `localStorage`, sets the user to `null` and goes to `/login`.

---

## 4. Authorization: who can do what

**Authentication** asks "who are you?". **Authorization** asks "are you allowed to do this?".

There are three role values: `admin`, `employee`, and an older `user` which is treated as `employee`.

`authorize(...roles)` in `role.middleware.js` compares `req.user.role` with the allowed roles:

- `authorize('admin')`: admins only.
- `authorize('employee', 'admin')`: both. Admins always pass an `employee` check.
- Otherwise `403 Forbidden`.

| Action | Employee | Admin |
|---|:---:|:---:|
| Create bills, print invoices | ✅ | ✅ |
| View all sales, cancel bills, process returns | ✅ | ✅ |
| Add, edit, deactivate medicines | ✅ | ✅ |
| Add stock batches, adjust stock, view the stock log | ✅ | ✅ |
| Add and edit customers, see their history | ✅ | ✅ |
| Manage categories and suppliers (API only, no page) | ✅ | ✅ |
| Upload images | ✅ | ✅ |
| Employee dashboard (own sales today) | ✅ | ✅ by API; the UI shows the admin dashboard |
| Admin dashboard (revenue, profit) | ❌ | ✅ |
| Create, edit, activate/deactivate employees | ❌ | ✅ |
| View an employee's activity log | ❌ | ✅ |

The role is checked in two places:

1. **Frontend:** `ProtectedRoute` and the sidebar hide admin pages. This is only for a good user experience.
2. **Backend:** `authorize()` is the real protection, because anyone can call an API without using the website.

---

## 5. How the frontend works

### 5.1 Startup

```
index.html → main.jsx → AuthContextProvider → RouterProvider → App → page
```

`AuthContextProvider` wraps the whole app, so every page can use `useAuth()`.

### 5.2 Routing (`app.routes.jsx`)

| URL | Component | Access |
|---|---|---|
| `/login` | `Login` | Public |
| `/register` | `Register` | Public |
| `/` | Redirects to `/dashboard` | Logged in |
| `/dashboard` | `Dashboard` shows `AdminDashboard` or `EmployeeDashboard` by role | Logged in |
| `/pos` | `PosBillingPage` | Logged in |
| `/medicines` | `MedicinesPage` | Logged in |
| `/inventory` | `InventoryPage` | Logged in |
| `/sales` | `SalesHistoryPage` | Logged in |
| `/customers` | `CustomersPage` | Logged in |
| `/employees` | `EmployeesPage` | Admin only |
| anything else | Redirects to `/dashboard` | |

All logged-in pages are children of `MainLayout`, which shows the sidebar and top bar. The current page appears where `<Outlet />` is.

### 5.3 Protected routes (`ProtectedRoute.jsx`)

```
loading?                       → show spinner
no user?                       → go to /login
requireAdmin and not admin?    → go to /dashboard
otherwise                      → show the page
```

The check is applied once around `MainLayout`, and again with `requireAdmin={true}` around `EmployeesPage`.

### 5.4 API calling

Every call uses the same path:

```
Page (useEffect or click) → feature .api.js function → axiosInstance → backend
```

`axiosInstance` is created in `features/auth/api/auth.api.js` and provides:

- **Base URL:** `VITE_API_URL`. If it is missing, the Render URL in production or `http://localhost:5000` in development.
- **Request interceptor:** adds `Authorization: Bearer <token>`.
- **Response interceptor:** refreshes the token on `401` (section 3.6).

Most pages follow this pattern:

```jsx
const fetchData = async () => {
  setLoading(true);                                  // show skeleton
  try {
    const res = await getSomething({ page, search }); // call the API
    setData(res.data);                               // save in state, React re-renders
  } catch (err) {
    addToast(err.message, "error");                  // show a popup
  } finally {
    setLoading(false);
  }
};
useEffect(() => { fetchData(); }, [filter]);         // run on load and on filter change
```

After an add, edit or delete, the page calls its fetch function again so the table shows the latest data.

### 5.5 Shared components

| Component | Use |
|---|---|
| `Sidebar` | Menu and logout. The "Employee Staff" link is shown to admins only |
| `Topbar` | Alert bell. Calls `GET /api/inventory/alerts` on load and every 60 seconds |
| `Modal` | Popup window for forms and details. Esc closes it |
| `Toast` | Success, error and warning popups through `useToast()` |
| `Badge`, `EmptyState`, `Skeleton` | Status labels, "no data" message, loading placeholder |

---

## 6. Where data is stored

| Data | Place | Survives page reload? |
|---|---|:---:|
| Business data (medicines, sales, customers...) | MongoDB | ✅ |
| Password hash, current refresh token | MongoDB `users` | ✅ |
| Image files | ImageKit. MongoDB keeps only the URL | ✅ |
| Access token | `localStorage` and a variable in `auth.api.js` | ✅ |
| Refresh token | httpOnly cookie | ✅ |
| Logged-in user | React Context (`AuthContext`) | Loaded again from `/profile` |
| Table data, form values, filters | React `useState` in each page | ❌ |
| **POS cart** | React `useState` in `PosBillingPage` | ❌ Lost on reload or page change |

The project does not use Redux. Redis settings exist in `.env`, but no code uses Redis.

---

## 7. Database collections and references

### 7.1 Relationship diagram

```mermaid
erDiagram
    USER ||--o{ SALE : "soldBy"
    USER ||--o{ STOCKMOVEMENT : "performedBy"
    USER ||--o{ EMPLOYEEACTIVITY : "user"
    USER ||--o{ PURCHASE : "createdBy, receivedBy"
    CUSTOMER |o--o{ SALE : "customer"
    MEDICINE ||--o{ INVENTORYBATCH : "medicine"
    MEDICINE ||--o{ STOCKMOVEMENT : "medicine"
    MEDICINE ||--o{ SALE : "items.medicine"
    INVENTORYBATCH ||--o{ SALE : "items.batch"
    INVENTORYBATCH |o--o{ STOCKMOVEMENT : "batch"
    SUPPLIER |o--o{ INVENTORYBATCH : "supplier"
    SUPPLIER |o--o{ PURCHASE : "supplier"
    PURCHASE |o--o{ INVENTORYBATCH : "purchaseOrder"
    MEDICINE ||--o{ PURCHASE : "items.medicine"
```

### 7.2 The ten collections

Every collection also has `createdAt` and `updatedAt`.

| Model | Purpose | Main fields | References |
|---|---|---|---|
| **User** | Admins and employees | `name`, `email` (unique), `password` (hash), `role`, `status`, `isActive`, `refreshToken`, `profileImage` | None |
| **Category** | Types such as Tablet, Syrup | `name` (unique), `description`, `status` | None |
| **Supplier** | Companies that sell medicine to the shop | `name`, `companyName`, `phone`, `taxNumber`, `status` | None |
| **Medicine** | The medicine catalog. **Has no stock field** | `name`, `category`, `manufacturer`, `composition`, `purchasePrice`, `sellingPrice`, `minStockLevel`, `prescriptionRequired`, `image`, `status` | None. `category` is plain text, not an ObjectId |
| **InventoryBatch** | The real stock | `batchNumber`, `expiryDate`, `purchasePrice`, `sellingPrice`, `initialQuantity`, `quantity`, `location`, `status` | `medicine`, `supplier`, `purchaseOrder` |
| **Customer** | Patients | `name`, `phone`, `allergies[]`, `totalSpent`, `totalVisits` | None |
| **Sale** | Bills | `invoiceNumber` (unique), `items[]`, `subtotal`, `discountAmount`, `taxAmount`, `grandTotal`, `totalProfit`, `paymentMethod`, `status` | `customer`, `soldBy`, `items.medicine`, `items.batch` |
| **StockMovement** | History of every stock change made through the stock functions | `type`, `quantity` (+/-), `previousStock`, `newStock`, `reason`, `referenceId` | `medicine`, `batch`, `performedBy` |
| **EmployeeActivity** | History of billing and purchase actions | `action`, `description`, `amount`, `referenceId` | `user` |
| **Purchase** | Purchase orders (API not active, see gap 4) | `purchaseOrderNumber`, `items[]`, `totalAmount`, `status` | `supplier`, `createdBy`, `receivedBy`, `items.medicine` |

### 7.3 Three design ideas

**1. Medicine and stock are separate.** One medicine can have many batches with different expiry dates and costs. Total stock is calculated each time:

```
stock = sum of quantity for batches that are active, not empty and not expired
```

**2. Reference (ObjectId + `populate`).** A batch stores only the medicine's id. `.populate('medicine', 'name category')` replaces the id with the real name and category when reading.

**3. Embedding and copying (snapshot).** Sale items are stored inside the sale, with a copy of the medicine name, price and batch number. If the price changes tomorrow, yesterday's invoice stays the same.

### 7.4 Indexes

Indexes make searching faster. The most important one is on `InventoryBatch`: `{ medicine, status, quantity, expiryDate }`. It matches the FEFO query used for billing. Unique indexes exist on user email, category name, invoice number and purchase order number.

---

## 8. Mongoose methods used

| Method | Use | Example in this project |
|---|---|---|
| `find(query)` | Get many | Medicine list, sales list |
| `findOne(query)` | Get one by condition | User by email, customer by phone |
| `findById(id)` | Get one by id | Invoice details |
| `create(data)` | Insert | New customer, sale, batch |
| `doc.save()` | Save a changed document | Store refresh token, cancel a bill |
| `findByIdAndUpdate()` | Update by id | Edit a medicine or customer |
| `findOneAndUpdate()` | Find and update in one safe step | Reduce stock only if there is enough |
| `findByIdAndDelete()` | Delete permanently | Category only |
| `countDocuments()` | Count | Pagination, next invoice number |
| `distinct()` | Unique values | Manufacturer filter |
| `aggregate()` | Calculations in the database | Total stock, revenue, profit, monthly trend |
| `populate()` | Load the referenced document | Batch → medicine name |
| `select('-password')` | Leave out fields | User queries |
| `sort / skip / limit` | Order and pagination | All list pages |

| Operator | Meaning | Example |
|---|---|---|
| `$inc` | Add or subtract | `quantity: -5`, `totalSpent: +100` |
| `$set` | Set a value | `refreshToken: null` |
| `$gte`, `$lte`, `$gt` | Compare | Dates and stock |
| `$or` | Any condition | Search by name, phone or email |
| `$in` | Value is in a list | Role is `employee` or `user` |
| `$setOnInsert` with `upsert` | Create only if missing | Category, when a medicine is added |
| `$match`, `$group`, `$sum`, `$avg`, `$min` | Aggregation steps | Dashboard totals |

**Custom method:** `userSchema.methods.toJSON` removes `password` and `refreshToken` whenever a user is sent as JSON.

---

## 9. API to frontend map

There are 44 active endpoints, and the frontend uses 33 of them. Paths are inside `frontend/src/features` unless shown otherwise. 🔓 = public, 🔑 = any logged-in user, 👑 = admin only.

| Method and URL | Access | Frontend function | Used in |
|---|:---:|---|---|
| `GET /api/health` | 🔓 | None | Server check only |
| **Auth** | | `auth/api/auth.api.js` | |
| `POST /api/auth/register` | 🔓 | `register` | `Register.jsx` through `useAuth` |
| `POST /api/auth/login` | 🔓 | `login` | `Login.jsx` through `useAuth` |
| `POST /api/auth/refresh-token` | 🔓 needs cookie | Response interceptor | Automatic on `401` |
| `POST /api/auth/logout` | 🔑 | `logout` | `Sidebar.jsx` through `useAuth` |
| `GET /api/auth/profile` | 🔑 | `getProfile` | `auth.context.jsx` on page load |
| **Medicines** | | `medicines/medicine.api.js` | |
| `GET /api/medicines/filters` | 🔑 | `getMedicineFilters` | `MedicinesPage` |
| `GET /api/medicines` | 🔑 | `getMedicines` | `MedicinesPage`, `PosBillingPage`, `InventoryPage` |
| `GET /api/medicines/:id` | 🔑 | `getMedicineById` | `MedicinesPage` (eye icon) |
| `POST /api/medicines` | 🔑 | `createMedicine` | `MedicinesPage` |
| `PUT /api/medicines/:id` | 🔑 | `updateMedicine` | `MedicinesPage` |
| `DELETE /api/medicines/:id` | 🔑 | `deleteMedicine` | `MedicinesPage` |
| **Categories** | | `categories/category.api.js` | |
| `GET /api/categories` | 🔑 | `getCategories` | Not used by any page |
| `POST /api/categories` | 🔑 | `createCategory` | Not used by any page |
| `PUT /api/categories/:id` | 🔑 | None | Not used |
| `DELETE /api/categories/:id` | 🔑 | None | Not used |
| **Suppliers** | | `suppliers/supplier.api.js` | |
| `GET /api/suppliers` | 🔑 | `getSuppliers` | `InventoryPage` (dropdown) |
| `POST /api/suppliers` | 🔑 | `createSupplier` | Not used by any page |
| `PUT /api/suppliers/:id` | 🔑 | None | Not used |
| `DELETE /api/suppliers/:id` | 🔑 | None | Not used |
| **Inventory** | | `inventory/inventory.api.js` | |
| `GET /api/inventory/alerts` | 🔑 | `getInventoryAlerts` | `Topbar.jsx`, `InventoryPage` |
| `GET /api/inventory/movements` | 🔑 | `getStockMovements` | `InventoryPage` (audit log) |
| `GET /api/inventory/batches` | 🔑 | `getInventoryBatches` | `InventoryPage` |
| `POST /api/inventory/batches` | 🔑 | `addStockBatch` | `InventoryPage` |
| `PUT /api/inventory/batches/:id` | 🔑 | `updateBatch` | Imported in `InventoryPage` but never called |
| `POST /api/inventory/adjust` | 🔑 | `adjustStock` | `InventoryPage` |
| **Billing** | | `billing/billing.api.js` | |
| `POST /api/billing/create-bill` | 🔑 | `createBill` | `PosBillingPage` |
| `GET /api/billing/sales` | 🔑 | `getSalesHistory` | `SalesHistoryPage` |
| `GET /api/billing/sales/:id` | 🔑 | `getSaleById` | Not used (the page already has the data) |
| `POST /api/billing/sales/:id/cancel` | 🔑 | `cancelBill` | `SalesHistoryPage` |
| `POST /api/billing/sales/:id/return` | 🔑 | `processReturn` | `SalesHistoryPage` |
| **Customers** | | `customers/customer.api.js` | |
| `GET /api/customers` | 🔑 | `getCustomers` | `CustomersPage`, `PosBillingPage` |
| `GET /api/customers/:id` | 🔑 | `getCustomerById` | `CustomersPage` (profile) |
| `POST /api/customers` | 🔑 | `createCustomer` | `CustomersPage`, `PosBillingPage` |
| `PUT /api/customers/:id` | 🔑 | `updateCustomer` | `CustomersPage` |
| **Employees** | | `employees/employee.api.js` | |
| `GET /api/employees` | 👑 | `getEmployees` | `EmployeesPage` |
| `POST /api/employees` | 👑 | `createEmployee` | `EmployeesPage` |
| `PUT /api/employees/:id` | 👑 | `updateEmployee` | `EmployeesPage` |
| `PATCH /api/employees/:id/toggle-status` | 👑 | `toggleEmployeeStatus` | `EmployeesPage` |
| `GET /api/employees/:id/activity` | 👑 | `getEmployeeActivity` | `EmployeesPage` |
| **Dashboard** | | `dashboard/dashboard.api.js` | |
| `GET /api/dashboard/admin` | 👑 | `getAdminDashboard` | `AdminDashboard` |
| `GET /api/dashboard/employee` | 🔑 | `getEmployeeDashboard` | `EmployeeDashboard` |
| **Upload** | | `common/upload.api.js` | |
| `GET /api/upload/auth` | 🔑 | None | Not used |
| `POST /api/upload` | 🔑 | `uploadImageFile` | `MedicinesPage`, `EmployeesPage` |

**Purchases (not active):** the code has five more endpoints in `purchase.routes.js`, but `app.js` never connects them, so every `/api/purchases` URL returns `404`.

---

## 10. Every API explained

Every 🔑 and 👑 API runs `authenticateToken` first, so that step is not repeated below.

### 10.1 Auth (`auth.controller.js`)

**`POST /api/auth/register`**: body `{ name, email, password, role }`
1. Check the required fields and that the password has at least 6 characters (`400`).
2. `User.findOne({ email })`. Already exists: `409`.
3. `bcrypt.genSalt(10)` and `bcrypt.hash()` create the password hash.
4. Create the user. If no role is sent, the role is `user`.
5. Create both tokens, save the refresh token on the user, set the cookie.
6. Return `201` with `user` and `accessToken`.

**`POST /api/auth/login`**: body `{ email, password }`
1. Find the user by email. Compare the password with `bcrypt.compare()`. Wrong: `401`.
2. Create both tokens, save the refresh token, set the cookie, return `user` and `accessToken`.

**`POST /api/auth/refresh-token`**: no body, uses the cookie
1. Read the token from the cookie (or the body). Missing: `401`.
2. Verify it. Expired or invalid: `403`.
3. It must equal `user.refreshToken` in the database, otherwise `403` (logged out or replaced).
4. Create two new tokens, save, set the new cookie, return the new `accessToken`.

**`POST /api/auth/logout`**: sets `refreshToken` to `null` in the database and clears the cookie.

**`GET /api/auth/profile`**: returns `req.user`, which the middleware already loaded.

### 10.2 Medicines (`medicine.controller.js`)

**`GET /api/medicines`**: query `search, category, manufacturer, status, page, limit`
1. Build the query. `search` looks in name, composition and manufacturer, ignoring upper/lower case.
2. Count the total and get one page, sorted by name.
3. One `aggregate` on `InventoryBatch` calculates `totalStock`, `batchCount` and `nearestExpiry` for those medicines.
4. Join the two results and add `isLowStock` and `isOutOfStock`.

**`GET /api/medicines/:id`**: returns the medicine, its total stock and all batches with supplier details, earliest expiry first.

**`GET /api/medicines/filters`**: uses `distinct` to return the categories and manufacturers of active medicines. This route is written before `/:id`, otherwise Express would treat "filters" as an id.

**`POST /api/medicines`**
1. Check the required fields.
2. If there is an image file or base64 text, upload it to ImageKit. If it is already a URL, keep it.
3. Create the medicine.
4. Create the category in `Category` if it does not exist (`upsert`).
5. If `initialQuantity` is given, also create the first batch and a `PURCHASE_RECEIVE` stock movement. Default expiry is 365 days.

**`PUT /api/medicines/:id`**: uploads a new image if there is one, then `findByIdAndUpdate` with validation.

**`DELETE /api/medicines/:id`**: soft delete. It sets `status` to `inactive`, so old invoices still work.

### 10.3 Categories and suppliers

| API | Logic |
|---|---|
| `GET /api/categories`, `GET /api/suppliers` | All records sorted by name (inactive ones too) |
| `POST /api/categories` | Name required. Same name exists: `409` |
| `POST /api/suppliers` | Name and phone required |
| `PUT /:id` (both) | Updates with the request body |
| `DELETE /api/categories/:id` | Deletes permanently |
| `DELETE /api/suppliers/:id` | Soft delete, sets `status` to `inactive` |

### 10.4 Inventory (`inventory.controller.js`, `inventory.service.js`)

**`GET /api/inventory/batches`**: query `medicineId, status, search, expiringWithinDays, page, limit`. Loads batches with medicine and supplier details, earliest expiry first, and adds `daysUntilExpiry`, `isExpired` and `isNearExpiry` (60 days or less).

**`POST /api/inventory/batches`**
1. If `expiryDays` is sent (for example 30), calculate the date. It has priority over `expiryDate`.
2. Check the required fields, that the medicine exists, and that the expiry is in the future.
3. Create the batch with `quantity` equal to `initialQuantity`.
4. Save a `PURCHASE_RECEIVE` stock movement.

**`PUT /api/inventory/batches/:id`**: updates the batch fields directly, without a stock movement.

**`POST /api/inventory/adjust`**: body `{ batchId, adjustmentType: "add" | "subtract", quantity, reason }`
1. Find the batch. You cannot subtract more than is available.
2. Update the quantity. At 0 the status becomes `depleted`. Adding stock makes a depleted batch `active` again.
3. Save an `ADJUSTMENT_ADD` or `ADJUSTMENT_SUBTRACT` movement with the reason and the user.

**`GET /api/inventory/alerts`**: query `days` (default 60). Returns four lists: `expiringBatches`, `expiredBatches`, `lowStockMedicines` (stock at or below `minStockLevel`) and `outOfStockMedicines`.

**`GET /api/inventory/movements`**: the stock history, newest first. Can be filtered by medicine and type.

### 10.5 Billing (`billing.controller.js`, `billing.service.js`)

**`POST /api/billing/create-bill`** is the most important API:

```json
{
  "customerData": { "customerId": "...", "name": "...", "phone": "...", "address": "...", "allergies": [] },
  "items": [{ "medicineId": "...", "medicineName": "...", "requestedQuantity": 2, "unitPrice": 8, "discountPercent": 5, "taxPercent": 5 }],
  "paymentMethod": "Cash",
  "paymentDetails": { "amountTendered": 20, "transactionRef": "" },
  "notes": ""
}
```

1. **Customer.** If a phone is given, find the customer, or create one if the name is not "Walk-in Customer".
2. **Choose batches with FEFO** (First Expiry, First Out). `pickBatchesFEFO` takes active, unexpired batches sorted by expiry date. If the first batch does not have enough, it takes the rest from the next one, so one cart item can become two invoice lines. Not enough stock: error.
   An item may instead include `customBatchId` to choose a batch by hand. The frontend does not use this.
3. **Calculate** each line:

   | Step | Formula | Example (2 × $8, cost $4.50) |
   |---|---|---|
   | Base | price × quantity | 16.00 |
   | Discount | base × discount% | 5% = 0.80 |
   | Tax | (base − discount) × tax% | 5% = 0.76 |
   | Line total | base − discount + tax | **15.96** |
   | Profit | (price − batch cost) × quantity − discount | **6.20** |

4. **Invoice number.** Count this year's sales and add 1: `INV-2026-00012`.
5. **Reduce stock** with `deductBatchStock`:
   `findOneAndUpdate({ _id, quantity: { $gte: qty } }, { $inc: { quantity: -qty } })`.
   The check and the update happen in one step, so two cashiers cannot sell the same last item. Each reduction saves a `SALE` movement. If one batch fails, the earlier ones are restored.
6. **Save the sale**, with copies of names, prices and batch numbers.
7. **Update the customer:** `totalSpent` + grand total, `totalVisits` + 1.
8. **Save an activity log:** `CREATED_BILL`.

**`GET /api/billing/sales`**: query `search, status, paymentMethod, startDate, endDate, soldBy, mineOnly, page, limit`. Newest first. An employee sees everyone's sales unless `mineOnly=true` is sent (the frontend does not send it).

**`GET /api/billing/sales/:id`**: one invoice with the customer populated.

**`POST /api/billing/sales/:id/cancel`**: body `{ reason }`
1. The sale must exist and not be cancelled already.
2. Return all items that were not already returned to their batches (`SALE_RETURN` movement).
3. Set the status to `cancelled` and add the reason to the notes.
4. Reduce the customer's `totalSpent` and log `CANCELLED_BILL`.

**`POST /api/billing/sales/:id/return`**: body `{ returnedItems: [{ batchId, quantity }], reason }`
1. Find each line in the sale and check that the quantity is not more than what is left to return.
2. Put the stock back and increase `returnedQuantity`.
3. Refund = price after discount × quantity, plus tax.
4. Status becomes `refunded` if everything was returned, otherwise `partially_refunded`.
5. Reduce the customer's `totalSpent` and log `PROCESSED_REFUND`.

### 10.6 Customers (`customer.controller.js`)

| API | Logic |
|---|---|
| `GET /api/customers` | Search by name, phone or email. Highest spending first |
| `GET /api/customers/:id` | Customer, all their invoices (by id or phone) and total spending without cancelled bills |
| `POST /api/customers` | Name and phone required. Phone already used: `409` |
| `PUT /api/customers/:id` | Updates with the request body |

### 10.7 Employees, admin only (`employee.controller.js`)

| API | Logic |
|---|---|
| `GET /api/employees` | Users with role `employee` or `user`, plus the number of completed sales of each. Admins are not listed |
| `POST /api/employees` | Same checks as register, then hash the password and create the user as `active` |
| `PUT /api/employees/:id` | Updates name, phone, address, role, status. A new password of 6+ characters is hashed and saved. Email cannot change |
| `PATCH /api/employees/:id/toggle-status` | Switches `active` ↔ `inactive` |
| `GET /api/employees/:id/activity` | The last 25 sales and last 50 activity logs. The totals shown are calculated from those 25 sales only |

### 10.8 Dashboard (`dashboard.controller.js`)

**`GET /api/dashboard/admin`**: query `period` = `today`, `week`, `month`, `year` or `custom` with `startDate` and `endDate`
1. Change the period into a start and end date. The week starts on Monday.
2. `aggregate` on completed sales gives revenue, profit, number of sales and average bill.
3. Count active medicines, active categories and employees.
4. Get the stock alerts.
5. Group sales by month for the last 6 months (not affected by the period).
6. Get the latest 8 sales.

**`GET /api/dashboard/employee`**: today's completed sales total and count for the logged-in user, their last 10 sales, and up to 8 low-stock and 8 expiring alerts.

### 10.9 Upload (`upload.routes.js`)

**`POST /api/upload`**: form data with `file` and `folder`
1. Multer checks that it is an image of at most 10 MB and keeps it in memory.
2. `uploadImage` sends it to ImageKit and returns `{ url, fileId, thumbnailUrl }`.
3. If ImageKit fails, a placeholder image URL is returned instead of an error.

The page then saves this `url` with the medicine or employee.

**`GET /api/upload/auth`**: returns a signature for uploading directly from the browser. Not used.

### 10.10 Purchases, not active (`purchase.service.js`)

The planned logic is: create an order (`PO-2026-00001`) without changing stock → receive it, which creates or increases batches, updates medicine prices and saves stock movements → status becomes `Received` or `Partially Received`. An order can be cancelled unless it is fully received.

---

## 11. Frontend pages explained

### Login and Register
Check the form, call `handleLogin` or `handleRegister` from `useAuth`, then go to `/dashboard`. Register also checks that both passwords match. "Forgot password" only shows a message to contact the administrator.

### Admin dashboard
Cards for revenue, profit, average bill and number of medicines; employee and alert counts; monthly revenue and profit bars made with CSS widths (no chart library); latest sales; stock alerts. Changing the period changes `period`, `useEffect` runs, and the API is called again.

### Employee dashboard
Own sales today, number of bills, alerts, quick links and own recent invoices.

### POS billing (`PosBillingPage.jsx`)
1. **On load:** gets 8 medicines for quick buttons and up to 100 customers for the dropdown.
2. **Search:** waits 250 ms after typing stops (debounce), then calls `GET /api/medicines`. F2 moves the cursor to the search box on this page.
3. **Add to cart:** stops if there is no stock. If a customer is selected, shows a warning when an allergy word appears in the medicine name or composition. Adding the same medicine again increases the quantity, up to the available stock.
4. **Customer:** choose one, register a new one, or leave as walk-in.
5. **Totals:** discount (0, 5, 10, 15%) and tax (0, 5, 12, 18%) apply to the whole bill. The page calculates totals for display; the backend calculates the saved amounts again.
6. **Payment:** Cash (shows change), UPI or Card. These only record the method; no real payment is processed.
7. **Complete sale:** `handleCheckout` calls `createBill`, clears the cart and opens the invoice popup. Print uses `window.print()`.

### Sales history
Invoice table with search, status and payment filters, and pages of 15. Actions: view, print, return, cancel. Return and cancel buttons appear only for `completed` sales. A reason is required to cancel.

### Medicines
Table with search, filters and pages. The add/edit form uploads the image as soon as it is chosen and keeps the URL. A new medicine can include its first stock batch. The eye icon shows all batches.

### Inventory
Low-stock and near-expiry banners, and a batch table with status and expiry filters. "Add Stock Batch" fills in the price from the medicine, and keeps "days" and "date" in sync. "Adjust" adds or removes stock with a reason. "Movement Audit Log" shows the last 40 changes.

### Customers
Search, add and edit. Allergies are typed with commas and saved as a list. The profile popup shows spending and all invoices. The page shows only the first 15 customers because it has no next/previous buttons.

### Employees (admin)
Search, create, edit, reset password, activate/deactivate, and view the activity log.

---

## 12. Known gaps in the current code

These were found by reading the code. Nothing was changed. Gaps 17 and 18 were also confirmed with a small test.

### Security: fix first

| # | Gap | Where |
|---|---|---|
| 1 | **Secrets are in Git.** `backend/.env` (database, JWT, ImageKit and Redis values) is committed and the repository has a GitHub remote. Deleting the file is not enough, because it stays in the Git history. All these secrets should be replaced | `backend/.env` |
| 2 | **Anyone can become admin.** Public registration accepts `role: "admin"`, and the form offers it | `auth.controller.js:15`, `Register.jsx` |
| 3 | **Deactivated employees can still log in and work.** `status` and `isActive` are saved but never checked | `auth.controller.js:85`, `auth.middleware.js` |

### Features that do not work as expected

| # | Gap | Where |
|---|---|---|
| 4 | Purchase APIs return `404` because the routes are not connected, and there is no purchase page | `app.js` |
| 5 | Changing an existing employee's photo is not saved. The page sends a URL, but the update code only accepts a file or base64 | `employee.controller.js:130` |
| 6 | Server error messages are not shown outside login/register. Users see "Request failed with status code 400" instead of, for example, "Insufficient stock" | All `.api.js` files except auth |
| 7 | The allergy check only compares text. A customer allergic to "Penicillin" gets **no warning** for Amoxicillin, which is a penicillin. It also does not check items already in the cart when the customer is selected later | `PosBillingPage.jsx:122` |
| 8 | "Prescription required" is only a label. The sale is not stopped | `PosBillingPage.jsx` |
| 9 | Nothing sets a batch to `expired`, so the "Expired" filter normally shows nothing. Expired and out-of-stock lists are sent by the API but not shown in the alerts. Expired stock is still correctly blocked from sale | `inventory.service.js:214`, `InventoryPage.jsx` |
| 10 | The "Enter" shortcut on the POS page and "Keep me signed in" on the login page are only text; no code handles them | `PosBillingPage.jsx`, `Login.jsx` |

### Data correctness

| # | Gap | Where |
|---|---|---|
| 11 | If saving the sale fails after stock was reduced, the stock is not restored. Two bills at the same moment can also get the same invoice number, which causes exactly this failure. A MongoDB transaction would solve it | `billing.service.js:26` |
| 12 | The backend trusts the `unitPrice` and discount sent by the browser, and accepts cash lower than the total | `billing.service.js:26` |
| 13 | A return with a negative quantity is not rejected by the API | `billing.service.js:321` |
| 14 | The dashboard counts only `completed` sales. After a partial refund, the whole sale disappears from revenue and profit | `dashboard.controller.js:11` |
| 15 | Cancelling a partly refunded sale through the API subtracts the full total from the customer again. The UI hides this button | `billing.service.js:267` |

### Limits and smaller points

| # | Gap | Where |
|---|---|---|
| 16 | 100 requests per 15 minutes per IP is low. All computers in one shop usually share one IP, and the alert bell alone uses 15 per open tab. The limiter also runs before CORS, so the browser shows a network error instead of the "too many requests" message | `app.js` |
| 17 | `hpp` has no effect on URL parameters in Express 5, so `?category=A&category=B` still arrives as a list | `app.js` |
| 18 | The email rule rejects valid addresses such as `a@b.info` and `a+x@b.com` | `user.model.js` |
| 19 | If the refresh token is no longer valid, the user stays on the page with errors until they reload | `auth.api.js` |
| 20 | `npm test` and `npm run seed` use the database in `.env`. The test creates records, and the seed resets the sample batches. Do not run them on real data | `backend/src/utils` |

---

## 13. Full example: one sale from start to end

Sarah, an employee, sells 2 strips of a medicine.

1. **Login.** `Login.jsx` sends the email and password. The backend checks the hash, returns the access token and sets the refresh cookie. Sarah sees the employee dashboard.
2. **Open POS.** React Router shows `/pos`. `ProtectedRoute` sees a logged-in user and allows it.
3. **Search.** Sarah types a name. After 250 ms, axios adds the token and calls `GET /api/medicines?search=...`.
4. **Backend check.** `authenticateToken` verifies the token and loads Sarah. The controller finds the medicines and adds up their stock.
5. **Cart.** Sarah clicks the medicine and sets the quantity to 2. This is only in React state.
6. **Checkout.** `POST /api/billing/create-bill`. `authorize` checks the role, then `billing.service`:
   - picks the batch that expires first,
   - calculates tax, discount and profit,
   - reduces the batch from, say, 50 to 48.
7. **Saved in MongoDB:**

   | Collection | Change |
   |---|---|
   | `InventoryBatch` | `quantity` −2 |
   | `StockMovement` | New `SALE` record |
   | `Sale` | New invoice |
   | `Customer` | Spending and visits increase (if not a walk-in) |
   | `EmployeeActivity` | New `CREATED_BILL` record |

8. **Invoice.** The sale comes back as JSON, the cart is cleared, and the invoice popup opens for printing.
9. **Admin view.** When the admin opens the dashboard, `aggregate` includes this sale in revenue and profit, and Sarah's activity log shows the bill.

# Cafinity POS

Cafinity is a point-of-sale system for a café. It covers the floor plan and table orders, a customer QR menu, a kitchen display, delivery handoff, payments, cash sessions, promotions, and sales reporting. The frontend is React with Vite. The backend is an Express API with Socket.io for live updates.

The code was renamed from "Odoo Cafe". Some infrastructure names and docs still use the old name.

## Contents

- [Architecture](#architecture)
- [Features by role](#features-by-role)
- [Project layout](#project-layout)
- [Data model](#data-model)
- [API reference](#api-reference)
- [Real-time events](#real-time-events)
- [Local setup](#local-setup)
- [Scripts](#scripts)
- [Configuration](#configuration)
- [Deployment](#deployment)
- [Known issues](#known-issues)

## Architecture

```
 Browser (React + Vite)           Customer phone (QR menu)
   fetch + Bearer JWT               fetch (no login)
   Socket.io                        Socket.io
        |                                |
        v                                v
 +------------------------------------------------+
 | Express 5 API + Socket.io   (backend/server.js)|
 |   routes/ -> controllers/ -> models/           |
 +------------------------------------------------+
        |
        | pg (node-postgres)
        v
 PostgreSQL (Aurora in AWS)
   table "documents": id, collection, data (JSONB)
```

The backend stores data in PostgreSQL, not MongoDB, even though `mongoose` is listed in `backend/package.json`. `backend/registerMock.js` intercepts every `require('mongoose')` and returns `backend/config/mongooseMock.js`. That file is a small Mongoose-like ORM. It saves each document as a JSONB row in one table, and it supports `find`, `findOne`, `findById`, `create`, `save`, `populate`, `distinct`, and `countDocuments`. It loads the whole collection and filters in Node, so it suits small datasets only.

Backend layers:

- **Routes** (`backend/routes/`) attach guards. `protect` checks the JWT, and `admin` checks the role.
- **Controllers** (`backend/controllers/`) hold the business logic and call the models directly. There is no service layer.
- **Models** (`backend/models/`) define the schemas. For example, `User` hashes its password in a pre-save hook.

## Features by role

Roles are `Admin`, `Cashier`, `Kitchen`, and `Servant`. The frontend reads the role from `sessionStorage` to choose which pages to show. The backend enforces access on some routes only. See [Known issues](#known-issues).

| Area | Who uses it | What it does |
| --- | --- | --- |
| Floor plan (`/floor`) | Admin, Cashier | Shows tables as Vacant or Active. Opens a table's order screen. |
| Order entry (`/order/:tableId`) | Admin, Cashier | Adds menu items to a table, sends them to the kitchen, and opens the payment modal. |
| Payments | Admin, Cashier | Settles a bill with a payment method, applies a coupon discount, and can email a receipt. |
| Customer QR menu (`/menu/:tableId`) | Customers, no login | Orders from the table's QR code. Each QR visitor gets a `qrSessionId`, so one table can hold several separate bills. Checks the table's seat count. Suggests faster items when the wait is 10 minutes or more. Customers can mark a bill "claimed paid". |
| Kitchen Display (`/kds`) | Admin, Kitchen | Shows open order tickets, sorted by wait time and cooking time. Items move through ToCook, Preparing, and Completed. |
| Servant portal (`/servant`) | Admin, Servant | Delivery view for servants. The dispatch endpoint behind it is a mock that emits a fixed event. |
| Pending verifications | Cashier | Lists payments that customers claimed. The cashier confirms or rejects each one. |
| Cash sessions | Cashier | Opens a session with starting cash and closes it with the counted cash. |
| Dashboard (`/dashboard`) | Admin | Shows today's revenue and completed orders, the last 7 days of sales, and popular items. |
| Reports (`/reports`) | Admin | Shows totals, a sales trend, top products, top categories, and top orders. |
| Menu manager (`/menu-manager`) | Admin | Creates, edits, and deletes categories and products. A product has a price, tax, cooking time, and a KDS flag. |
| Marketing (`/marketing`) | Admin | Creates coupons (manual codes) and promotions (automatic discounts). |
| Employees (`/employees`) | Admin | Creates staff accounts, archives them, and resets passwords. |
| Customer display (`/customer-display`) | Anyone with the page open | Shows the current order to the customer. It listens for `cfd_*` socket events. |

## Project layout

```
CafePOS/
├── backend/
│   ├── server.js              Entry point: mounts routes, starts Socket.io
│   ├── registerMock.js        Redirects require('mongoose') to the shim
│   ├── config/
│   │   ├── db.js              Calls the shim's connect with MONGO_URI
│   │   └── mongooseMock.js    PostgreSQL-backed Mongoose-like ORM
│   ├── routes/                One router per area (orders, payments, kds, ...)
│   ├── controllers/           Business logic per area
│   ├── models/                Schemas: Order, OrderItem, Table, Floor, ...
│   ├── middleware/auth.js     protect (JWT) and admin (role) guards
│   ├── utils/                 generateToken, aiExpeditor (unused)
│   ├── seeder.js              Clears data and seeds tables and menu
│   ├── seedMenu.js, seedOrders.js, seedHistory.js   Extra demo data scripts
│   ├── fixDates.js, dumpDB.js, fetch_logs.js        One-off maintenance scripts
│   ├── test*.js               Manual scripts, not a test suite
│   ├── Dockerfile             development and production stages
│   └── docker-compose*.yml    Local stack with PostgreSQL, and prod stack
├── frontend/
│   ├── src/
│   │   ├── main.jsx, App.jsx  Entry point, providers, routes
│   │   ├── config.js          API_URL from VITE_API_URL
│   │   ├── contexts/          SocketContext, NotificationContext
│   │   ├── components/        One component per screen
│   │   └── utils/             pdfGenerator and helpers
│   └── vite.config.js
├── infra/                     Terraform for ECS, ALB, API Gateway, IAM, secrets
├── deploy.sh, push_image.sh, push_image.ps1, start.sh, stop.sh
├── aws_architecture_analysis.md   Older architecture notes (partly outdated)
└── README.md
```

## Data model

The table below lists each model and what it stores. Order and OrderItem are separate collections. An item points to its order by `order` id.

| Model | Key fields | Notes |
| --- | --- | --- |
| `Floor` | `name` | Groups tables. |
| `Table` | `tableNumber`, `floor`, `seats`, `status` (Vacant, Active) | Status changes when orders start and when bills are settled. |
| `Category` | `name`, `color` | Groups products on the menu. |
| `Product` | `name`, `price`, `tax`, `cookingTime`, `kdsAssigned`, `category` | `cookingTime` in minutes drives wait estimates. |
| `Order` | `orderNumber`, `table`, `session`, `customer`, `qrSessionId`, `channel`, `status`, `paymentStatus`, `paymentMethod`, `subtotal`, `tax`, `discount`, `total` | `channel` is QR, Cashier, or Waitstaff. `status` runs Pending, Preparing, Ready, Served, Completed, Cancelled. `paymentStatus` runs Unpaid, PendingVerification, Paid. |
| `OrderItem` | `order`, `product`, `quantity`, `unitPrice`, `kdsStatus`, `priorityScore` | `kdsStatus` runs ToCook, Preparing, Completed, NotRequired. |
| `User` | `name`, `email`, `passwordHash`, `role`, `status`, `isArchived` | Roles: Admin, Cashier, Kitchen, Servant. |
| `POSSession` | `sessionNumber`, `status`, `startingCash`, `expectedEndingCash`, `actualEndingCash`, `metricsSnapshot` | One open session at a time. |
| `Promotion` | `type` (Order or Product), `discountType`, `discountValue`, `minOrderAmount`, `minQuantity`, `targetProduct`, `isActive` | Applied automatically. Only the single best promotion counts. |
| `Coupon` | `code` (uppercase), `discountType`, `discountValue`, `isActive` | Entered manually at payment. |
| `OrderEvent` | Event log schema | Defined but not written by any code yet. |

Relations: Floor has many Tables. Table has many Orders. Order has many OrderItems. OrderItem refers to a Product. Product belongs to a Category.

## API reference

All routes are under `/api`. "Bearer" means the request needs an `Authorization: Bearer <token>` header from `/api/auth/login`. "Admin" means the token's user must have the Admin role.

| Area | Method and path | Auth |
| --- | --- | --- |
| Auth | `POST /auth/login`, `POST /auth/register` | None. Register as Admin needs `rootPassword`. |
| Floors and tables | `GET /floors`, `POST /floors`, `DELETE /floors/:id`, `POST /tables`, `PUT /tables/:id`, `DELETE /tables/:id`, `PUT /tables/:id/status` | `GET /floors` and status update need Bearer. The rest need Admin. |
| Categories | `GET /categories`, `POST /categories`, `PUT /categories/:id`, `DELETE /categories/:id` | Writes need Admin. |
| Products | `GET /products`, `GET /products/alternatives/:productId`, `POST /products`, `PUT /products/:id`, `DELETE /products/:id` | Writes need Admin. |
| Orders | `POST /orders` (create), `GET /orders`, `PUT /orders/:id/status` | Create is public. The others need Bearer. |
| KDS | `GET /kds/tickets`, `PUT /kds/item/:itemId/status` | None. The `protect` guard is imported but not applied. |
| Payments | `GET /payments/bill/:tableId`, `POST /payments/settle`, `POST /payments/claim`, `POST /payments/reject`, `GET /payments/pending`, `POST /payments/receipt/email` | None. Listed as public for the QR app. |
| Sessions | `POST /sessions/open`, `POST /sessions/close`, `GET /sessions/active`, `GET /sessions/past` | Bearer. |
| Analytics | `GET /analytics`, `GET /analytics/reports` | `/analytics` needs Bearer. `/reports` needs Admin. |
| Coupons | `GET /coupons/validate`, `GET /coupons`, `POST /coupons`, `PUT /coupons/:id`, `DELETE /coupons/:id` | Validate is public. The rest need Admin. |
| Promotions | `GET /promotions`, `POST /promotions`, `PUT /promotions/:id`, `DELETE /promotions/:id` | Admin. |
| Users | `GET /users`, `POST /users`, `PUT /users/:id/archive`, `PUT /users/:id/password`, `DELETE /users/:id` | Admin. |
| Admin | `POST /admin/reset-demo` | Bearer only. Deletes orders and resets tables, so it should need Admin. |
| Dispatch | `POST /dispatch/assign` | None. Mock. |

Request bodies used by the main flows:

- `POST /orders`: `{ tableId, channel, items: [{ product, quantity, unitPrice, taxRate }], qrSessionId?, customerId? }`. The server trusts `unitPrice` and `taxRate` from the request.
- `POST /payments/settle`: `{ tableId, paymentMethod, appliedDiscount?, couponCode?, qrSessionId? }`. `paymentMethod` is stored as sent. The Order schema allows only Online, Cashier, Servant, or None.
- `POST /sessions/open`: `{ startingCash }`. `POST /sessions/close`: `{ actualEndingCash }`.

## Real-time events

The server broadcasts these events through Socket.io. Clients connect to the same origin as the API.

| Event | Sent when |
| --- | --- |
| `order_created` | A new order is placed. |
| `table_state_changed` | A table becomes Active or Vacant. |
| `kds_refresh_needed` | The kitchen view should reload tickets. |
| `kitchen_ready`, `order_served` | An order status changes to Ready or Served. |
| `payment_verified` | A bill is settled or a claim is verified. |
| `analytics_updated` | Dashboard figures may have changed. |
| `cfd_update`, `cfd_payment`, `cfd_complete` | Relayed from one client to all other clients for the customer display. |

## Local setup

### Prerequisites

- Node.js 20 or later. The backend Docker image uses Node 20.
- PostgreSQL 15 or 16. Docker is the easiest way to run it.

### 1. Start PostgreSQL

```bash
docker run -d --name cafinity-pg -p 5432:5432 \
  -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=odoocafe \
  postgres:16
```

### 2. Start the backend

```bash
cd backend
npm install
MONGO_URI=mongodb://local \
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/odoocafe \
JWT_SECRET=change-me \
PORT=5000 \
node server.js
```

`MONGO_URI` must be set and must start with `mongodb`. The value is a placeholder. The real connection string comes from `DATABASE_URL`. The backend creates its table on startup.

### 3. Load demo data

```bash
cd backend
MONGO_URI=mongodb://local DATABASE_URL=postgresql://postgres:postgres@localhost:5432/odoocafe JWT_SECRET=change-me \
node seeder.js
```

This clears the core collections, then creates one floor, 10 tables (101 to 110), 5 categories, and 20 products. It creates no users.

### 4. Create staff accounts

Accounts must be registered through the API or the UI. Admins need the root password (`ROOT_ADMIN_PASSWORD`, which defaults to `odoomasterkey`).

```bash
curl -X POST http://localhost:5000/api/auth/register -H 'Content-Type: application/json' \
  -d '{"name":"Admin","email":"admin@local.test","password":"change-me","role":"Admin","rootPassword":"odoomasterkey"}'
```

Cashier, Kitchen, and Servant accounts need only `name`, `email`, `password`, and `role`.

### 5. Start the frontend

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173. The frontend calls `http://localhost:5000` by default. Set `VITE_API_URL` to use another backend.

If `npm ci` fails with a lockfile error, the lockfile is out of sync with `package.json`. Use `npm install` instead. That rewrites `package-lock.json`, so review the diff.

## Scripts

Backend scripts run with `node` from the `backend/` folder. Only `seed` is wired into `package.json`.

| Script | Purpose |
| --- | --- |
| `npm start` / `npm run dev` | Run the server, with nodemon in dev. |
| `npm run seed` (`seeder.js`) | Clear core data and seed a floor, tables, categories, and products. |
| `seedMenu.js` | Reset and reseed categories and products only. |
| `seedOrders.js` | Insert random orders. |
| `seedHistory.js` | Insert about 150 orders with past timestamps, for report demos. |
| `fixDates.js` | One-off migration that fills missing `createdAt` and `updatedAt` on orders. |
| `dumpDB.js` | Print tables and orders. |
| `testBill.js`, `test_flow.js`, `testOrder.js` | Manual checks against a live database. |
| `test-db.js` | Checks that PostgreSQL responds. |
| `test-iam.js` | Checks IAM database login. It points at a hardcoded production host, so do not run it locally. |
| `fetch_logs.js` | Reads CloudWatch logs from a hardcoded log stream. |

The frontend scripts are `npm run dev`, `npm run build`, `npm run lint`, and `npm run preview`.

There is no automated test suite. No script checks that it is pointed at a local database. Every script uses whatever `MONGO_URI` and `DATABASE_URL` point to, so check those values before running one.

## Configuration

Set these environment variables for the backend. Use `backend/.env` for local runs (it is gitignored), or pass them to the process.

| Variable | Required | Purpose |
| --- | --- | --- |
| `MONGO_URI` | Yes | Must start with `mongodb`. The shim ignores the host and reads `DATABASE_URL`. |
| `DATABASE_URL` | Yes | PostgreSQL connection string. Defaults to a localhost URL when unset. |
| `JWT_SECRET` | Yes | Signs login tokens. Tokens last 30 days. |
| `PORT` | No | HTTP port. Defaults to 5000. |
| `NODE_ENV` | No | Set to `production` to turn on TLS for the database connection (certificate checks are off). |
| `ROOT_ADMIN_PASSWORD` | No | Needed to register an Admin account. Defaults to `odoomasterkey`, which should be changed. |
| `EMAIL_USER`, `EMAIL_PASS` | No | Gmail account for sending receipts. Without them, receipts go to a test inbox and the API returns a preview URL. |
| `GROQ_API_KEY` | No | Read by `utils/aiExpeditor.js`, which nothing calls. |

Frontend variable: `VITE_API_URL` sets the backend URL. It defaults to `http://localhost:5000`.

## Deployment

The production target is AWS:

- **Container:** `backend/Dockerfile` builds a `node:20-alpine` image. It runs as the non-root `node` user, installs only production dependencies, and includes a health check. The image also copies the seed scripts.
- **Compute:** ECS Fargate runs one task behind a public Application Load Balancer. The task has 256 CPU and 512 MB of memory.
- **Gateway:** An API Gateway HTTP API forwards all paths to the load balancer.
- **Database:** An existing Aurora PostgreSQL cluster. Terraform reads it as a data source. The app connects with an IAM auth token when the host is an Amazon endpoint.
- **Secrets:** Secrets Manager holds the database URL, JWT secret, and email credentials. ECS injects them into the task.
- **Infrastructure code:** `infra/` contains the Terraform. `deploy.sh` runs `terraform init`, `validate`, and `plan`.

Deploy steps:

1. Run `./deploy.sh` to plan the Terraform changes.
2. Run `./push_image.sh` (or `push_image.ps1` on Windows). It builds the image, pushes it to ECR, and forces a new ECS deployment.
3. Use `./stop.sh` and `./start.sh` to scale the service to 0 or 1 task.

For a local Docker stack, `backend/docker-compose.yml` runs the backend with a bind mount and a PostgreSQL container. It loads `backend/.env`. `docker-compose.prod.yml` runs only the backend and expects an external database.

The frontend has no Dockerfile or hosting setup. Build it with `npm run build`, and serve `frontend/dist` from any static host.

## Known issues

These come from reading the code and from testing a local instance. They are listed by area. Fix the security items before exposing the API to a network.

**Security**

- Payment routes (`/api/payments/*`) and the KDS routes have no login check. Anyone can settle bills, change item status, or read the open tickets.
- `POST /api/admin/reset-demo` checks for a login, not the Admin role. A Cashier can wipe orders.
- `POST /api/orders` trusts the `unitPrice` and `taxRate` in the request. Orders can be placed at any price. Testing this locally created an order at 0.01 per item.
- `settleBill` applies the `appliedDiscount` value from the request, with no check against a coupon or a cap. A bill can be reduced to zero.
- `/api/dispatch/assign` is public.
- Creating an Admin needs the root password, but the default `odoomasterkey` is in the source. Set `ROOT_ADMIN_PASSWORD` in every deployed environment.
- Archived users keep access until their token expires, because `protect` does not check `isArchived`.
- Socket.io accepts connections from any origin without a login.
- The database connection in production skips certificate verification (`rejectUnauthorized: false`).
- `infra/secrets.tf` contains a plain-text database password, and the file is tracked in git.
- `infra/testApi.js` and `test-iam.js` point at production.

**Correctness**

- Cash sales are not counted in cash sessions. `createOrder` never sets `Order.session`, so the expected cash on a closing session equals the starting cash.
- Payment method values from the UI (`Cash`, `Card`, `UPI`) do not match the enum in the Order schema (`Online`, `Cashier`, `Servant`, `None`).
- Some Mongoose methods are missing from the shim (`findByIdAndDelete`, static `deleteOne`, `bulkWrite`). Coupon and promotion deletes, table and user deletes, and the AI helper fail as a result.
- Unique constraints (for example, on user email, coupon code, and order number) are not enforced.
- Order and item writes, and the multi-order updates in payments, are not wrapped in transactions. A failure partway through leaves partial data.
- `settleBill` emits `payment_verified` using `table._id` outside the check that the table exists.
- Re-running `seeder.js` duplicates floors, because it does not clear the `Floor` collection.
- The frontend listens for `new_kitchen_ticket`, `kitchen_ticket_completed`, and `payment_completed`, but the backend never emits them.
- `CustomerMenu` calls `GET /api/tables/public/:id`, which the backend does not define.
- The server accepts requests before the database connects (`connectDB()` is not awaited).
- The shim loads the whole collection on each query, so it will not scale.

**Dead code**

- `OrderEvent` is never written. `utils/aiExpeditor.js` is never called. `SessionManager.jsx` and `CustomCursor.jsx` are not imported. Cognito is provisioned in Terraform but the app does not use it.

**Stale docs**

- `aws_architecture_analysis.md` describes MongoDB Atlas, S3, and CloudFront, none of which the app uses.
- `frontend/FRONTEND_DOCUMENTATION.md` says the app stores the session in `localStorage`. It uses `sessionStorage`.
- The `frontend/package-lock.json` is out of sync with `package.json`.

English | [简体中文](README.zh-CN.md)

# NexCart

A full-stack e-commerce demo with three roles (consumer, merchant, admin). It has a React frontend, an Express + MongoDB API, JWT authentication, and placeholder hooks for AWS services.

## Features

**Consumer** (`customer` role)
- Browse active products
- Server-side cart: add items, change quantity, remove items
- Checkout: the order is validated against stock, stock is decremented, and a flat $2.99 platform fee is added
- View order history and profile

**Merchant** (`merchant` role)
- View the product catalog and toggle a product between `Active` and `Inactive`
- View orders that contain the merchant's products, with a per-merchant subtotal
- Update order status (`Confirmed`, `Paid`, `Shipped`, `Delivered`, `Cancelled`)
- Wallet: view balance, simulate receiving a payment, withdraw funds

**Admin** (`admin` role)
- Overview: total users, products, orders, open alerts, revenue
- Read-only lists of users, orders and products
- Security alerts: list them and mark them resolved

**Platform**
- Register and sign in per role. The same username can exist once per role.
- Passwords are hashed with bcryptjs. Stateless JWT is sent as a `Bearer` token.
- Role-based access control on every protected route
- Health and AWS-status endpoints
- AWS integration stubs (S3, SNS, CloudWatch, Cognito), switched by environment flags. See [Optional AWS integration](#optional-aws-integration).

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 19, Vite 8, Tailwind CSS 4, shadcn/ui (Radix UI), Framer Motion, lucide-react |
| Backend | Node.js (ES modules), Express 4, Mongoose 8 |
| Database | MongoDB |
| Auth | JWT (`jsonwebtoken`), bcryptjs |
| Optional cloud | AWS S3, SNS, CloudWatch, Cognito (placeholders only, no AWS SDK calls yet) |

## Architecture

```mermaid
flowchart LR
    Browser["React SPA<br/>(Vite, port 5173)"]
    API["Express API<br/>(port 4000, /api/*)"]
    DB[("MongoDB<br/>nexcart_demo")]
    AWS["AWS placeholders<br/>S3 · SNS · CloudWatch · Cognito"]

    Browser -- "fetch + JWT Bearer" --> API
    API -- "Mongoose" --> DB
    API -. "optional, behind AWS_USE_* flags<br/>(currently logs only)" .-> AWS
```

- The frontend calls `VITE_API_BASE_URL`. If `VITE_USE_AWS_API_GATEWAY=true`, it calls `VITE_AWS_API_GATEWAY_URL` instead.
- The JWT is stored in `localStorage` under the key `nexcart_token`.
- The API checks the token (`middleware/auth.js`) and then the user's role (`middleware/role.js`).

## Project Structure

```
NexCart/
├── LICENSE
├── README.md / README.zh-CN.md
└── nexcart-demo/
    ├── nexcart-backend/
    │   ├── .env.example            # Backend environment template
    │   ├── scripts/                # Seed scripts: users, products, orders, alerts
    │   └── src/
    │       ├── server.js           # Express app entry: routes, health check, error handlers
    │       ├── config/             # appConfig.js (env parsing), db.js (MongoDB connection)
    │       ├── middleware/         # auth.js (JWT check), role.js (role guard)
    │       ├── models/             # Mongoose models: User, Product, Cart, Order, Alert
    │       ├── routes/             # auth, products, customer, merchant, admin, aws
    │       ├── services/           # authProvider, logging, notification, storage (AWS-ready stubs)
    │       └── utils/jwt.js        # Sign and verify tokens
    └── nexcart-frontend/
        ├── .env.example            # Frontend environment template
        ├── vite.config.js          # Vite + React + Tailwind, "@" alias to src/
        └── src/
            ├── App.jsx             # Picks the page by logged-in role
            ├── api/                # fetch wrapper (client.js) and one module per API area
            ├── hooks/              # useAuth, useCustomerData, useMerchantData, useAdminData
            ├── pages/              # AuthPage, CustomerPage, MerchantPage, AdminPage
            ├── components/         # UI by role: auth, customer, merchant, admin, common, ui
            └── utils/              # token storage, guards, formatting
```

## Getting Started

### Prerequisites

- Node.js `^20.19.0` or `>=22.12.0` (required by Vite 8)
- npm (bundled with Node.js)
- MongoDB: a local server on `mongodb://127.0.0.1:27017`, or a MongoDB Atlas connection string

### 1. Backend

```bash
cd nexcart-demo/nexcart-backend
npm install
cp .env.example .env
```

Edit `.env` and set at least `MONGODB_URI` and `JWT_SECRET`. Then start the API:

```bash
npm start
```

The API runs on `http://localhost:4000`. Check it with:

```bash
curl http://localhost:4000/api/health
```

`npm run dev` runs the same command as `npm start`. There is no file watcher.

### 2. Seed data (optional)

Run these in order, from `nexcart-demo/nexcart-backend`. Products need the seeded merchant, and orders need customers and products.

```bash
npm run seed:users
```

```bash
npm run seed:products
```

```bash
npm run seed:orders
```

```bash
npm run seed:alerts
```

- `seed:users` creates three demo accounts. All use the password `123456`.

  | Role to select | Username | Password |
  |------|----------|----------|
  | Consumer | `consumer` | `123456` |
  | Merchant | `merchant` | `123456` |
  | Administrator | `admin` | `123456` |

- `seed:users`, `seed:products` and `seed:alerts` are safe to re-run. They update or skip records that already exist.
- `seed:orders` adds a new batch of random orders every time it runs.

### 3. Frontend

Open a new terminal:

```bash
cd nexcart-demo/nexcart-frontend
npm install
cp .env.example .env
npm run dev
```

The app runs on `http://localhost:5173`.

> [!WARNING]
> **Known CORS issue.** The backend does not register any CORS middleware yet. The frontend (port 5173) and the API (port 4000) are different origins, so the browser blocks the frontend's API calls. The page loads, but sign-in and data requests fail. A preflight request to the API returns 200 with no `Access-Control-Allow-*` headers.
>
> - The API itself works. Requests from `curl` or Postman are not affected, because CORS is enforced only by browsers.
> - Setting `FRONTEND_URL` or `CORS_ORIGIN` has no effect until the middleware is registered.
> - The fix is to register the already-installed `cors` package in `src/server.js` using the existing `allowedOrigins` list. See [Possible Improvements](#possible-improvements).

Other frontend scripts:

```bash
npm run build
```

```bash
npm run preview
```

```bash
npm run lint
```

## Environment Variables

Both apps ship a `.env.example`. Copy it to `.env`. `.env` files are git-ignored.

### Backend (`nexcart-demo/nexcart-backend/.env`)

| Variable | Purpose | Required | Example |
|----------|---------|----------|---------|
| `PORT` | API port | No (default `4000`) | `4000` |
| `MONGODB_URI` | MongoDB connection string. The server exits if it is missing. | Yes | `mongodb://127.0.0.1:27017/nexcart_demo` |
| `JWT_SECRET` | Secret used to sign JWTs | Yes | `change_me_to_a_long_random_string` |
| `JWT_EXPIRES_IN` | Token lifetime | No (default `1d`) | `1d` |
| `FRONTEND_URL` | Frontend origin(s), comma-separated. Collected into the CORS allow-list (no effect yet, see the CORS note above). | No | `http://localhost:5173` |
| `CORS_ORIGIN` | Extra allowed origin(s), comma-separated. Not in `.env.example`. No effect yet. | No | `https://example.com` |
| `APP_ENV` | Environment name. Error details are returned only when it is `development`. | No (default `local`) | `local` |
| `AUTH_PROVIDER` | `local` or `cognito`. `cognito` only logs for now; tokens are still local JWTs. | No (default `local`) | `local` |
| `AWS_REGION` | AWS region | No (default `us-east-1`) | `us-east-1` |
| `AWS_USE_S3` | Turn on the S3 storage stub | No (default `false`) | `false` |
| `AWS_USE_SNS` | Turn on the SNS notification stub | No (default `false`) | `false` |
| `AWS_USE_CLOUDWATCH` | Turn on the CloudWatch logging stub | No (default `false`) | `false` |
| `AWS_USE_COGNITO` | Turn on the Cognito auth stub | No (default `false`) | `false` |
| `AWS_S3_BUCKET` | Bucket name used to build S3 URLs | Only if `AWS_USE_S3=true` | `nexcart-assets` |
| `AWS_SNS_TOPIC_ARN` | SNS topic (logged only) | No | `arn:aws:sns:us-east-1:123456789012:nexcart-alerts` |
| `AWS_COGNITO_USER_POOL_ID` | Cognito user pool. Read into config, not used yet. | No | `us-east-1_XXXXXXXXX` |
| `AWS_COGNITO_CLIENT_ID` | Cognito app client. Read into config, not used yet. | No | `xxxxxxxxxxxxxxxxxxxxxxxxxx` |

### Frontend (`nexcart-demo/nexcart-frontend/.env`)

Vite only exposes variables that start with `VITE_`. Restart `npm run dev` after you change them.

| Variable | Purpose | Required | Example |
|----------|---------|----------|---------|
| `VITE_API_BASE_URL` | Base URL of the Express API | No (default `http://localhost:4000/api`) | `http://localhost:4000/api` |
| `VITE_USE_AWS_API_GATEWAY` | When `true`, use the API Gateway URL instead | No (default `false`) | `false` |
| `VITE_AWS_API_GATEWAY_URL` | API base URL behind API Gateway, including any `/api` prefix | Only if `VITE_USE_AWS_API_GATEWAY=true` | `https://abc123.execute-api.us-east-1.amazonaws.com/api` |
| `VITE_AWS_REGION` | Reserved. Not read by the code yet. | No | `us-east-1` |
| `VITE_USE_AWS_COGNITO` | Reserved. Not read by the code yet. | No | `false` |
| `VITE_AWS_COGNITO_USER_POOL_ID` | Reserved. Not read by the code yet. | No | `us-east-1_XXXXXXXXX` |
| `VITE_AWS_COGNITO_CLIENT_ID` | Reserved. Not read by the code yet. | No | `xxxxxxxxxxxxxxxxxxxxxxxxxx` |
| `VITE_AWS_S3_PUBLIC_BASE_URL` | Reserved. Not read by the code yet. | No | `https://nexcart-assets.s3.amazonaws.com` |

## API Reference

All routes are under `/api`. "Auth" means a valid `Authorization: Bearer <token>` header. The role column lists who may call the route.

### Health and auth

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| GET | `/api/health` | Service status and AWS flags | No |
| POST | `/api/auth/register` | Register (`fullName`, `email`, `username`, `password`, `role`) | No |
| POST | `/api/auth/login` | Log in (`username`, `password`, `role`) and get a JWT | No |
| POST | `/api/auth/logout` | Log the logout. The client deletes the token. | Yes |
| GET | `/api/auth/me` | Current user | Yes |

### Products

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| GET | `/api/products` | Customers get active products. Merchants get all products. Admins get 403. | Yes (customer, merchant) |

### Customer

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| GET | `/api/customer/cart` | Get cart | Yes (customer) |
| POST | `/api/customer/cart/items` | Add an item to the cart | Yes (customer) |
| PATCH | `/api/customer/cart/items/:productId` | Change item quantity | Yes (customer) |
| DELETE | `/api/customer/cart/items/:productId` | Remove an item | Yes (customer) |
| POST | `/api/customer/orders` | Place an order. Checks stock, decrements it, clears the cart. | Yes (customer) |
| GET | `/api/customer/orders` | Own order history | Yes (customer) |

### Merchant

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| GET | `/api/merchant/wallet` | Wallet balance and payout info | Yes (merchant) |
| POST | `/api/merchant/wallet/receive` | Add funds (simulated; default amount 500) | Yes (merchant) |
| POST | `/api/merchant/wallet/withdraw` | Withdraw funds (default amount 200, capped at balance) | Yes (merchant) |
| PATCH | `/api/merchant/products/:id/toggle` | Toggle product `Active` / `Inactive` | Yes (merchant) |
| GET | `/api/merchant/orders` | Orders containing this merchant's items | Yes (merchant) |
| PATCH | `/api/merchant/orders/:id/status` | Update order status | Yes (merchant) |

### Admin

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| GET | `/api/admin/dashboard` | Platform totals and revenue | Yes (admin) |
| GET | `/api/admin/users` | All users | Yes (admin) |
| GET | `/api/admin/orders` | All orders | Yes (admin) |
| GET | `/api/admin/products` | All products | Yes (admin) |
| GET | `/api/admin/alerts` | All alerts | Yes (admin) |
| PATCH | `/api/admin/alerts/:id/resolve` | Mark an alert resolved | Yes (admin) |

### AWS stubs

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| GET | `/api/aws/status` | Region and AWS service flags | No |
| POST | `/api/aws/storage/upload-url` | Returns a local or S3-style file URL. Nothing is uploaded. | Yes (merchant, admin) |
| POST | `/api/aws/notifications/test` | Sends a test alert through the notification stub | Yes (admin) |
| POST | `/api/aws/metrics/event` | Logs a custom metric event | Yes (any role) |

## Optional AWS Integration

The backend has an AWS-ready service layer in `src/services/`. Every service is a stub today: it logs the request and returns a placeholder result. The project has no AWS SDK dependency.

| Flag | Service file | Current behavior when `true` |
|------|--------------|------------------------------|
| `AWS_USE_S3` | `storageService.js` | Returns `https://<bucket>.s3.<region>.amazonaws.com/<file>`. No upload. |
| `AWS_USE_SNS` | `notificationService.js` | Logs an "SNS-ready" alert. Nothing is published. |
| `AWS_USE_CLOUDWATCH` | `loggingService.js` | Adds a `[CloudWatch-ready]` prefix to console logs |
| `AWS_USE_COGNITO` | `authProvider.js` | Logs a "Cognito-ready" message, then issues a local JWT |

## Screenshots

![Sign in](docs/screenshot-auth.png)
![Consumer storefront](docs/screenshot-customer.png)
![Merchant dashboard](docs/screenshot-merchant.png)
![Admin dashboard](docs/screenshot-admin.png)

## Possible Improvements

These come from what is already in the code:

- **CORS:** `server.js` builds an `allowedOrigins` list from `FRONTEND_URL` and `CORS_ORIGIN`, and the `cors` package is installed, but no CORS middleware is registered. The list is only logged.
- **Real AWS calls:** replace the S3, SNS, CloudWatch and Cognito stubs with AWS SDK calls. The config keys already exist.
- **Cognito sign-in:** `AUTH_PROVIDER`, `AWS_COGNITO_*` and `VITE_AWS_COGNITO_*` are defined but not used.
- **Login hardening:** the `User` model has `failedLoginCount`, `captchaAnswer` and `captchaExpiresAt`. The count is updated, but there is no lockout or CAPTCHA check yet.
- **Admin sign-up:** `/api/auth/register` accepts `role: "admin"` from anyone.
- **Merchant products:** merchants see all products and can toggle any product. There is no ownership check and no create or edit endpoint.
- **Admin actions:** the users list is read-only. The `isActive` flag is enforced at login but cannot be changed from the API.
- **Hard-coded values:** the merchant payout account and settlement cycle, the $2.99 platform fee, and a deployed Amplify URL in the CORS list.
- **Tooling:** no automated tests, and the backend has no lint or watch script.

## License

Licensed under the [Apache License 2.0](LICENSE).

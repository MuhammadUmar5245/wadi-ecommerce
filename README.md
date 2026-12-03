# Bilingual E-Commerce & Store Management Platform

**A full-stack, bilingual (English / Arabic, RTL) online store with a complete back office. Customers browse, buy and track orders; staff manage products, stock, orders and customers; administrators manage coupons, users and financial reports.**

![Next.js](https://img.shields.io/badge/Next.js-14-black) ![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6) ![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748) ![Tailwind](https://img.shields.io/badge/Tailwind-shadcn%2Fui-38BDF8) ![Docker](https://img.shields.io/badge/Docker-ready-2496ED)

Built for the Gulf market: prices in OMR with three decimals, 5% VAT, all 11 Omani governorates and their wilayats, and full Arabic right-to-left support. The demo runs as a sample trading and contracting store, **Wadi Al Ghubaitah**.

![Home page (English)](docs/screenshots/01-home-en.png)

---

## Features

### Storefront (EN + AR, RTL)
- Home page with 11 sections: hero, trust strip, categories, featured products, promo, new arrivals, best sellers, services, statistics, customer reviews, newsletter/contact CTA
- Shop, category and search pages with filters (category, price range, in stock, rating), four sort orders and pagination, all working without JavaScript
- Product pages: gallery, price in OMR, stock status, specifications, rating breakdown, verified reviews, related products, structured data (SEO)
- Guest cart (Zustand) that merges into the account cart on sign-in; mini-cart drawer; quantities capped at live stock
- Checkout with governorates and wilayats, saved addresses, Standard/Express delivery and coupons; totals (subtotal, discount, delivery, 5% VAT) are always computed on the server in integer **baisa**
- Simulated card gateway clearly labelled **"Test Payment — Demo Mode"**; only the last four card digits are stored; cash on delivery as an alternative
- Order placement in a single database transaction (re-pricing, stock check with guarded decrement, stock movements, coupon usage, notifications)
- Customer account: dashboard, order tracking timeline, cancellation (with restock and refund/void), wishlist, saved addresses, profile, password change, notifications
- Reviews allowed only after delivery, one per product, moderated by staff
- About, Services, Contact, FAQ, Privacy Policy, Terms & Conditions, localised 404
- Dark mode, keyboard navigation, skip links, WCAG AA contrast

### Admin panel (EN + AR, RTL)
- Dashboard: KPI cards, 30-day sales trend, orders-by-status chart, top-5 products, recent orders
- Orders: filters, details, forward-only status updates that notify the customer, cancellation, printable tax invoice
- Products CRUD with bilingual fields and specifications; categories CRUD
- Inventory: stock adjustments with reasons, full movement history, low/out-of-stock highlighting
- Customers, review moderation, contact messages
- Admin only: coupons, users and roles
- **Five reports** (sales, inventory, customer orders, payment transactions, delivery status) with date ranges, charts, tables, CSV export and print view

### Security
- bcrypt password hashing and zod validation on every input
- Login lockout after 5 failed attempts in 15 minutes, plus a per-IP limit
- Role checks in middleware **and** in every page, server action and route handler, re-checked against the database
- Hashed, single-use, time-limited password-reset tokens
- CSP and security headers, CSV formula-injection protection, no secrets in client code

### Engineering decisions
- Money stored as **integer baisa** to remove floating-point rounding errors
- Cart totals are never trusted from the client; they are recomputed on the server
- Conditional stock decrement so two buyers can't purchase the last item
- SQLite via Prisma for zero-setup demos; switching to PostgreSQL is a one-line provider change

See **[DECISIONS.md](DECISIONS.md)** for the full design decisions and trade-offs.

---

## Tech stack

| Layer | Tools |
|---|---|
| Framework | Next.js 14 (App Router, server components, server actions), TypeScript |
| UI | Tailwind CSS, shadcn/ui, Recharts, next-intl (i18n + RTL) |
| State | Zustand |
| Auth | Auth.js v5 (credentials, JWT sessions) |
| Data | Prisma ORM + SQLite (PostgreSQL-ready) |
| Testing | Vitest (unit), Playwright (end-to-end) |
| Deployment | Docker |

---

## Quick start

Requirements: **Node.js 20 LTS** (or newer) and Git.

```bash
git clone https://github.com/MuhammadUmar5245/wadi-ecommerce.git
cd wadi-ecommerce
npm install                 # also generates the Prisma client
cp .env.example .env        # Windows: copy .env.example .env
npx auth secret             # writes AUTH_SECRET into .env.local
npx prisma migrate deploy   # creates prisma/dev.db
npm run seed                # loads the demo data and prints the demo accounts
npm run dev                 # http://localhost:3000 (redirects to /en)
```

Open **http://localhost:3000/en** for English and **http://localhost:3000/ar** for Arabic (right-to-left).

### Docker

```bash
docker build -t wadi-ecommerce .
docker run -p 3000:3000 -v wadi-data:/data -e AUTH_SECRET="$(openssl rand -base64 32)" wadi-ecommerce
```

The database is stored on the `/data` volume; the first start applies migrations and loads the demo data. Behind HTTPS, also pass `-e ENABLE_HTTPS_HEADERS=true` (adds HSTS).

### Demo accounts

| Role | Email | Password | Can access |
|---|---|---|---|
| Administrator | `admin@wadialghubaitah.test` | `Admin@12345` | Everything, including coupons, users & roles, sales and payment reports |
| Staff | `staff@wadialghubaitah.test` | `Staff@12345` | Orders, products, categories, inventory, customers, reviews, messages, operational reports |
| Customer | `customer@wadialghubaitah.test` | `Customer@12345` | Shop, cart, checkout, account, order tracking, reviews |

**Test payments (demo mode, no real money):** `4242 4242 4242 4242` succeeds, `4000 0000 0000 0002` is declined; use any future expiry and any 3-digit CVC. **Coupons:** `WELCOME10` (10% off, min OMR 10.000) and `OMAN5` (OMR 5.000 off, min OMR 30.000).

### Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Development server on port 3000 |
| `npm run build` / `npm start` | Production build / production server |
| `npm run seed` | Reset the database to the demo data (accounts, 42 products, 46 orders, payments, reviews) |
| `npm run backup` | Consistent SQLite snapshot into `backups/` (keeps the newest 14) |
| `npm test` | Vitest unit tests (pricing/VAT/coupons, RBAC, validation, CSV) |
| `npm run test:e2e` | Playwright end-to-end purchase journey (run `npm run build` first) |
| `npm run screenshots` | Re-capture `docs/screenshots/` |
| `npm run lint` / `npm run typecheck` | ESLint / TypeScript |
| `npx prisma studio` | Browse the database in the browser |

---

## Screenshots

| | |
|---|---|
| ![Home EN](docs/screenshots/01-home-en.png) Home (English) | ![Home AR](docs/screenshots/02-home-ar.png) Home (Arabic, RTL) |
| ![Shop](docs/screenshots/03-shop.png) Shop | ![Product](docs/screenshots/04-product.png) Product |
| ![Cart](docs/screenshots/05-cart.png) Cart | ![Checkout](docs/screenshots/06-checkout.png) Checkout |
| ![Payment](docs/screenshots/07-payment.png) Test payment | ![Tracking](docs/screenshots/08-order-tracking.png) Order tracking |
| ![Dashboard](docs/screenshots/09-customer-dashboard.png) Customer dashboard | ![Admin](docs/screenshots/10-admin-dashboard.png) Admin dashboard |
| ![Sales](docs/screenshots/11-report-sales.png) Sales report | ![Inventory](docs/screenshots/12-report-inventory.png) Inventory report |
| ![Customer orders](docs/screenshots/13-report-customer-orders.png) Customer orders report | ![Payments](docs/screenshots/14-report-payments.png) Payment transactions report |
| ![Delivery](docs/screenshots/15-report-delivery.png) Delivery status report | |

---

## Project structure

```
messages/            en.json, ar.json — every UI string (≈1,100 keys)
prisma/              schema.prisma, migrations, seed data
src/app/[locale]/    storefront + account, admin/, error & 404 pages
src/app/api/         auth, CSV report export, generated product artwork
src/components/      ui (shadcn), layout, catalog, product, cart, checkout, account, admin, content
src/lib/             money, pricing (VAT/coupons), validation, rbac, dates, csv, constants
src/server/          server actions and queries (catalog, checkout, account, admin, reports)
tests/unit/          Vitest unit tests
e2e/                 Playwright purchase journey + screenshot capture
```

---

**Built by [Muhammad Umar](https://www.linkedin.com/in/muhammad-umar-ba197b227/).** Need a bilingual online store or business platform? Get in touch on LinkedIn.

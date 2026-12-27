# AV Share — Access & Value

> **Borrow More. Buy Less.** — A complete Peer-to-Peer (P2P) Item Sharing & Rental E-Commerce Web Application.

## Technology Stack
- **Frontend:** HTML5, Tailwind CSS, Vanilla JavaScript
- **Backend:** Node.js, Express.js
- **Database:** SQLite (`better-sqlite3`, persistent WAL mode, foreign keys & indexes)
- **Authentication:** `bcryptjs` password hashing + SQLite-backed `express-session` HttpOnly cookies
- **Payments:** Razorpay integration ready (UPI, NetBanking, Wallets, Gateway Cards — no card details stored) + built-in Sandbox simulation mode when Razorpay keys are not set
- **SEO:** Clean URLs, server-side injected meta tags, Open Graph, canonical URLs, JSON-LD structured data, dynamic `sitemap.xml`, `robots.txt`, Google Search Console & Bing Webmaster readiness
- **Deployment:** Render ready (`render.yaml`, persistent disk config, `/api/health`)

## Local Setup

1. **Install Node.js** (v18+ LTS recommended; e.g. `winget install OpenJS.NodeJS.LTS` on Windows).
2. **Install dependencies:**
   ```bash
   cd av-share
   npm install
   ```
3. **Configure environment variables:**
   Copy `.env.example` to `.env` and update `SESSION_SECRET` and any optional Razorpay / SEO verification values.
   ```bash
   cp .env.example .env
   ```
4. **Start the application:**
   ```bash
   npm start
   ```
   On startup, the SQLite database (`./data/avshare.db`) is automatically initialized and seeded with categories, 18 realistic sample listings, 5 original SEO blog articles, demo users, sample bookings/reviews, and the default admin account.
5. Open `http://localhost:3000`.

### Default Seeded Accounts (change in production!)
- **Admin Login** (`/admin/login`): Configured via `ADMIN_SEED_EMAIL` and `ADMIN_SEED_PASSWORD` in `.env` (defaults to `admin@gmail.com` / `admin@123`). Admins are prompted to change the default password right inside the Admin Dashboard.
- **Demo Normal Users** (only when `SEED_DEMO_DATA=true`):
  - `aarav@example.com` / `Demo@1234`
  - `priya@example.com` / `Demo@1234`
  - `rohan@example.com` / `Demo@1234`
  - `ananya@example.com` / `Demo@1234`
  - `vikram@example.com` / `Demo@1234`

### Brand Logo
All logo `<img>` elements use the requested placeholder path `src="add_relative_path"` with a crisp inline monogram fallback so the header looks sharp until you drop in your logo file path.

## Project Structure
```
av-share/
├── src/
│   ├── config/env.js           # Environment config & directory creation
│   ├── db/
│   │   ├── schema.sql          # Full relational SQLite schema (17 tables)
│   │   ├── database.js         # Singleton better-sqlite3 connection
│   │   ├── sessionStore.js     # Persistent SQLite express-session store
│   │   ├── seed.js             # Idempotent seed (admin, items, 5 blogs, demo data)
│   │   └── init.js             # CLI database initializer
│   ├── middleware/
│   │   ├── auth.js             # Session actor, requireAuth, requireAdmin
│   │   └── upload.js           # Secure multer image uploads
│   ├── routes/
│   │   ├── auth.js             # Register, login, reset, profile, data export
│   │   ├── items.js            # Categories, search/filter, CRUD, reports
│   │   ├── bookings.js         # Overlap-safe bookings & status lifecycle
│   │   ├── payments.js         # Razorpay / Sandbox payments & deposits
│   │   ├── social.js           # Wishlist, reviews, notifications, contact, consent
│   │   ├── blogs.js            # Public blog endpoints
│   │   ├── admin.js            # Full admin dashboard API
│   │   └── seo.js              # SSR meta injection, sitemap.xml, robots.txt
│   ├── utils/helpers.js        # Validation, slugify, booking math, escaping
│   └── server.js               # Express entry point & clean URL routing
├── public/
│   ├── css/styles.css          # Custom AV Share design system styles
│   ├── js/                     # Modular frontend scripts (app, pages, admin)
│   ├── images/                 # Crisp local SVG illustrations for items & blogs
│   └── *.html                  # All 22 responsive web pages
├── .env.example
├── render.yaml                 # Render Blueprint with persistent disk
├── RENDER_DEPLOY.md            # Step-by-step Render deployment guide
├── tailwind.config.js
└── package.json
```

## Deploying to Render
See [RENDER_DEPLOY.md](RENDER_DEPLOY.md) for full step-by-step deployment instructions including persistent SQLite disk and upload storage configuration.

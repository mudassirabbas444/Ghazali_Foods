# Ghazali Foods

Ghazali Foods is a full-stack e-commerce store for dry fruits and gourmet foods, built with Node.js, Express, MongoDB and React, with a customer storefront, cart and checkout, and an admin dashboard.

## Overview

This monorepo contains two deployable apps:

- `backend/` is an Express REST API backed by MongoDB (Mongoose).
- `frontend/` is a React single-page app (Create React App, Tailwind CSS) with a customer storefront and an admin area.

Customers browse products and categories, add items to a cart, apply coupons, check out and track orders. Admins manage the catalog, orders, customers and storefront content.

## Features

Storefront:

- Product catalog with categories, slugs, variants, featured, best seller and new arrival listings, ratings and stock tracking
- Shop and category pages with advanced filters, search, quick view, related products and recently viewed products
- Product comparison page
- Cart with coupon support, multiple saved addresses and checkout
- Payment methods in the order model: `cod`, `card`, `wallet`, `jazzcash` and `easypaisa`
- Order history, order detail, order cancellation and order tracking by order number
- Wishlist
- Product reviews and product questions and answers
- Back-in-stock (stock) notifications
- In-app user notifications and announcement banner
- Blog, About, Contact, FAQ, Terms, Privacy, Shipping, Returns and Refund pages
- WhatsApp contact button, light and dark theme, mobile bottom navigation
- Email and password registration with OTP verification, login, password change, forgot and reset password, Google sign-in

Admin (users with `isAdmin` set to true):

- Dashboard, products, categories, orders (status and payment status updates, order stats), customers
- Coupons, banners, announcements, blogs
- Review approval, product question answering and approval, stock notification subscriptions
- Low stock product listing

Backend:

- Image upload to Firebase Storage (single and multiple) with deletion, and a receipt upload middleware (JPEG, PNG, WebP or PDF, up to 5 MB)
- Transactional email through SMTP (Nodemailer)
- A health endpoint at `/api/health`

## Tech stack

Backend: Node.js (ES modules), Express 4, Mongoose 8 (MongoDB), JSON Web Tokens, bcrypt and bcryptjs, Multer, Firebase Admin (storage), google-auth-library, Nodemailer, node-cron, Socket.IO, serverless-http.

Frontend: React 19, React Router 7, Tailwind CSS 3, Axios, Framer Motion, React Hook Form, Recharts, React Hot Toast, React Toastify, `@react-oauth/google`, Socket.IO client.

Deployment: Vercel (both apps have a `vercel.json`).

## Project structure

```
backend/
  index.js              Server entry point (Express app, CORS, health route, local server start)
  vercel.json           Vercel serverless configuration
  src/
    config/             Environment configuration
    init/               Database connection and route registration
    global/             Firebase Admin and mailer setup
    mvc/
      routes/           Route definitions per module
      controllers/      Request handlers
      services/         Business logic
      models/           Mongoose models
      database/         Data access helpers
      middlewares/      Auth, admin check, Firebase validation, receipt upload
    services/           Email, Firebase, Google auth, uploads, image cleanup, password reset
    utils/              Email templates, Firebase validation helpers
frontend/
  public/               Static assets and HTML template
  src/
    pages/              Storefront, account, checkout, content and admin pages
    components/         UI, layout, product, filters, forms, admin and common components
    context/            Auth, admin auth, app, location and theme contexts
    hooks/              Reusable hooks
    services/           API clients for each backend module
    utils/              Currency, notification, mobile and comparison helpers
```

Mongoose models: Address, Announcement, Banner, Blog, Cart, Category, Coupon, Notification, Order, Product, ProductQuestion, Return, Review, StockNotification, User, Wishlist.

## Prerequisites

- Node.js 18 or newer and npm 9 or newer
- Yarn (the backend ships a `yarn.lock`)
- A MongoDB database
- A Firebase project with Storage (for image uploads)
- A Google OAuth client ID (for Google sign-in)
- An SMTP account (for OTP and password reset emails)

## Setup and installation

```bash
git clone https://github.com/mudassirabbas444/Ghazali_Foods.git
cd Ghazali_Foods

cd backend
cp .env.example .env
yarn install

cd ../frontend
cp .env.example .env
npm install
```

### Backend environment variables (`backend/.env`)

| Variable | Purpose |
| --- | --- |
| `NODE_ENV` | Runtime environment |
| `PORT` | Port for the API server (defaults to 5000) |
| `MONGO_URI` | MongoDB connection string (`MONGODB_URI` is also accepted) |
| `JWT_KEY` | Secret used to sign JSON Web Tokens |
| `JWT_SECRET` | Alternate name for the JWT signing secret |
| `FRONTEND_URL` | Public URL of the frontend |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID used to verify Google sign-in |
| `FIREBASE_SERVICE_ACCOUNT` | Firebase service account credentials as JSON, used by Firebase Admin |
| `FIREBASE_STORAGE_BUCKET` | Firebase Storage bucket for uploaded images |
| `SMTP_HOST` | SMTP server host |
| `SMTP_PORT` | SMTP server port |
| `SMTP_USER` | SMTP username |
| `SMTP_PASS` | SMTP password |
| `SMTP_FROM` | Sender address for outgoing email |

### Frontend environment variables (`frontend/.env`)

| Variable | Purpose |
| --- | --- |
| `REACT_APP_API_URL` | Base URL of the backend API |
| `REACT_APP_API_TIMEOUT` | API request timeout |
| `REACT_APP_GOOGLE_CLIENT_ID` | Google OAuth client ID |
| `REACT_APP_FIREBASE_STORAGE_BUCKET` | Firebase Storage bucket |
| `REACT_APP_NAME` | Application name |
| `REACT_APP_VERSION` | Application version |
| `REACT_APP_DESCRIPTION` | Application description |
| `REACT_APP_ENV` | Environment label |

## Running locally

Backend (starts on port 5000 unless `PORT` is set):

```bash
cd backend
npm run dev
```

Frontend:

```bash
cd frontend
npm start
```

Available scripts: backend `npm start` and `npm run dev`; frontend `npm start`, `npm run build` and `npm test`.

The backend `package.json` also lists `seed`, `seed:ecommerce` and `update:images` scripts, but the `scripts/` folder they point to is not part of this repository.

## Build and deploy

Both apps include a `vercel.json`.

- `backend/vercel.json` builds `index.js` with `@vercel/node` and routes all requests to it. Set the backend environment variables in the Vercel project settings.
- `frontend/vercel.json` builds the Create React App project with `CI=false DISABLE_ESLINT_PLUGIN=true npm run build`, serves the `build` directory, rewrites all routes to `index.html`, caches static assets and sets `X-Content-Type-Options`, `X-Frame-Options` and `X-XSS-Protection` headers.

Create the production frontend bundle locally with:

```bash
cd frontend
npm run build
```

## API overview

All routes are served under `/api`. Write operations on catalog and content modules, and admin routes, require a JWT and an admin user; customer routes such as cart, orders, addresses and wishlist require a JWT.

| Prefix | Purpose |
| --- | --- |
| `/api/auth` | Register and login |
| `/api/users` | Register, login, OTP verify and resend, Google auth, forgot and reset password, profile, change password, user listing and deletion (admin) |
| `/api/products` | List, get by id or slug, featured, best sellers, new arrivals, low stock, create, update, update stock, delete |
| `/api/categories` | List, get by id or slug, create, update, delete |
| `/api/cart` | Get cart, add, update and remove items, clear, apply and remove coupon |
| `/api/orders` | Create order, my orders, get by id or order number, cancel, list all, update status and payment status, order stats |
| `/api/wishlist` | Get, add, remove, check product |
| `/api/addresses` | List, get, default address, create, update, delete |
| `/api/coupons` | List, get, validate, create, update, delete |
| `/api/banners` | List, get, create, update, delete |
| `/api/reviews` | Product reviews, my reviews, create, update, delete, list all and approve (admin) |
| `/api/product-questions` | Product questions, my questions, create, update, delete, mark helpful, list all, answer and approve (admin) |
| `/api/stock-notifications` | Subscribe, my notifications, unsubscribe, list all (admin) |
| `/api/notifications` | User notifications, unread count, mark read, delete, plus admin create, bulk create, list all and cleanup |
| `/api/announcements` | List, get, create, update, delete |
| `/api/blogs` | List, get by id or slug, create, update, delete |
| `/api/upload` | `POST /single`, `POST /multiple`, `DELETE /:fileName` |

## License

The backend `package.json` declares the ISC license. No separate license file is included in the repository.

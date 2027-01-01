# TechHub

A full-stack electronics store built with Next.js. Shoppers browse products and place orders, and sellers get a dashboard to list products and track orders.

**Live demo:** https://tech-hub-sandy.vercel.app

TechHub covers the whole shopping flow on the Next.js App Router: product catalog, product pages, a cart saved to the user's account, saved addresses and order history. Clerk handles sign-in, MongoDB stores the data, Cloudinary hosts product images, and Inngest runs background jobs for user sync and order creation.

## Features

**For shoppers**
- Home page with a header slider, popular products and featured products
- All-products page and product detail pages
- Cart saved to the signed-in user's account
- Saved delivery addresses
- Checkout with an order summary (2% tax added), plus "My Orders" history

**For sellers** (Clerk users whose `publicMetadata.role` is `seller`)
- Add products with name, description, category, price, offer price and multiple images uploaded to Cloudinary
- Product list and incoming orders in a separate seller dashboard

**Under the hood**
- Clerk webhooks, delivered as Inngest events, create, update and delete user records in MongoDB
- Orders are written in batches by an Inngest function (up to 5 events or 5 seconds)
- The Mongoose connection is cached across serverless invocations

## Tech stack

- **Framework:** Next.js 15 (App Router, Turbopack in dev), React 19
- **Auth:** Clerk (`@clerk/nextjs`)
- **Database:** MongoDB with Mongoose
- **Background jobs:** Inngest
- **Media:** Cloudinary
- **UI:** Tailwind CSS, react-hot-toast, Axios

## Setup

Requires Node.js, a MongoDB database, and Clerk, Inngest and Cloudinary accounts.

```bash
git clone https://github.com/Dev4frequency/Tech-Hub-An-E-Commerce-Platform.git
cd Tech-Hub-An-E-Commerce-Platform
npm install
```

Create a `.env` file in the project root:

```bash
# Used in code
NEXT_PUBLIC_CURRENCY=
MONGODB_URI=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

# Read automatically by the Clerk and Inngest SDKs
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
INNGEST_SIGNING_KEY=
INNGEST_EVENT_KEY=
```

> **Never commit your `.env` file.** Add `.env*` to `.gitignore`, and keep real keys in your hosting provider's environment settings.

`MONGODB_URI` should not end in a database name. The app adds `/techhub` to it.

Then start the dev server:

```bash
npm run dev
```

Open http://localhost:3000.

To make yourself a seller, set `role: "seller"` in your user's **public metadata** in the Clerk dashboard.

For background jobs, register `/api/inngest` as your Inngest app endpoint. Then send Clerk user events to Inngest with an Inngest webhook. The functions listen for `clerk/user.created`, `clerk/user.updated`, `clerk/user.deleted` and `order/created`.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server (Turbopack) |
| `npm run build` | Production build |
| `npm start` | Run the production build |
| `npm run lint` | Run Next.js linting |

## Project structure

```
app/
  api/          cart, order, product, user, inngest route handlers
  seller/       Seller dashboard: add product, product list, orders
  ...           Shopper pages: home, all-products, product/[id], cart, add-address, my-orders
components/     UI components (Navbar, HeaderSlider, ProductCard, OrderSummary, seller/*)
config/         MongoDB connection and Inngest functions
models/         Mongoose models: User, Product, Order, Address
lib/            Seller authorization helper
```

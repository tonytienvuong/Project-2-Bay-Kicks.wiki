# Bay Kicks — CS351 Project 2

A full-stack sneaker storefront: React in the browser, Node + Express on the server,
MongoDB Atlas for the data. Accounts, a session cart and a real checkout with orders.

**Group 7** — Tien Vuong, Benjamin Samok, Patrick Simpauco · CS351-02-1, Dr. Grewe, Fall 2026

| | |
|---|---|
| **Live site (Cloud Run)** | https://bay-kicks-1039039875318.us-central1.run.app |
| **Documentation (GitHub Pages)** | https://tonytienvuong.github.io/Project-2-Bay-Kicks/ |
| **Repository** | https://github.com/tonytienvuong/Project-2-Bay-Kicks |

## What the site does

- **Create an account** — the form is validated in the browser and again on the server;
  the login and email must both be new; the password is stored as a bcrypt hash.
- **Sign in** — the session remembers who you are, and the account page becomes a
  dashboard: your saved information, edit it, view your orders, log out.
- **Shop** — 25 products that come out of MongoDB, not a JSON file. A product page picks
  a size and a colour, then adds the pair to the cart.
- **Cart** — the cart lives in the Express session. The nav bar shows how many pairs are
  in it; the cart page changes quantities and removes lines.
- **Checkout** — refuses an empty cart, collects shipping, billing and payment, writes one
  document into `orders` with a reference back to the user, and shows a confirmation with
  every field and the total including tax.

## The three demos

1. [Create account demo](Create-Account-Demo) — the `users` collection before and after.
2. [Shopping and view cart](Shopping-and-View-Cart) — different product pages, the cart
   opened at different points.
3. [Checkout demo](Checkout-Demo) — the forms, the confirmation, and the `orders`
   collection before and after.

Also on this wiki: [the cart code explained](Cart-Code-Explained) and the
[AI assistance disclosure](AI-Assistance).

## How it is put together

    browser (React 19 + Vite)
        │  fetch('/api/...')
    Express on Cloud Run           routes → controllers → one MongoDB connection
        │
    MongoDB Atlas — baykicks: products, users, orders

One Cloud Run service serves both halves: `/api/*` is answered by Express, everything else
comes back as the built React app. The documentation site goes through the architecture,
every endpoint, the three collections, and the code file by file.

## Running it locally

    npm install
    cp .env.example .env      # MONGODB_URI, MONGODB_DB, SESSION_SECRET, PORT
    npm run build             # React build into client/dist
    npm run server            # http://localhost:3000

The full version, including the Cloud Run deploy, is on the
[run and deploy page](https://tonytienvuong.github.io/Project-2-Bay-Kicks/setup.html).

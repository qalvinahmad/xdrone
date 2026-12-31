<p align="center"><img src="assets/icon.png" width="72" alt="xDrone icon"></p>

<h1 align="center">xDrone</h1>

<p align="center">Online store for camera drones, FPV gear and action cameras, with Supabase data and DOKU checkout.</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-web-0f766e">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-111">
  <img alt="React" src="https://img.shields.io/badge/React-19-149eca">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-Postgres%20%2B%20Auth-3ecf8e">
  <img alt="DOKU" src="https://img.shields.io/badge/payments-DOKU-e11d48">
</p>

<p align="center"><img src="assets/promo.gif" width="800" alt="xDrone walkthrough"></p>

**Live:** https://xdrone-flax.vercel.app · **Promo video:** [assets/promo.mp4](assets/promo.mp4) · **Full-size assets:** [Google Drive](https://drive.google.com/drive/folders/1C9E1fdjfJ7ee6SfzHW94XxU2ezYnF1iJ)

> **Ringkasan (ID):** xDrone adalah toko online drone, perlengkapan FPV dan kamera aksi. Katalog dan pesanan disimpan di Supabase, pembayaran lewat DOKU (QRIS, virtual account, kartu), dan total harga selalu dihitung ulang di server. Ada panel admin, halaman servis, firmware, panduan dan tutorial, dengan animasi GSAP yang halus.

## Previews

| | | |
|---|---|---|
| ![Store home](assets/previews/preview-1.png) | ![Product catalog](assets/previews/preview-2.png) | ![Product detail](assets/previews/preview-3.png) |
| ![Mobile](assets/previews/preview-4.png) | ![Repair services](assets/previews/preview-5.png) | ![Deals](assets/previews/preview-6.png) |

## What it does

xDrone is a full storefront: shoppers browse drones and accessories by category, read buying guides and tutorials, add products to a cart and pay through DOKU. Store staff manage products and orders from an admin area. The marketing pages use GSAP timelines, ScrollTrigger, Lenis smooth scrolling and page transitions.

## Features

- **Catalog** from Supabase: categories (camera, FPV, enterprise, agriculture, accessories), product pages with key features, stock and sale prices.
- **Cart and checkout**: cart kept in the browser, validated address form, order saved to Supabase, payment page from DOKU Checkout (QRIS, virtual account, card).
- **Server-side pricing**: the payment API recomputes subtotal, shipping and tax from the product table, so prices sent by the browser are ignored.
- **Verified payment callback**: DOKU HMAC signature check (constant time), paid amount must match the order total, idempotent "paid" update and stock reduction.
- **Accounts**: Supabase Auth with email/password, OTP and password reset; checkout requires sign-in.
- **Admin**: dashboard, products, orders with status updates, reports and settings; only admin profiles can open it, and row-level security guards the data.
- **Content**: blog, buying guides, tutorials, firmware notes, repair services, support and gallery.
- **Responsive**: full-screen mobile menu, touch-friendly product cards and checkout.

## Tech stack

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 · Supabase (Postgres, Auth, RLS) · DOKU Checkout and SNAP · GSAP · Framer Motion · Swiper · Lenis · Vercel (hosting and a daily keep-alive cron)

## Architecture

```
Browser (Next.js pages, cart state)
   │
   ├── Supabase  ← products, orders, profiles (row-level security)
   │
   └── Next.js API routes on Vercel
         ├── create payment  → recompute total → DOKU Checkout → payment page
         ├── payment callback ← DOKU (signature + amount check) → mark paid, reduce stock
         └── contact / newsletter / keep-alive cron
```

## Screenshots

| Desktop | | |
|---|---|---|
| ![](assets/screenshots/d-02-featured.jpg) | ![](assets/screenshots/d-03-products.jpg) | ![](assets/screenshots/d-04-product.jpg) |
| ![](assets/screenshots/d-05-categories.jpg) | ![](assets/screenshots/d-06-deals.jpg) | ![](assets/screenshots/d-07-guides.jpg) |
| ![](assets/screenshots/d-08-repair.jpg) | ![](assets/screenshots/d-09-firmware.jpg) | ![](assets/screenshots/d-10-login.jpg) |

| Mobile | | | |
|---|---|---|---|
| ![](assets/screenshots/m-01-home.jpg) | ![](assets/screenshots/m-02-products.jpg) | ![](assets/screenshots/m-03-product.jpg) | ![](assets/screenshots/m-04-menu.jpg) |

Screenshots were taken from a local production build using the project's own sample catalog. The home-page background video is not shown in them.

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source code

The source code is private. It is available on request for hiring review.

<p align="center"><img src="assets/source/private-repo.png" width="760" alt="Private repository on GitHub" /><br><sub>The private repository on GitHub.</sub></p>

## Credits

Product and brand names in the catalog belong to their owners and are shown as items the store sells.

## Contact

GitHub: [@qalvinahmad](https://github.com/qalvinahmad)

## License

© 2026 Alvin Ahmad. All rights reserved. This repository only contains showcase material.

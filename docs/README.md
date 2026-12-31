# Xdrone documentation

Xdrone is an online store for camera drones, FPV gear and action cameras. The catalogue, stock and orders live in Supabase, checkout goes through the DOKU payment page (QRIS, virtual account or card), and the server recomputes every total and verifies the payment callback before reducing stock. It has sign-in with email, OTP and password reset, an admin area for products, orders, reports and settings, and content pages for buying guides, tutorials, firmware notes and repair services, animated with GSAP.

## Contents

- [Try it](#try-it)
- [Features](#features)
- [Platforms and technology](#platforms-and-technology)
- [Source code](#source-code)

## Try it

- Open the [live demo](https://xdrone-flax.vercel.app) in a browser.
- Watch the [promo video](../assets/promo.mp4).
- See the screenshots in the [README](../README.md).

## Features

- Product catalog from Supabase with categories, stock, sale prices and detail pages
- Cart and checkout with DOKU payment page (QRIS, virtual account, card)
- Server-side price recompute and verified DOKU callback (signature + amount check, stock reduction)
- Supabase Auth with email/password, OTP and password reset
- Admin area for products, orders, reports and settings (admin role + RLS)
- Buying guides, tutorials, firmware notes, repair services and gallery
- GSAP, Framer Motion and Lenis animations with a responsive mobile menu

## Platforms and technology

| | |
|---|---|
| Version | 1.9.0 |
| Category | Shopping |
| Platforms | Web |
| Built with | React, Next.js, TypeScript, Tailwind CSS, Supabase, GSAP, Framer Motion, Vercel |

## Source code

This repository is the public showcase. The source code is kept in a private repository and is available on request for hiring and client reviews.

Changes are listed in the [changelog](../CHANGELOG.md).

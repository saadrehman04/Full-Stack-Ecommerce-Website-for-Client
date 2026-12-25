# Vinzlu

Online pantry store with a customer storefront, an admin dashboard and an in-store point of sale. Built for a client.

**[Visit the live store](https://www.vinzlu.com)**

![Vinzlu home page](docs/screenshot.jpg)

## What's in it

**Storefront**
- Product search, category pages, cart, coupons and wishlist
- Card checkout with Stripe
- Customer accounts with order history and saved addresses

**Admin dashboard**
- Products, categories, inventory, orders, customers, coupons and reviews
- Revenue charts, expenses, payouts and data export
- Staff invitations

**Point of sale**
- Register sessions, held orders, cash and card sales, and receipts

## Built with

Next.js 14 (App Router), TypeScript, Supabase (Postgres, Auth and Edge Functions), Stripe, Zustand, Tailwind CSS, Recharts

## Run it locally

You need Node.js 18.17 or later, a Supabase project and a Stripe account in test mode.

```bash
git clone https://github.com/saadrehman04/Full-Stack-Ecommerce-Website-for-Client.git
cd Full-Stack-Ecommerce-Website-for-Client
npm install
cp .env.local.example .env.local
npm run dev
```

1. Fill in `.env.local` with your Supabase and Stripe keys.
2. Run the SQL files in `supabase/migrations` in order, then `supabase/seed.sql`.
3. Deploy the functions in `supabase/functions`. They handle Stripe webhooks, coupon checks and order emails.
4. Sign up in the app, then set your row's `role` to `admin` in the `users` table to open `/dashboard`.

## Where things live

| Path | Contents |
| :-- | :-- |
| `app/(store)` | Storefront, cart, checkout and customer account |
| `app/dashboard`, `app/(admin)` | Admin screens |
| `app/(pos)` | Point of sale |
| `app/api` | Server routes |
| `supabase` | Database schema, seed data and edge functions |

## Status

The expenses, payouts and store settings screens use the tables `expenses`, `payouts` and `store_settings`, which aren't in the migrations yet. Create them before using those screens with a new database.

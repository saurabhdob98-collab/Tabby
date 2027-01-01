# PaySlice — full-stack starter

A responsive BNPL-style shopping prototype with Home, Shop, Payments, Account, product details, cart, checkout and a demo payment screen.

## Run locally
1. Install Node.js 20+.
2. Run `npm install`
3. Copy `.env.example` to `.env.local` and add Supabase project URL + anon key.
4. Run `npm run dev` and open http://localhost:3000

## Deploy
Push the project to your GitHub repository and import/connect that repository in Vercel. Set the two `NEXT_PUBLIC_SUPABASE_*` environment variables in Vercel before deploying.

## Supabase
Run `supabase/schema.sql` in the Supabase SQL Editor. Configure phone OTP in Supabase Authentication before enabling real sign-in.

## Important scope boundary
This is a functional UI prototype/starter, not a live credit product. Product data is currently demo data and cart state is browser-memory only. Authentication, persistent cart/orders, admin CRUD, inventory, payment gateway webhooks, refunds, KYC/credit decisioning and lender/NBFC integration must be implemented and tested before production. Never collect/store card credentials directly. Use a regulated payment provider and a regulated lending partner; do not represent demo instalments as approved credit. The PaySlice name and visual system are original; this project is not affiliated with Tabby and does not copy Tabby's proprietary source, logo or protected assets.

# Ohda – Product Case Study

**A live POS, inventory and accounting SaaS for retail and service shops in Egypt.**
Founder & Product Owner: Mohamed Gamal El Mekkawy

> The product's source code is private. This repository explains the problem, the product decisions and the results. A live demo is available on request.

---

## 1. The problem

My first client, a motorcycle parts and service shop, ran on the free plan of Loyverse POS, which I had set up for them in June 2026. As the business grew, it hit real limits:

- Data export cost extra, and the free plan only returned the last **30 days** of receipts, so the history was slipping away.
- It was only a cashier: no expenses, cost, profit and loss, suppliers, staff pay or partner payouts.
- Parts and installation were mixed on one line, and open tickets were easy to forget.
- There was no way to fit the screens and reports to how the shop actually works.

## 2. My role

I own the product end to end:
- discovery with the client
- requirements and priorities
- business rules and pricing
- release review

I direct the engineering work with AI coding agents. I accept each release against automated tests and against the client's real workflow.

## 3. What Ohda does

| Area | What it does |
|---|---|
| Point of sale | Fast Arabic (RTL) checkout that keeps selling offline and syncs when the connection returns. The other screens need a connection |
| Inventory | Every stock change goes through a stock-movement record valued at weighted average cost |
| Accounting | Money stored as integer piasters (no rounding errors), with a full audit trail |
| Multi-tenant SaaS | Each shop is isolated with row-level security; a feature catalog turns modules on per plan |
| Owner dashboard | Manages tenants, plans and platform settings |

## 4. Key product decisions

1. **A checkout that keeps selling offline.** The shop's internet connection is the real constraint. Every sale is accepted on the device, then synced through an endpoint that can be retried safely, so a retry never creates a duplicate.
2. **Correct numbers before quick features.** Integer money and movement-based stock came before reports, because a report built on wrong data is worse than no report.
3. **Three pricing tiers (349 / 499 / 999 EGP per month).** The prices came from a review of local competitors. A small shop can start cheap and add modules as it grows.

## 5. Results so far

- Replaced Loyverse at the first client in November 2026. The client pays a monthly subscription.
- Moved the client's items, customers and receipts from Loyverse, with totals matching to the piaster.
- In the first month of building: **~180 commits, 60 database migrations and 600+ automated tests**.

## 6. Stack

React · TypeScript · Vite (PWA) · Supabase (PostgreSQL, Auth, row-level security) · Cloudflare Pages

## 7. What I learned

The real problem is rarely the one the customer names first. The client asked for "a better POS". What they needed was a full picture of the business, with numbers they could trust and history they would not lose. I found that gap by sitting with the people who use the system every day.

---

📩 mekkawy.works@gmail.com · [LinkedIn](https://linkedin.com/in/mgamal-dev)

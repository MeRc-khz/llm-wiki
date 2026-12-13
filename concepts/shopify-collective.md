---
title: Shopify Collective — Letting Other Shopify Stores Carry Our Products
created: 2026-11-27
updated: 2026-11-27
type: concept
tags: [shopify, ecommerce, collective, wholesale, dropshipping, monetization]
sources: [raw/articles/shopify-collective-overview.md, raw/articles/shopify-collective-suppliers.md, raw/articles/shopify-collective-retailers.md, raw/articles/shopify-collective-requirements.md]
confidence: high
contested: false
contradictions: []
---

# Shopify Collective — Letting Other Shopify Stores Carry Our Products

**One-liner:** Shopify's free, built-in supplier↔retailer network. We act as **supplier** on `if3711-4m.myshopify.com` (SvgDad, see [[svgdad]]) — other Shopify stores import our products, sell them on their storefronts, and we fulfill + ship direct to their customers. We can also act as **retailer** in the other direction. Both roles in one business.

## How it works — order flow

1. **Supplier (us) creates price lists** — a catalog of products at a discounted wholesale cost price, with a recommended retail price / margin. Public lists (any eligible retailer can import) or private lists (specific retailers we invite).
2. **Retailer imports** — products, photos, descriptions, and live inventory sync into their store in one click. No inventory purchase, no commitment.
3. **Customer buys on the retailer's store** at retail price.
4. **Shopify splits and routes the order** to our admin automatically.
5. **We fulfill & ship** direct to the end buyer, in our own packaging, with our carrier. Tracking syncs back to the retailer's store, triggering their branded shipping notifications.
6. **Payment splits automatically** — retailer keeps retail minus wholesale; we are paid via Shopify Payments on fulfillment. No invoicing, no chasing.

^[raw/articles/shopify-collective-overview.md]

## Supplier side — what we control

- **Price lists:** Which SKUs to share, wholesale cost price per list, and thus the retailer's margin. Shopify suggests **20–50% margin** for retailers; public price lists require a **minimum 5% margin**.
- **Discovery:** Search for retailers, invite existing retail partners, accept invites. A retailer-supplier directory launched with the Winter 2026 expansion.
- **Shipping:** We set shipping rates/times; the retailer owes our shipping rate even if they offer free shipping to their customer. Shipping performance is tracked.
- **Policies:** Return/refund policies we set flow to retailers; we handle returns on Collective orders in our admin.
- **Analytics:** Per-retailer Collective sales, units, revenue, return rate — filter by date and retailer.

^[raw/articles/shopify-collective-suppliers.md]

## Retailer side — why stores will want us

- Import complementary products with **zero inventory cost**; pay wholesale **only when a product sells** (on shipment).
- Typical margin **20–50%** per sale (retail minus wholesale cost).
- Multi-brand checkout: a cart mixing our product + their own products checks out once; Shopify routes each line to the right supplier.
- Example outcome cited by Shopify: Cozy Earth × Fount Society cross-selling between portfolio storefronts drives **46% of revenue**.

^[raw/articles/shopify-collective-retailers.md]

## Requirements & eligibility (2026)

| Requirement | Detail |
|---|---|
| Plan | Active Shopify plan (Pause and Build excluded) |
| Country / currency | 38 supported countries incl. US, CA, UK, EU, AU, JP, MX; 18 currencies. **Retailer + supplier must be same country AND same currency** to connect |
| Payments | Shopify Payments fully set up, active payouts, payout currency == store currency |
| Tax | UK/EU: Shopify Tax / Basic Tax / tax app (not manual) + VAT verification. CA suppliers: GST/HST. US: standard |
| Trust | Accept Collective ToS; pass trust/safety/fraud checks; ID verification may be required |
| Network Intelligence | Must be enabled (owner/Admin only) |
| Minimum sales | **None** — former ~$50K threshold removed Summer 2025 |

Cost: **Free** — no setup fee, no platform commission, no minimum sales. Normal Shopify plan + Payments transaction fees still apply.

Limits: No digital or gift-card products. International duties/taxes not passed retailer→supplier.

^[raw/articles/shopify-collective-requirements.md]

## Fit for SvgDad / The Conglomerate Group

Our current state ([[svgdad]]): Shopify store `if3711-4m.myshopify.com`, vendor `SvgDad`, T-Shirts $40, sizes S–2XL, tags `svgdad, streetwear, <drop>`; Dev Dashboard app with client-credentials grant (`write_products`).

**Supplier play (we get carried):**
- Install **Shopify Collective: Supplier** on the SvgDad store, enable Network Intelligence, confirm Shopify Payments payout currency == store currency (USD).
- Create a **public price list**: wholesale e.g. $20–$26 on a $40 tee = 35–50% retailer margin; most profitable on hero drops, thinner on promo SKUs.
- Catalog hygiene first: accurate inventory per size (S–2XL), good photos, shipping profile with realistic handling times — overselling protection only works on standard checkout, not manual draft orders.
- Recruit retailers: invite streetwear-adjacent Shopify brands (complementary, not competing SKUs), and let discovery do the rest.
- Monetization lens ([[the-conglomerate-group]]): Collective turns every partner storefront into a zero-CAC sales channel — the retailer's ad spend sells our inventory; we keep wholesale margin + shipping, drop CAC to ~0.

**Retailer play (we carry others):**
- Import complementary products (caps, accessories, adjacent streetwear) into SvgDad's store to grow cart size (AOV) without buying stock — same flow in reverse.
- Both apps can run on one store simultaneously: be supplier *and* retailer.

**Trade-offs to watch:**
- Margin compression: 20–50% of retail goes to the retailer; price lists are catalog-wide discount (not per-SKU granularity in older flows) — segment lists by drop.
- Brand control: retailers set their own retail price above wholesale; MAP-style expectations live in retailer policies, not hard enforcement.
- Fulfillment SLA: slow shipping hurts our Collective standing and retailer trust; returns land on us.

## Build / setup order (cheapest first)

1. Verify eligibility checklist in Shopify Admin (Payments, Network Intelligence, currency/country) — free, no code.
2. Install Shopify Collective: Supplier; create supplier profile (brand description, shipping locations, fulfillment times).
3. Build first price list from existing SvgDad catalog (vendor `SvgDad`, $40 tees) with wholesale pricing.
4. Publish public list; invite 3–5 hand-picked retailers; place a test order end-to-end (import → buy → route → fulfill → payment split).
5. Add analytics review cadence (per-retailer revenue/return rate); iterate price lists per drop.
6. Optional retailer-side: install Shopify Collective (retailer app) to import complementary products into SvgDad.

## Related

- [[svgdad]] — our Shopify storefront and current catalog
- [[the-conglomerate-group]] — parent hold-co; Collective is a distribution play under the conglomerate
- [[lawnczar-qr-referral-network]] — analogous affiliate logic (earn on others' sales), different channel
- [[czarui]] — Stripe licensing engine; Collective is the Shopify-native equivalent for physical goods

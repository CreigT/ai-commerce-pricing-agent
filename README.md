# Pricing Agent — Day 4

**Autonomous AI Commerce · Pricing module.** Simple, static, no keys.

Give it a product (typed in, or from the Day 3 Content Agent / Day 2 Research Agent), your **unit cost, shipping, platform + payment fees and target margin**, plus a few **competitor prices**. It calculates a **recommended price, good/better/best tiers, a discount floor, break-even, a margin/profit table and a charm-price option** in your browser — then lets you **copy** or **export** them (`pricing-output.json` / CSV / Markdown).

**Sponsored by CREIGNIFICENT LLC** · Part of CREIGNIFICENT AI OS

- Live preview (any static host): https://raw.githack.com/CreigT/ai-commerce-pricing-agent/main/index.html
- Repo: https://github.com/CreigT/ai-commerce-pricing-agent

## How to use (60 seconds)
1. Open `index.html` (double-click, or deploy it).
2. Click **Load sample (Day 3 packages)** and pick a product — or type your own.
3. Enter your real unit cost, fees and competitor prices, then press **Calculate pricing** (or **Price ALL loaded products**).
4. Click **Copy** next to any price, or **Download pricing-output.json / CSV / Markdown**.
5. Read the amber warnings (below cost, above competitor range, …), then change prices yourself.

## How the math works
| Number | Formula |
|---|---|
| Fees at price P | `P × (platform % + payment %) + fixed fee` |
| Break-even | `(unit cost + shipping + fixed fee) ÷ (1 − fee %)` |
| Target-margin price | `(unit cost + shipping + fixed fee) ÷ (1 − fee % − target margin %)` |
| Recommended | `max(target-margin price, competitor median × position factor)` (budget 0.90 · match 1.00 · premium 1.15) |
| Discount floor | same as target-margin price, but with the *minimum discount margin* (default 30 %) |
| Charm option | nearest `X.99` that still meets the target margin |
| Tiers | recommended × 0.70 / 1.00 / 1.75 (never below each tier's floor; Best can add extra cost) |

Every adjustable setting (default fees and margins, position factors, tier multipliers and contents, charm ending, warning thresholds, size caps, samples) is in the single `CONFIG` object at the top of the `<script>` in `index.html`.

## Inter-module contract
- **Reads:** Day 3 `content-output.json` packages (`product.name`, `product.price`, `seo.slug`, `id`) or Day 2 `research-output.json` (`name`, `price`). Optional per item: `competitorPrices: [..]`, `unitCost`.
- **Writes:** `pricing-output.json` — array of `{id, generatedAt, module, sponsor, status, product, inputs, competitors, pricing, tiers, table, warnings, forInventory}`. See `sample-pricing-output.json`.
- **Day 5 (Inventory / Procurement)** should read `forInventory` (`sku, name, landedUnitCost, sellPrice, unitProfit, marginPct, discountFloor, currency`).

## Deploy to Vercel
Import this repo at https://vercel.com/new — Framework: **Other**, no build command, no output directory. `vercel.json` only adds security headers.

## SECURE
- Runs 100% client-side. No API keys, no secrets, no network calls (CSP `connect-src 'none'`).
- Untrusted input is rendered with `textContent` only — no HTML injection.
- Numbers are validated (no negatives, max $1,000,000, fees ≤ 90 %, margin ≤ 95 %, fees + margin < 100 %).
- CSV export neutralizes spreadsheet formulas. Pasted/uploaded JSON limited to 500 KB / 50 items; 20 competitor prices.
- Data stays in your browser's `localStorage` (last 20 results). "Clear saved" erases it.
- The agent only drafts. It never changes a live price, posts, emails or charges anything.
- Never commit keys. This module has none; if you add any later, use Vercel environment variables.

## VERIFY
- Open the page → **Load sample (Day 3 packages)** → **Price ALL loaded products** → copy and export buttons work.
- Check the math by hand: defaults (cost $3, fees 12.9 % + $0.30, 60 % margin) give break-even **$3.79** and target price **$12.18**.
- Compare with `sample-pricing-output.json` (expected output shape).
- Enter a listed price below cost → a "BELOW unit cost" warning appears.
- Test an HTML-looking product name: it must display as plain text.
- Full checklist: [`docs/OPERATIONAL_CARD.md`](docs/OPERATIONAL_CARD.md) §5.

## DOCUMENT
- [`docs/OPERATIONAL_CARD.md`](docs/OPERATIONAL_CARD.md) — purpose, trust boundaries, enforcement, non-goals, verification, next step
- [`docs/DATA_CARD.md`](docs/DATA_CARD.md) — fields, method, privacy, limits (also shown on the page)
- `sample-content-output.json` — Day 3 input sample · `sample-pricing-output.json` — Day 4 output sample (input for Day 5)
- `og-card.png` — 1200×630 social image (OG/Twitter meta tags are in `index.html`; swap the absolute image URL for your own domain after deploying)

## Platform
| Day | Module | Repo |
|---|---|---|
| 1 | Storefront + Paywall | [ai-commerce-daily-storefront](https://github.com/CreigT/ai-commerce-daily-storefront) |
| 2 | Product Research Agent | [ai-commerce-product-research-agent](https://github.com/CreigT/ai-commerce-product-research-agent) |
| 3 | Product Content Agent | [ai-commerce-product-content-agent](https://github.com/CreigT/ai-commerce-product-content-agent) |
| **4** | **Pricing Agent** | this repo |
| 5 | Inventory / Procurement Agent (next) | `ai-commerce-inventory-agent` |

Not financial, tax or legal advice. MIT License · © 2026 CREIGNIFICENT LLC · **Sponsored by CREIGNIFICENT LLC**

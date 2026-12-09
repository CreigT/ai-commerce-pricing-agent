# OPERATIONAL CARD — Pricing Agent (Day 4)

| | |
|---|---|
| Module | Pricing Agent |
| Platform | Autonomous AI Commerce · CREIGNIFICENT AI OS |
| Repo | `ai-commerce-pricing-agent` |
| Version / status | 1.0.0 · production-ready (static) |
| Date | 2026-12-09 |
| Owner | Terrence Creig, CREIGNIFICENT LLC |
| Sponsor | **Sponsored by CREIGNIFICENT LLC** |
| License | MIT |

## 1. Purpose
Turn one product (typed in, or loaded from the Day 3 Content Agent's packages / Day 2 Research Agent's `research-output.json`) plus its unit cost, shipping, platform/payment fees, target margin and competitor prices into a pricing draft: recommended price, charm-price option, good/better/best tiers, discount floor with maximum discount %, break-even, a margin/profit table and warnings. Output (`pricing-output.json`) feeds the Day 1 storefront prices and the Day 5 Inventory / Procurement Agent (`forInventory` block).

## 2. Trust boundaries
- **Runs only in the visitor's browser.** No backend, no database, no network calls (CSP `connect-src 'none'`).
- **Inputs are untrusted text.** Typed fields, pasted JSON and uploaded files (max 500 KB, up to 50 items, 20 competitor prices) are treated as data. Output is written with `textContent`, never `innerHTML`, so product names cannot inject markup or scripts.
- **Numbers are validated** before any math: not negative, ≤ `CONFIG.maxMoney`, fees ≤ 90 %, margin ≤ 95 %, fees + margin < 100 %, discount margin ≤ target margin. Bad input shows an error and produces nothing.
- **Storage:** last 20 results in the browser's `localStorage` on this device only; erasable with "Clear saved". Restored records are shape-checked.
- **No secrets exist.** No API keys, tokens, cookies, accounts or analytics.
- **Output is a draft.** The agent never changes a live price, publishes, emails or charges. A human decides.

## 3. Enforcement
| Rule | How it is enforced |
|---|---|
| No scripts/markup injection | DOM built with `textContent`; CSP in `vercel.json` (`default-src 'none'`, no external hosts) |
| No data leaves the device | CSP `connect-src 'none'`, `form-action 'none'`; no fetch/XHR in code |
| Never price below cost unnoticed | Break-even and discount floor computed for every product; listed prices below cost / break-even raise a **BELOW unit cost** / loss warning; competitor prices under break-even are flagged "do not match" |
| Margins never overstated | break-even, floor and target prices rounded **up** to the cent; tiers never drop below their floor (raised + warned) |
| Market sanity | recommended above the competitor high → **ABOVE the competitor range** warning; target price below every competitor → "leaving money on the table" note; fees > `CONFIG.feeWarnPct` warned |
| CSV safety | Cells starting with `= + - @` (and tab/CR) are prefixed with `'` so spreadsheets do not run them as formulas |
| Bounded inputs | field `maxlength`, `CONFIG.maxItems`, `maxCompetitors`, `maxFileBytes`, `maxSaved` |
| Single place for settings | every adjustable value is in the `CONFIG` object at the top of the `<script>` in `index.html` |

## 4. Non-goals
- Not an AI/LLM pricer and no demand/elasticity forecasting: deterministic formulas only (free, offline, predictable).
- Does not fetch or scrape competitor prices, or change prices on Stripe, Shopify, Gumroad or any store.
- Does not handle sales tax, VAT, refunds, coupons stacking, currency conversion or volume/wholesale pricing.
- Not financial, tax or legal advice.
- No multi-user accounts or server-side history.

## 5. Verification
1. Open `index.html` in a browser (works from `file://`).
2. Click **Load sample (Day 3 packages)**, pick the first product, press **Calculate pricing** → recommended $21.99 (competitor median), break-even $3.79, target-margin price $12.18, floor $5.78, tiers $14.99 / $21.99 / $38.99.
3. Click any **Copy** button → status line says "Copied: …".
4. Click **Download pricing-output.json / CSV / Markdown** → files download; a name like `=HYPERLINK(...)` appears in CSV as `'=HYPERLINK(...)`.
5. Name `Loss Leader`, listed price 2, unit cost 10, competitors `9, 11, 12` → "BELOW unit cost" and "ABOVE the competitor range" warnings.
6. Target margin 95 % → error "Fees % + target margin % must be below 100%."
7. Product name `<img src=x onerror=alert(1)>` (typed or in pasted JSON) → shown literally; no alert.
8. Reload → saved results are still listed; **Clear saved** empties them.
9. Automated check run on 2026-12-09 (headless Chrome via Playwright, `tests/test_day4.py` in the state folder): 20/20 checks passed — no console/page errors, math, copy, 3 exports, CSV neutralizing, XSS probe inert, 500 KB cap, persistence, no horizontal scroll at 375 px, works under the `vercel.json` CSP.
10. Compare against `sample-pricing-output.json` for the expected shape.

## 6. Next step
**Day 5 — Inventory / Procurement Agent** (`ai-commerce-inventory-agent`): reads `pricing-output.json` (`forInventory`: sku, landed unit cost, sell price, unit profit), takes stock on hand, daily sales rate, supplier lead time and MOQ, and outputs reorder points, safety stock, reorder quantities, cash needed and low-stock alerts → `inventory-output.json` (drafts only; purchase orders are never sent).

---
Sponsored by CREIGNIFICENT LLC

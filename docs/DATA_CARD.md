# DATA CARD — Pricing Agent (Day 4)

**Sponsored by CREIGNIFICENT LLC** · License: MIT · Version 1.0.0 · 2026-12-09

## Inputs
| Field | Type | Notes |
|---|---|---|
| name | string (≤120) | required |
| sku | string (≤80) | optional; slugified; defaults to the name slug (Day 3 `seo.slug` if loaded) |
| listedPrice | number | optional current price; checked for losses / missed margin / above-market |
| unitCost | number ≥ 0 | required (default `CONFIG.defaults.unitCost`) |
| shipping | number ≥ 0 | per unit fulfillment cost |
| platformFeePct, paymentFeePct | 0–90 | percent of price |
| fixedFee | number ≥ 0 | per order (e.g. $0.30 card fee) |
| targetMarginPct | 0–95 | fees % + margin % must be < 100 |
| floorMarginPct | 0–target | minimum margin allowed when discounting |
| position | `budget` / `match` / `premium` | factor on competitor median (`CONFIG.positions`) |
| competitorPrices | list (≤20) | positive numbers, comma/new-line separated |

Day 3 packages: `{id, product{name, price}, seo{slug}}`. Day 2 items: `{name, price}`. Optional per item: `competitorPrices`, `unitCost`. Max 500 KB / 50 items.

## Outputs (`sample-pricing-output.json`)
`id, generatedAt, module, sponsor, status, product{name, sku, sourceId, source, listedPrice}, inputs{…}, competitors{count, min, median, average, max}|null, pricing{currency, basis, breakEven, targetMarginPrice, recommended, charmPrice, discountFloor, maxDiscountPct, unitProfit, marginPct}, tiers[{tier, label, includes, price, extraCost, profit, marginPct, floor}], table[{label, price, fees, cost, profit, marginPct, markupPct}], warnings[], forInventory{sku, name, landedUnitCost, sellPrice, unitProfit, marginPct, discountFloor, currency}`

## Method
Deterministic formulas (see README "How the math works"). Money is rounded to cents; break-even, floors and target prices are rounded **up** so margins are never overstated. No AI model, no randomness in prices.

## Source
All numbers come from the user's inputs. Sample data is synthetic: Day 3 demo packages plus invented competitor prices. No scraped, purchased or personal data.

## Privacy
No personal data is collected. Nothing is transmitted. Results are kept only in the user's browser `localStorage` (key `aic-pricing-agent-v1`, max 20).

## Known limits / bias
No demand/elasticity model, taxes, refunds, discounts-on-discounts, currency conversion or volume pricing. Competitor prices are only as current as what the user typed. Tier multipliers are generic defaults. Not financial advice — always review before changing a live price.

## License
MIT (see `LICENSE`). Pricing decisions belong to the user.

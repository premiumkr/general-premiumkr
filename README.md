# general.premiumkr.com — General Trading · Bulk & Container Lots (1688-style shop)

STOCKLOTKOREA / Premium Korea Export · General Trading Division · Trading since 1996
100% bulk / container lots — **CIF any seaport** · T/T in USD · no single-piece retail orders.

- Live: https://general.premiumkr.com/  (GitHub Pages, CNAME `general.premiumkr.com`)
- Repo: https://github.com/premiumkr/general-premiumkr
- Source of the data: live https://premiumkr.com (captured 2026-12-29 16:31 KST) — every tier, MOQ, max, step, quick quantity and photo list is the live premiumkr.com value.
- Trust: https://premiumkr.com/warehouse/ — 49 warehouse & 40FT container-loading photos + 12 videos

## What is here

| Path | What |
| --- | --- |
| `index.html` | Single-page 1688-style catalog: sticky category tabs, 2-col (mobile) – 5-col (desktop) card grid, order-sheet modal (quantity tiers, stepper, live total, 📦 CIF any seaport note, PI generator, T/T bank block), warehouse-proof section (49 photos + 12 videos embedded), partner 10% link generator |
| `order/<id>/index.html` | One share/SEO page per lot — redirects to `/?order=<id>` (keeps `?ref=` partner code); `og:title` and price line show the lot's actual tier / MOQ / CIF condition |
| `photos/<id>/pNN.jpg` | Real lot photos (420 photos — 252 from premiumkr.com/assets + 50 women's bags photos 2026-12-30 + 73 men's bulk photos 2026-12-31 + 45 unbranded sneakers photos 2027-01-02, up to 1000 px) |
| `assets/wh-photo/*.jpg` + `*-card.jpg` | **All 49 warehouse & 40FT container-loading photos** (full-size for the lightbox + card thumbnails for the grid) from premiumkr.com/warehouse/ — in-page gallery, lightbox-compatible |
| `assets/wh-video/*.mp4` + `*-poster.jpg` | **All 12 warehouse & container-loading videos** + posters — playable in the `#warehouse` section |
| `assets/og-general.jpg` | Open Graph image (1200×630) |
| `CNAME` | `general.premiumkr.com` |
| `sitemap.xml`, `robots.txt` | Home + order URLs |

## Tabs (17 lots · 420 photos · 0.20–20,000 USD)

All (17) · 👟 Sneakers & Sports Shoes (1) · 👔 Men's Bulk Lots (3) · 👜 Bags & Totes (1) · 👕 Non-Brand Apparel (9) · 🧺 Household & Living Goods (3) · 💵 45¢ Apparel Lots (4) · 🧒 Kids Apparel (2) · 👖 Denim · Jeans (1) · 🩲 Underwear (1) · 🤵 Men's Suits (1) · 🏠 Household Goods (1) · 🥃 Glassware (1) · 🌸 Sanitary Pads (1)

## The 17 lots

- **Unbranded Casual Sneakers & Sports Shoes — Bulk Lot** (`unbranded-sneakers-bulk`) — sneakers · MOQ 500 pairs · max 20,000 pairs · 500 pairs USD 3.50 · 1,000 pairs USD 3.00 · 5,000 pairs (20FT) USD 2.50 · 10,000+ pairs (40HQ) USD 2.20 /pair · 45 photos (2027-01-02)
- **Men's Dress Shirts · Assorted Stocklot — 5,000 – 10,000 pcs** (`mens-dress-shirts-bulk`) — apparel · MOQ 5,000 pcs · max 10,000 pcs · 5,000 pcs USD 2.50 · 10,000 pcs USD 2.20 /pc · 32 photos (2026-12-31)
- **Men's Polo Shirts · Assorted Stocklot — 1,000 – 10,000 pcs** (`mens-polo-bulk`) — apparel · MOQ 1,000 pcs · max 10,000 pcs · 1,000 pcs USD 2.90 · 5,000 pcs USD 2.40 · 10,000 pcs USD 2.10 /pc · 27 photos (2026-12-31)
- **Men's Denim Jeans · Assorted Stocklot — 1,000 – 5,000 pcs** (`mens-jeans-bulk`) — apparel · MOQ 1,000 pcs · max 5,000 pcs · 1,000 pcs USD 3.90 · 5,000 pcs USD 3.40 /pc · 14 photos (2026-12-31)
- **Women's Non-Brand Handbags & Totes — 5,000 pcs Assorted Stocklot** (`womens-bags-5000`) — bags · MOQ 500 pcs · max 5,000 pcs · 500–999 pcs USD 3.00 · 1,000–1,999 pcs USD 2.70 · 2,000–4,999 pcs USD 2.50 · 5,000 pcs (Buy All) USD 2.20 /pc · 50 photos (2026-12-30)
- **Mega Apparel Deal — Non-Brand Apparel Stocklot (1,000 – 100,000 pcs)** (`mega-apparel`) — apparel · MOQ 1,000 pcs · max 100,000 pcs · 1,000–49,999 pcs USD 1.50 · 50,000–99,999 pcs USD 0.80 · 100,000 pcs USD 0.45 /pc
- **Korea Department Store Clearance — 600,000 pcs (6 × 40FT HC)** (`dept-clearance`) — apparel · MOQ 100,000 pcs · max 600,000 pcs · 100,000+ pcs USD 0.45 /pc
- **Korean Men's, Women's & Kids' Clothing — 1,000 pcs Set** (`family-apparel-1000`) — apparel · MOQ 1,000 pcs · max 100,000 pcs · 1,000–49,999 pcs USD 1.50 · 50,000–99,999 pcs USD 0.80 · 100,000 pcs USD 0.45 /pc
- **Men's, Women's & Kids' Apparel Stocklot — 50,000 pcs (1 × 20FT · Take All)** (`family-apparel`) — apparel · MOQ 50,000 pcs · max 50,000 pcs · 50,000 pcs USD 0.80 /pc
- **Kids Apparel — Spring & Summer Stocklot** (`kids-summer`) — apparel · MOQ 1,000 pcs · max 120,000 pcs · 1,000–4,999 pcs USD 1.50 · 5,000–9,999 pcs USD 1.20 · 10,000–119,999 pcs USD 1.00 · 120,000 pcs USD 0.80 /pc
- **Kids Apparel — Fall & Winter Stocklot** (`kids-winter`) — apparel · MOQ 1,000 pcs · max 100,000 pcs · 1,000–4,999 pcs USD 3.00 · 5,000–9,999 pcs USD 2.50 · 10,000–99,999 pcs USD 2.20 · 100,000 pcs USD 1.80 /pc
- **Men's Suits Stocklot — 8,000 pcs (Take All)** (`mens-suits`) — apparel · MOQ 8,000 pcs · max 8,000 pcs · 8,000 pcs USD 2.00 /pc
- **Korean Underwear Stocklot — Women's, Men's & Kids' (300,000 pcs)** (`underwear`) — apparel · MOQ 5,000 pcs · max 300,000 pcs · 5,000–9,999 pcs USD 0.60 · 10,000–49,999 pcs USD 0.50 · 50,000–149,999 pcs USD 0.30 · 150,000+ pcs USD 0.20 /pc
- **Denim Jeans Stocklot — Brand New (1,000 – 30,000 pcs)** (`denim`) — apparel · MOQ 1,000 pcs · max 30,000 pcs · 1,000–4,999 pcs USD 2.20 · 5,000–9,999 pcs USD 2.00 · 10,000–29,999 pcs USD 1.80 · 30,000 pcs USD 1.50 /pc
- **Assorted Glassware Stock Sale — 80,000 KG (4 × 20FT)** (`glassware`) — living · MOQ 1 container · max 4 containers · 1 container USD 20,000 · 2 containers USD 19,000 · 3 containers USD 18,000 · 4 containers USD 16,000 /container
- **Mixed Household Goods & General Merchandise — 3 × 20FT** (`general-merchandise`) — living · MOQ 1 container · max 3 containers · 1 container USD 15,000 · 2 containers USD 14,000 · 3 containers USD 13,000 /container
- **Korean Sanitary Pads — 150,000 pcs · Made in Korea** (`sanitary-pads`) — living · MOQ 30 bales · max 30 bales · 30 bales USD 400 /bale

## Pricing rule

- Every lot is a volume ladder — the unit price drops as the quantity rises (e.g. Mega Apparel 1,000 pcs USD 1.50 → 50,000 pcs USD 0.80 → 100,000 pcs USD 0.45 /pc).
- Department-store clearance: 1 × 40FT HC = 100,000 pcs minimum, USD 0.45 / pc (USD 45,000 per container), up to 6 × 40FT HC (600,000 pcs); 500,000 pcs (5 × 40FT HC) = USD 225,000; buyer promotion up to USD 60,000 (USD 10,000 per container).
- Take-all lots (50,000 pcs family apparel · 8,000 pcs men's suits · 30 bales sanitary pads) are full-lot only — no split.
- Container-unit lots (glassware · mixed household goods) are priced per 20FT container: 1 × 20FT USD 20,000 → 4 × 20FT USD 16,000 / container (glassware) and 1 × 20FT USD 15,000 → 3 × 20FT USD 13,000 / container (household goods).

## Warehouse proof (in-page)

- `#warehouse` section embeds **all 49 photos** (featured 6 + full 49-tile gallery → lightbox) and **all 12 videos** (HTML5 `<video controls>` with posters) from https://premiumkr.com/warehouse/.
- The top banner `#wh-banner` links directly to https://premiumkr.com/warehouse/ (full warehouse page) and stays visible above the fold.

## Shipping rule shown in the order sheet

- **All lots: `shipMode: "cif"` → `📦 CIF any seaport — bulk / container lot`** note in the order sheet. No USD 500 free-delivery gauge is used anywhere on this site (no single-piece retail sales).
- Payment: T/T in USD — deposit with the order, balance against the B/L copy (bank fields: HANA BANK, account name KY INTERNATIONAL — shown only in the T/T bank fields).

## Size / packing

- All lots use `sizeMode: "one"` — the order sheet shows the packing / assortment line instead of size chips.
- Mega apparel: 1 × 40FT HC = men 40,000 · women 60,000; 1 × 20FT = men 20,000 · women 30,000, or men 18,000 · women 22,000 · kids 10,000.

## Contacts / links

- WhatsApp: +82 10-9469-7255 · +82 10-9245-7255
- Cross-links: premiumkr.com · apparel.premiumkr.com · shoes.premiumkr.com · luxury.premiumkr.com · jumper.premiumkr.com · watch.premiumkr.com · mobile.premiumkr.com · retail.premiumkr.com · premiumkr.com/warehouse/
- Partner tracking: `?ref=CODE` on every page, partner link generator in `#partner`.

## Rebuild

```bash
cd work/_general_build_src
python3 extract_live.py    # live_index_20261229.html → live_items_raw.json / live_calc.json / photo_map.json
python3 fetch_photos.py    # download 252 lot photos + warehouse cards → photos_raw/ warehouse/
python3 make_catalog.py    # → catalog.json
python3 build_general_site.py   # → work/general-premiumkr/
LD_LIBRARY_PATH=/workspace/tools/libroot/usr/lib/x86_64-linux-gnu:/workspace/tool-results/chromium/libs/usr/lib/x86_64-linux-gnu \
  python3 -W ignore verify_general.py   # checks + 3 screenshots
```

## DNS (Porkbun) — for @mrworldwide6

| Type | Host | Answer |
| --- | --- | --- |
| CNAME | `general` | `premiumkr.github.io.` |

GitHub Pages: Source = `main` branch / root; Custom domain `general.premiumkr.com`; Enforce HTTPS on after DNS resolves.

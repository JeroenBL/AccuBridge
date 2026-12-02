# AccuBridge

Version 2.5.1 (see CHANGELOG.md)

Converts the De Hoeve pricelist (`Exports/pricelist DEHOEVE-*.xlsx`) into a Strato import file, with a
price-percentage correction and product images. From export to Strato import.

## Use

1. Open `AccuBridge.html` in a browser (needs internet for the SheetJS library and the product images).
2. Choose the pricelist. Tick the brands for the import (Varta = tab `VAR`, Powerboozt = tab `PB`, Exide = tab `EXI`); all selected brands go into one file.
3. Set the price correction in % (general, or per product type under "Afwijkend % per productgroep").
4. Check the preview. Tick "Afbeeldingen opnemen" to add the `product_image` column; by default it is left out (original template layout, handy for a first test import). Then **Download Strato import**. The file is named after today, e.g. `2026-12-02.xlsx`.

An existing Strato import can also be opened to view it (no brand select then).

## AccuShop (proof of concept)

`AccuShop.html` is a separate customer-facing page: browse batteries, filter by brand/type/search, add to a
reservation, fill in name and e-mail, place it. There is no server: the reservation is kept in the visitor's
browser (localStorage) and can be mailed with a prefilled message to `SHOP_EMAIL` (placeholder `info@example.com`
at the top of the script in `tools/shop.template.html`). "Beheer" in the footer lists reservations on that browser and exports CSV.
Build with `node tools/build_shop.js`. Not in the POC: stock levels, real order storage, payment, accounts.
Note: the prices shown are the `bruto` prices from the pricelist; check these are meant for customers before publishing.

## Updating

The "Nieuwste versie" button in the page header checks the newest version in `CHANGELOG.md` and then downloads `AccuBridge.html` from
https://github.com/JeroenBL/AccuBridge (branch `main`). To release: bump `version` in `tools/package.json`,
add the new `## x.y.z` entry at the top of CHANGELOG (the button reads the version from there), run `node tools/build.js`, commit and push `AccuBridge.html`, `README.md` and `CHANGELOG.md`. The repo must be public for the button to work.

## Requirements

- Using the page: a modern browser and internet (SheetJS from a CDN, images from de-hoeve.nl). Nothing to install.
- Maintaining it: Node.js 18+ with `npm install` in `tools/`; Python 3 (no packages) only for `scrape_images.py`.

## Command line (same logic as the page)

```
cd tools && npm install          # once
node make.js PB,EXI 3.5          # brands VARTA,PB,EXI (any subset), optional pct -> ../<date>.xlsx (add --no-images to drop product_image)
node build.js                    # rebuild ../AccuBridge.html after editing template.html / core.js / README / CHANGELOG (they are embedded in the page)
python scrape_images.py          # refresh images.json from dehoevemultipower.nl (then run build.js)
node probe_images.js             # look for photos of products still without image -> extra.json (then run build.js)
```

## Mapping (pricelist tab -> Strato import)

| Strato column | Source |
|---|---|
| type | `product` |
| product_brand | Varta / Powerboozt / Exide |
| product_sku | code |
| product_name | brand + code + type + V + Ah + CCA |
| product_price | bruto x (1 + %), 2 decimals; empty when the list says "on demand" |
| product_upc | ean |
| product_description | upper-case version of the name |
| product_cost_price | empty (not in the pricelist) |
| product_length/width/height | Lmm / Wmm / Hmm |
| product_category_powerboozt | `product_category_<brand>` |
| product_image | dehoevemultipower.nl, matched on code within the brand |

## Known limits

- Products without an image can be filled by hand in the tool: click "+ foto" (or the image), paste a URL, press Enter.
- Images come from dehoevemultipower.nl, plus photos found on de-hoeve.nl by `probe_images.js`.
- Image matching falls back to a substring match on the product URL for codes of 5+ characters.
- `product_image` is an added column that is not in the original template; check that the Strato import accepts it.
- The category value for Varta and Exide is a guess (`product_category_varta` / `_exide`); check with Strato.
- Image links point to de-hoeve.nl and must stay reachable.

# Changelog

## 2.5.1 - 2026-12-02

- AccuShop: cards show brand and product code as the title, with specs only in the chips (no more repeated specs in the name).

## 2.5.0 - 2026-12-02

- Option "Afbeeldingen opnemen" (off by default) in `AccuBridge.html`: leave it off to export the Strato import without the `product_image` column, i.e. exactly the original template layout, for testing whether the import works. CLI: `node make.js PB,EXI 0 --no-images`.

## 2.4.0 - 2026-12-02

- New proof of concept `AccuShop.html` (separate file): customers browse the Varta, Powerboozt and Exide batteries (photo, specs, price), filter and sort, and reserve one or more. Reservations are stored in the visitor's browser and can be sent by e-mail; a "Beheer" view lists them and exports CSV.
- `tools/build_shop.js` builds it from the pricelist; `core.js` now also returns V, Ah and CCA per product.

## 2.3.2 - 2026-12-02

- Styled pop-ups: the update check now uses an in-page dialog (icon, release notes, Annuleren/Download buttons) instead of the browser's alert/confirm; Docs/Changelog dialogs get an accent header line and an open animation.

## 2.3.1 - 2026-12-02

- The update button now reads the newest version (and its notes) from `CHANGELOG.md` on GitHub, and only downloads `AccuBridge.html` after you confirm. GitHub only needs `AccuBridge.html`, `README.md` and `CHANGELOG.md`.

## 2.3.0 - 2026-12-02

- "Nieuwste versie" button in the header downloads the latest `AccuBridge.html` from GitHub (`JeroenBL/AccuBridge`, branch `main`) and compares versions first.
- Version number now comes from `tools/package.json` at build time.

## 2.2.0 - 2026-12-02

- "Docs" and "Changelog" buttons in the page header open README and CHANGELOG in a pop-up (embedded by `build.js`, rendered with marked from a CDN).

## 2.1.0 - 2026-12-02

- More images: `probe_images.js` finds photos on de-hoeve.nl for products missing on the product site (`tools/extra.json`).
- Image entry by hand is now an inline field in the table (click "+ foto" or an image); fixes the blocked pop-up.
- Varta product pages that list several images now use the photo, not the drawings.
- Button renamed to "Download Strato import"; subtitle is "Van 'DeHoeve' prijslijst naar Strato import".
- Restyled page (gradient header, pill brand toggles, stat tiles, zebra table, thumbnail zoom); logo in header fixed.
- Version shown in the page header; README has a Requirements section.

## 2.0.0 - 2026-12-02

- Base is now `Exports/pricelist DEHOEVE-dec-26.xlsx` (tabs VAR, PB, EXI) instead of the old Vendit export.
- Brand checkboxes in the page; selected brands go into one `YYYY-MM-DD.xlsx`.
- Shared logic in `tools/core.js`; `make.js` (CLI) and `build.js` replace `build.py`.
- Folder `ExportsVendit` renamed to `Exports`.

## 1.0.0 - 2026-12-02

- Export to Strato import conversion, output named by date.
- `AccuBridge.html`: load file, preview with thumbnails, general and per-group price percentage, download.
- Image map crawled from dehoevemultipower.nl (892 products), matched on productnummer.
- Logo (`logo.svg`) and favicon.
- New `product_image` column added to the import.

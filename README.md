# KarobarSaathi Inventory Calculator

Free standalone stock/inventory calculator for Indian small businesses.

## What's included
- `tool/index.html` — single-file tool, no dependencies, works fully offline.
- `wp-plugin/karobarsaathi-inventory-calculator/` — WordPress plugin, shortcode `[ks-inventory-calculator]`.
- `tests.md` — manual test cases.

## Features
- Opening stock + purchases − sales = closing stock
- Stock valuation at average cost (₹)
- Reorder point & safety stock alerts (LOW STOCK / BELOW SAFETY STOCK / STOCK-OUT)
- Hindi + English labels, mobile-first UI

## Usage
- **Standalone:** open `tool/index.html` in any browser.
- **WordPress:** copy the plugin folder into `wp-content/plugins/`, activate, add `[ks-inventory-calculator]` to any page/post.

## Privacy
All calculations run in the browser (vanilla HTML/JS). No data is sent to any server, no cookies, no tracking, no external APIs or CDNs.

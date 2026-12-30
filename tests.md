# Inventory Calculator — Manual Test Cases

Open `tool/index.html` in any browser (works offline).

## Happy path
1. Enter item "Rice 5kg", unit kg, avg cost ₹450, opening 100, purchases 50, sales 80 → Calculate.
   - Expected: Closing = 70 kg, Value = ₹31,500, "OK" badge.
2. Set reorder point 100, safety stock 20 → Calculate.
   - Expected: "LOW STOCK" warning; Reorder need = 30 kg.
3. Set safety stock 80 → Calculate.
   - Expected: "BELOW SAFETY STOCK" (closing 70 ≤ 80).

## Edge cases
4. Sales > opening + purchases (e.g. opening 10, sold 50) → "STOCK-OUT" badge; closing shown as 0 (never negative).
5. Leave all qty fields empty → treated as 0; no crash.
6. Type letters / negative number in a qty field → red inline error, calculation blocked.
7. Closing exactly 0 with stock previously > 0 → "OUT OF STOCK" badge.
8. Reorder point 0 and safety 0 → no low-stock warning when stock healthy.
9. Press Enter inside an input → triggers calculate.
10. Reset button → fields cleared, result card hidden.

## WP plugin
11. Install folder `wp-plugin/karobarsaathi-inventory-calculator` as plugin, add `[ks-inventory-calculator]` to a page → calculator renders and computes.
12. Two shortcodes on one page → both instances work independently.

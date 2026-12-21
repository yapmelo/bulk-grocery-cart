# Tenfold

![Tenfold](brand/tenfold-logo.png)

A phone-friendly page for working out bulk grocery shopping.

- Pick a category, choose or type an item, and enter the deal (e.g. 4 for $3), the store price per unit and the qty.
- Full deals are charged at the deal price; any leftover units are charged at the store price. The deal and store parts show as separate rows.
- The cart at the top tallies the 1-unit deal prices, with the full total for all qty inside.
- Edit items with the pencil, delete with the bin (with undo), and sort each category's list.

The cart is saved in your browser (localStorage) on the device you use; it does not sync between devices.

It is a single `index.html` with no build step. Logos live in `brand/`.

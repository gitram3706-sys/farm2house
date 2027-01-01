# Farm2House — Deployable Static Sites

Two separate websites for GitHub Pages:

| Site | Folder | Who uses it |
| --- | --- | --- |
| Farm2House Customer | `customer/index.html` | Customers: shop, basket, checkout, track orders |
| Farm2House Farmer | `farmer/index.html` | Farmer: products, stock, incoming orders, reports |

## How the sync works (important)

Both sites are single self-contained HTML files (inline CSS/JS, Google Fonts optional).
They share data through **localStorage on the same origin**:

- `f2h_products` — product catalogue + stock
- `f2h_orders` — all orders + statuses
- `f2h_cart` — customer basket

Because both pages will live under the same `https://gitram3706-sys.github.io/...`
origin, a customer order placed on the customer site is written to `f2h_orders` and
immediately appears on the farmer site (the `storage` event also live-updates open
tabs). Farmer product/stock/status changes likewise appear on the customer site.
Stock decreases when an order is placed and is restored if the order is cancelled.

**Limitation:** localStorage is per-browser. Sync works when customer and farmer use
the same browser/device (perfect for demo, viva and portfolio presentation). Different
people on different phones will NOT see each other's data — that needs a real backend
(e.g. Firebase Firestore) in a future version.

## Deploy on GitHub Pages

Suggested layout in one repo (e.g. `farm2house`):

```
/customer/index.html   -> https://gitram3706-sys.github.io/farm2house/customer/
/farmer/index.html     -> https://gitram3706-sys.github.io/farm2house/farmer/
```

Keeping both under one repo/origin is required for the localStorage sync.
Separate repos still share the same `gitram3706-sys.github.io` origin, so sync
also works across repos — but one repo is simpler to manage.

## Features

Customer: search, category filters, price sort, basket with quantity controls,
delivery fee ₹40 (free above ₹499), checkout with validation, Cash/UPI on delivery,
order confirmation with order ID, My Orders status timeline, cancel before packing.

Farmer: dashboard stats, low-stock alerts, add/edit/delete products, stock +/−,
incoming orders (Confirm → Packed → Out for Delivery → Delivered, cancel),
date-wise Reports (Today / Yesterday / Last 7 days / This month / pick a date)
with orders, earnings split, product-wise sold, stock report and CSV download.

No fake/demo orders are seeded — the farmer site starts clean and real orders
arrive from the customer site. The 12 Tamil Nadu produce listings seed on first load.
No real payment is processed.

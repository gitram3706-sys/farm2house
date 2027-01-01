# Farm2House — Deployable Static Sites

Two separate websites for GitHub Pages:

| Site | Folder | Who uses it |
| --- | --- | --- |
| Farm2House Customer | `customer/index.html` | Customers: shop, basket, checkout, track orders |
| Farm2House Farmer | `farmer/index.html` | Farmer: products, stock, incoming orders, reports |

## How the sync works (Firebase Firestore)

Both sites use Firebase Firestore (project `farm2house-e377f`, compat SDK via CDN)
as the shared backend — customer orders on any device appear on the farmer site
in real time (`onSnapshot`), and farmer product/stock/status changes appear on
the customer site. Only the basket (`f2h_cart`) and the customer's own order
codes/phone stay in localStorage.

- `products` collection: 12 listings seeded as `p1`..`p12` if missing.
  Farmer delete is a soft delete (`active:false`, hidden from shop) because
  Firestore rules deny hard deletes.
- `orders` collection: checkout creates the order and decrements stock in one
  transaction; cancel restores stock in a transaction.
- Rules: products/orders read+create+update allowed, delete denied, others denied.
  Note: no login, so anyone with the link can write — demo/portfolio grade.

## Deploy on GitHub Pages

Suggested layout in one repo (e.g. `farm2house`):

```
/customer/index.html   -> https://gitram3706-sys.github.io/farm2house/customer/
/farmer/index.html     -> https://gitram3706-sys.github.io/farm2house/farmer/
```

One repo is simplest to manage; Firestore sync works across devices/origins.

## Features

Customer: search, category filters, price sort, basket with quantity controls,
delivery fee ₹40 (free above ₹499), checkout with validation, Cash/UPI on delivery,
order confirmation with order ID, My Orders status timeline, cancel before packing.

Farmer: dashboard stats, low-stock alerts, add/edit/remove (soft-delete) products, stock +/−,
incoming orders (Confirm → Packed → Out for Delivery → Delivered, cancel),
date-wise Reports (Today / Yesterday / Last 7 days / This month / pick a date)
with orders, earnings split, product-wise sold, stock report and CSV download.

No fake/demo orders are seeded — the farmer site starts clean and real orders
arrive from the customer site. The 12 Tamil Nadu produce listings seed on first load.
No real payment is processed.

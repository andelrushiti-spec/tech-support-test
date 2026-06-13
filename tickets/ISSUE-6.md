# Ticket: ORD-1003 is charging for two office chairs instead of one

**Reported issue:** ISSUE-6

**Severity:** Medium - wrong total on a single order, doesn't affect other orders or the dashboard in any visible way beyond this one record's contribution to revenue.

**Classification:** Data issue

## Summary

ORD-1003 (Jonas Weber) shows two line items for "Ergonomic Office Chair", each €289.00 x1, making the subtotal and total €578.00. Looks like the chair got entered twice.

## Steps to reproduce

1. Open ORD-1003.
2. Look at the Items table.

Expected: one Ergonomic Office Chair line, total €289.00.

Actual: two identical Ergonomic Office Chair lines, total €578.00.

## Investigation notes

`GET /api/orders/3` returned the same item twice:

```json
"items":[
  {"productName":"Ergonomic Office Chair","unitPrice":289.00,"quantity":1,"lineTotal":289.00},
  {"productName":"Ergonomic Office Chair","unitPrice":289.00,"quantity":1,"lineTotal":289.00}
],
"subtotal":578.00,"total":578.00
```

Went to `data.sql` and found two rows for order_id 3, both for the chair:

```sql
(5,  3,  'Ergonomic Office Chair',     289.00,  1),
...
(18, 3,  'Ergonomic Office Chair',     289.00,  1);
```

Same product, same price, same quantity, same order - nothing to suggest these are two separate chairs (no size/colour variant, no second note about a replacement or extra item). Checked the order notes too, the only note on ORD-1003 just confirms delivery, doesn't mention two chairs.

## Root cause

Duplicate row in the seed data - item id 18 is a straight copy of item id 5, both attached to order_id 3. Looks like a copy-paste error when the seed data was put together. There's nothing in the order to suggest the customer actually ordered two chairs.

## Proposed resolution

Removed the duplicate row (id 18) from `order_items` in `data.sql`, leaving the single chair line (id 5) for ORD-1003.

Verified after restarting:

```
GET /api/orders/3
"items":[{"productName":"Ergonomic Office Chair","unitPrice":289.00,"quantity":1,"lineTotal":289.00}]
"subtotal":289.00,"total":289.00
```

One chair, correct total.

## Customer-facing update

You're right, ORD-1003 was showing two office chairs and a total of €578.00 when it should be one chair at €289.00. That was a duplicate entry on our end, not anything you did - it's corrected now and the order total reflects a single chair.

## Preventive measure

A report flagging orders with repeated product names would've caught this, without blocking people who legitimately order the same thing twice.

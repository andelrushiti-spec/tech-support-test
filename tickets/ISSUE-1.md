# Ticket: Order search only matches order numbers, not customer names

**Reported issue:** ISSUE-1

**Severity:** Not a defect - working as designed, possible UX improvement only.

**Classification:** Not a bug

## Summary

User typed "Sofia" into the search box on the Orders page expecting to find Sofia Mendes' orders, and got "No orders found" even though her orders are visible in the unfiltered list. This isn't a bug - the search box on this page only searches by order number, not by customer name.

## Steps to reproduce

1. Go to Orders.
2. Type "Sofia" into the search box.

Expected (per the user's report): Sofia Mendes' orders show up.

Actual: "No orders found", because "Sofia" doesn't match any order number.

## Investigation notes

Looked at the Orders page in the browser first. The search field's label is "Order number" and the placeholder text reads "Search by order number, e.g. ORD-1003" - so the UI itself is telling you what it searches by.

Checked the network tab while typing: the request goes to `GET /api/orders?q=Sofia`. On the backend, `OrderController` passes that straight into:

```java
orderRepository.findByOrderNumberContainingIgnoreCaseOrderByOrderNumber(orderNumber.trim());
```

That's a Spring Data derived query method - it generates SQL that does `WHERE order_number ILIKE '%Sofia%'`, i.e. it only ever looks at the order_number column. There's no join to customers and no name matching anywhere in this code path.

So "No orders found" for "Sofia" is correct - no order number contains the string "Sofia". The user's expectation (that this box also searches by customer name) doesn't match what the field is actually for, which is also stated in the placeholder.

## Root cause

Not a defect. The Orders search field is order-number-only by design, and the UI labels it as such. The user expected it to also search by customer name, which it was never built to do.

## Proposed resolution

No code change needed - the feature works as intended.

Worth flagging as a possible enhancement for later: a lot of support staff are probably going to try searching orders by customer name (it's a natural thing to type), so extending the search to also match customer name (e.g. via a join on customers.name) could save people from running into this. Not fixing it now since it's out of scope for this report, just noting it down.

## Customer-facing update

Nothing's broken here - the search box on the Orders page looks up orders by order number (it says so in the placeholder text), so "Sofia" won't match anything there since it's not part of an order number. To find Sofia Mendes' orders, the quickest way right now is to open her customer profile from the Customers page, which lists all her orders. We'll look at whether it makes sense to let this search also match customer names in a future update.

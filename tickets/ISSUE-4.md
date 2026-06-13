# Ticket: Discounted orders show the discount amount instead of the discounted total

**Reported issue:** ISSUE-4

**Severity:** Critical - this is a financial calculation bug affecting every discounted order and the dashboard revenue figure, not just one record.

**Classification:** Backend bug

## Summary

ORD-1005 has two items totaling €129.90 and a 10% discount, but the portal shows a total of €12.99. That €12.99 is actually the discount amount (10% of 129.90), not what the customer should pay after the discount. Same problem affects any other order with a discount, and feeds into the dashboard's total revenue.

## Steps to reproduce

1. Open ORD-1005.
2. Look at Subtotal (€129.90), Discount (10%), and Total.

Expected: total = subtotal minus the discount = €116.91.

Actual: total shows €12.99.

## Investigation notes

Did the math by hand first: 10% off €129.90 should leave €116.91 for the customer to pay. €12.99 is suspiciously exactly 10% of €129.90 - that's the discount itself, not the post-discount total. Looked like the subtraction step was just missing.

Found `calculateTotal()` in `src/main/java/com/orderdesk/service/OrderService.java`:

```java
public BigDecimal calculateTotal(Order order) {
    BigDecimal total = calculateSubtotal(order);
    if (order.getDiscountPercent() != null && order.getDiscountPercent() > 0) {
        total = total.multiply(BigDecimal.valueOf(order.getDiscountPercent()))
                .divide(BigDecimal.valueOf(100), 2, RoundingMode.HALF_UP);
    }
    return total;
}
```

That's `subtotal * discountPercent / 100`, which is the formula for "how much is the discount worth", not "what's left to pay". For ORD-1005: 129.90 * 10 / 100 = 12.99 - matches exactly what's shown.

This method is used for both the order detail total and the orders list total, and it's also what the dashboard sums up for total revenue, so the bug isn't contained to one screen - it affects ORD-1005, ORD-1010 (which also has a discount), and the revenue number on the dashboard.

## Root cause

`OrderService.calculateTotal()` computes the discount amount and returns that as the total, instead of subtracting the discount from the subtotal. Any order with `discountPercent > 0` ends up showing a total that's only the discount value, which is always smaller (and usually drastically smaller) than what the customer actually owes.

## Proposed resolution

Changed the multiplier from `discountPercent` to `(100 - discountPercent)`, so the formula becomes "subtotal * remaining percentage / 100" - i.e. what's left to pay after the discount:

```java
total = total.multiply(BigDecimal.valueOf(100 - order.getDiscountPercent()))
        .divide(BigDecimal.valueOf(100), 2, RoundingMode.HALF_UP);
```

One-line change, but since this method is shared across order detail, order list, and dashboard revenue, it fixes all three at once.

Verified after restarting:

- ORD-1005: subtotal €129.90, 10% discount -> total €116.91 (was €12.99)
- ORD-1010: subtotal €640.00, 15% discount -> total €544.00 (640 * 0.85 = 544, checks out)
- Dashboard total revenue went from €1832.06 to €2383.98, reflecting the corrected totals for both discounted orders

## Customer-facing update

You were right, the total on ORD-1005 was wrong. The portal was showing the *discount amount* (€12.99) instead of the *amount owed after the discount* (€116.91). This was a calculation bug affecting every order with a discount applied, which is also why the revenue figures looked off to finance - those are fixed now too. Sorry for the confusion this caused, and thanks for flagging it.

## Preventive measure

A unit test on calculateTotal() with a discounted order would've caught this right away.

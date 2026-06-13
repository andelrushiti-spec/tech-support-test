# Ticket: ORD-1007 throws a 500 error because it's marked delivered with no delivery date

**Reported issue:** ISSUE-3

**Severity:** High - the order page is completely broken for this order, and the same crash would hit any other order in the same state.

**Classification:** Backend bug + data issue

## Summary

Opening ORD-1007 gives "Could not load this order. Please try again later." Turns out the order is marked DELIVERED but has no delivery date saved, and the backend wasn't expecting that combination - it crashes trying to format a date that doesn't exist.

## Steps to reproduce

1. Go to Orders.
2. Click ORD-1007.

Expected: order detail page loads with items, totals and delivery date.

Actual: error banner, page never loads.

## Investigation notes

Checked the network tab first - `GET /api/orders/7` comes back as a 500 with just a generic error body, no real detail. So it's a server-side crash, not a 404 or a frontend issue.

Went to the backend log (run.log) and found the actual stack trace:

```
java.lang.NullPointerException: Cannot invoke "java.time.LocalDate.format(java.time.format.DateTimeFormatter)"
because the return value of "com.orderdesk.model.Order.getDeliveredOn()" is null
    at com.orderdesk.service.OrderService.toDetail(OrderService.java:61)
    at com.orderdesk.web.OrderController.get(OrderController.java:57)
```

That points straight at OrderService.java line 61, which (before the fix) was:

```java
String deliveredOn = null;
if (order.getStatus() == OrderStatus.DELIVERED) {
    deliveredOn = order.getDeliveredOn().format(DATE_FORMAT);
}
```

It assumes that if status is DELIVERED, deliveredOn can't be null. Then checked data.sql for order id 7:

```sql
(7,  'ORD-1007', 2, 'DELIVERED', NULL, '2026-05-25', NULL)
```

Status DELIVERED, delivered_on NULL. Every other DELIVERED order in the seed data has a real delivered_on, so this is the one record that breaks the assumption.

## Root cause

Two things combined: ORD-1007's data says it was delivered but never recorded when, and the code in OrderService.toDetail() doesn't check for that case - it just assumes DELIVERED means there's a date to format, and blows up with an NPE when there isn't.

## Proposed resolution

Changed OrderService.toDetail() to check the actual value instead of inferring from status:

```java
String deliveredOn = null;
if (order.getDeliveredOn() != null) {
    deliveredOn = order.getDeliveredOn().format(DATE_FORMAT);
}
```

Now any order missing a delivery date just won't show one, instead of crashing the whole page.

Also backfilled ORD-1007's delivered_on in data.sql to '2026-05-29'. Looked at the gap between placed_on and delivered_on on the other delivered orders (mostly 4-6 days), and 25 May + 4 days lands on 29 May, so it's in line with the rest of the data.

Worth flagging: that date is a guess based on patterns in the data, not a real recovered value. It makes the record internally consistent and stops the crash, but someone should still check the actual fulfillment/shipping system for the real delivery date and correct it if it differs.

Verified by restarting the app and hitting the endpoint again:

```
GET /api/orders/7 -> 200
{"id":7,"orderNumber":"ORD-1007", ... ,"deliveredOn":"29 May 2026", ... ,"subtotal":199.00,"total":199.00}
```

Also opened it in the browser - loads fine now, shows the headphones, delivery date and total with no error.

## Customer-facing update

We found the issue - ORD-1007 had a gap in its records (no delivery date had been saved), and that was causing the order page to fail completely. That's fixed now, the order opens normally.

On the delivery date itself: we've put in an estimated date (29 May) for now, but we're double-checking with the fulfillment side to confirm the exact day the headphones were delivered, and will follow up with the confirmed date.

## Preventive measure

A DB check constraint requiring delivered_on whenever status is DELIVERED would've caught this.

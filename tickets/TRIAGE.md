# Triage

Order of work and severity for the six issues

## 1. ISSUE-4 - Discounted orders show the discount amount instead of the total (Critical)

This one goes first because every order with a discount was showing the discount amount as if it were the total. Affects all orders with a discount percentage and the impact is severe because it affects the money. 

## 2. ISSUE-3 - ORD-1007 throws a 500 error (High)

The page fails to load for ORD-1007, with a generic error and no way around it. Anyone trying to look up that order is stuck. It's contained to orders that are DELIVERED with no delivered_on date, but if more orders end up in that state, the same crash would hit them too.

## 3. ISSUE-2 - Liam O'Connor's customer page is blank (High)

High severety. The page completely fails with no error message at all. There was no clue what went wrong. It was affecting only  customers with no address on file, but if other customers were about to leave the address empty they were ending up the same way.

## 4. ISSUE-5 - Saving a note on an order fails (Medium)

Notes were not working on the entire app. Because it was an internal tool used by support, is clasified as Medium. It's not something customers see directly, and doesn't affect customers directly. 

## 5. ISSUE-6 - ORD-1003 billed for two chairs instead of one (Medium)

Wrong total on a single order. Doesn't break the page or affect other orders or users, but it's a real billing issue and the kind of thing a customer would notice and complain about.

## 6. ISSUE-1 - Searching Sofia returns no results (Not a bug)

Search works as designed. It matches on order number only, and Sofia isn't an order number, so no results is expected behaviour. I have left it as the lowest priority ticket since there's no error. It might be just a suggestion for the team to allow the users to search also with customers name on the order field, but that's it. 

## Revenue check (Part D)

After fixing ISSUE-4, ran this against the H2 console to double check the dashboard's total revenue is actually correct now:

```sql
SELECT SUM(
  CASE
    WHEN o.discount_percent IS NOT NULL
      THEN ROUND(s.subtotal * (100 - o.discount_percent) / 100, 2)
    ELSE s.subtotal
  END
) AS total_revenue
FROM orders o
JOIN (
  SELECT order_id, ROUND(SUM(unit_price * quantity), 2) AS subtotal
  FROM order_items
  GROUP BY order_id
) s ON s.order_id = o.id
WHERE o.status <> 'CANCELLED';
```

Returned 2094.98, which matches the dashboard exactly.

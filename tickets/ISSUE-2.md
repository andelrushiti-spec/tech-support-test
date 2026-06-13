# Ticket: Liam O'Connor's customer page is completely blank

**Reported issue:** ISSUE-2

**Severity:** High - the page doesn't show an error, it just renders nothing, which makes it look broken/scary and gives no clue what's wrong.

**Classification:** Frontend bug

## Summary

Opening the customer page for Liam O'Connor (customer id 2) shows a blank page - no header, no contact info, no order history, nothing. No error banner either, the page just goes empty.

## Steps to reproduce

1. Go to Customers.
2. Click on Liam O'Connor.

Expected: customer page loads with contact info, shipping address and order history, same as any other customer.

Actual: blank page, nothing rendered at all.

## Investigation notes

Checked the console and got this:

```
TypeError: null is not an object (evaluating 't.address.split')
```

That's a frontend crash, not a failed request - the API call itself succeeds. Confirmed with:

```
GET /api/customers/2
{"id":2,"name":"Liam O'Connor","email":"liam.oconnor@example.com","phone":"+353 86 123 4502","address":null,"customerSince":"08 Jan 2024","orderCount":1}
```

`address` comes back as `null`. In `CustomerDetail.jsx` the shipping address section does:

```js
const addressLines = customer.address.split(',').map((line) => line.trim())
```

Calling `.split()` on `null` throws immediately, before anything renders, which is why the whole page comes up empty with no error banner - React never gets past this line.

Checked `data.sql` and Liam's row really does have `address` set to `NULL`, so this isn't bad data being mangled somewhere, the record genuinely has no address on file.

## Root cause

The customer detail page assumes every customer has an address string to split into lines. Liam's record has no address, `customer.address` is `null`, and `.split()` on `null` throws, crashing the whole component before it can render anything else on the page.

## Proposed resolution

Made the address handling null-safe in `CustomerDetail.jsx`:

```js
const addressLines = customer.address ? customer.address.split(',').map((line) => line.trim()) : []
```

and show a fallback message when there's nothing to display:

```jsx
{addressLines.length > 0
  ? addressLines.map((line) => <p key={line}>{line}</p>)
  : <p className="muted">No address on file</p>}
```

Didn't backfill an address for Liam in data.sql - we don't actually know what his address is, and making one up felt worse than just being upfront that it's missing. If someone has his real address on file it should get added properly rather than guessed.

Verified after rebuilding: Liam's page now loads fine, shows his contact info and order history, and "No address on file" where the shipping address would normally be. Also spot-checked a couple of customers that do have addresses to make sure the normal case still renders correctly.

## Customer-facing update

This was caused by a missing shipping address on the account - the page wasn't built to handle a customer with no address saved, so it failed to load entirely instead of just showing the rest of the info. That's fixed now, the page loads normally and just shows "No address on file" for that section. If you have a shipping address for this customer we can add it to the record.

## Preventive measure

A quick frontend test rendering the page with a null address would've caught this.

# Ticket: Saving a note on an order fails with a 400 error

**Reported issue:** ISSUE-5

**Severity:** Medium - the notes feature is unusable, but it doesn't affect orders, totals or anything customer-facing.

**Classification:** Frontend bug

## Summary

Typing a note on an order and clicking "Save note" always fails - the form shows "Could not save the note. Please try again later." Nothing gets saved.

## Steps to reproduce

1. Open any order.
2. Scroll down to "Internal notes".
3. Type something in the textarea and click "Save note".

Expected: note gets added to the list above the form.

Actual: error banner shows up, note is never saved.

## Investigation notes

Checked the network tab on `POST /api/orders/1/notes` and it comes back 400, with a validation error body:

```json
{"body":"must not be blank"}
```

So the request is reaching the backend fine, it's just failing validation - the field the backend cares about (`body`) is coming through empty even though the textarea clearly had text in it.

Looked at the request payload being sent from the browser:

```json
{"text":"test"}
```

And then checked `NoteRequest.java` on the backend, which defines what the endpoint actually expects:

```java
public record NoteRequest(
    @NotBlank @Size(max = 500) String body
) {}
```

So the backend wants a field called `body`, but the frontend is sending `text`. Since `body` never arrives, the `@NotBlank` check fails and Spring rejects the request before it even gets to the controller logic.

In `OrderDetail.jsx`, the save handler was building the request like this:

```js
body: JSON.stringify({ text: noteText }),
```

Worth noting the existing notes already render correctly using `note.body` (`<p>{note.body}</p>` a bit further down in the same file), so `body` is already the field name used everywhere else for this - the create request was just the one place still using the old name.

## Root cause

Field name mismatch between frontend and backend. The note creation form sends `{ text: ... }`, but the API (and the rest of the notes UI) uses `body`. The backend correctly rejects the request as invalid, since the field it requires never shows up.

## Proposed resolution

Changed the frontend to send `body` instead of `text`, matching what the backend expects and what the rest of the page already uses:

```js
body: JSON.stringify({ body: noteText }),
```

One-line change in `OrderDetail.jsx`, no backend changes needed since the API contract was already correct.

Verified with curl after rebuilding:

```
POST /api/orders/1/notes  {"body":"test note from verification"}
-> 201
{"id":100,"author":"Support agent","body":"test note from verification","createdAt":"13 Jun 2026 16:16"}
```

Also checked the rebuilt frontend bundle directly - it now sends `{body: ...}` in the note request, and confirmed in the browser that adding a note works and it shows up in the list immediately.

## Customer-facing update

Found it - the "Save note" button was sending the note text under the wrong field name, so the backend was rejecting it as an empty note every time. That's fixed now, notes save and show up right away.

## Preventive measure

An end to end test that submits the note form and checks it shows up in the list would've caught this.

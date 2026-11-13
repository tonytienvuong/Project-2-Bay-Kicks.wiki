# Create account demo

> **Video (unlisted YouTube):** _paste the link here — replace this line_

The video shows the `users` collection in MongoDB Atlas **before** the account exists, a
person creating the account on the live site, and the same collection **after**, with the
new document.

## What is on screen, in order

1. **Atlas → Data Explorer → `baykicks.users`** — the documents already there. The count
   is the "before" reading.
2. **The site → Create Account.** Filling in login, email, password, name, phone and the
   address. One attempt is submitted with a bad email so the per-field error is visible,
   then corrected.
3. Submit → **"Account created. Please log in."**
4. **Back to Atlas**, refresh `baykicks.users` — one more document. The count went up by
   one, and the new document has the login and email from the form.

## What the demo is proving

- The document is really written to MongoDB, not just to the browser.
- The stored field is **`passwordHash`**, a bcrypt hash — the password typed on screen
  appears nowhere in the document.
- Only the fields the form collected are stored; there is no card number or CVV anywhere
  in the `users` collection.

## What happens in the code

`CreateAccountView.jsx` posts the form to `POST /api/accounts`. The server re-runs every
validation rule (`accountController.validateSignup`), then asks MongoDB one question:
is this login *or* this email already in `users`? If either is taken the answer is 409 and
the form shows which field to change. If both are free, the password is hashed with bcrypt
and the document is inserted.

The uniqueness rule is enforced twice — the query before the insert, and a unique index on
the collection, so two signups arriving at the same moment cannot both succeed.

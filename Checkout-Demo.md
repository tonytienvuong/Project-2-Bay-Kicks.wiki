# Checkout demo

> **Video (unlisted YouTube):** _paste the link here — replace this line_

The video shows the forms that collect the shipping address, billing address and payment,
then the confirmation page, and finally the `orders` collection in Atlas **before and
after** the order is placed.

## What is on screen, in order

1. **Atlas → Data Explorer → `baykicks.orders`** — the "before" reading (empty, or the
   number already there).
2. **The site → Cart → Checkout** with items in the cart. The page shows the saved user
   information, the shipping address, the billing address and the payment fields, plus the
   totals: subtotal, 9.5% tax and the total.
3. Fill in the addresses and the card details (card type and last four only are sent),
   then **Place order**.
4. **The confirmation page** — customer information, both addresses, the payment as card
   type + last four, every product with its name, product id and quantity, and the total
   *including tax*.
5. **Back to Atlas**, refresh `baykicks.orders` — one new document. Open it: `userId`
   points at the user document, `items` lists each product with `productId` and
   `quantity`, and `subtotal`, `tax` and `total` are stored on the order.
6. Back on the site, the cart is now empty, and **the cart again → Checkout is refused**
   because there is nothing to buy.

## What the demo is proving

- Checkout writes a real order document with a **reference back to the user** — that
  `userId` is the MongoDB `_id` of the account that placed it.
- The order stores the **total including tax**, broken out as subtotal, tax and total.
- The payment document holds **`cardType` and `last4` only** — no full card number, no CVV.
- An empty cart cannot be checked out, so refreshing the confirmation page cannot place a
  second order.

## What happens in the code

`GET /api/checkout` builds the numbers the page displays from the session cart.
`POST /api/orders` (`orderController.createOrder`) re-reads every product from the
`products` collection and re-prices the lines, so the total cannot be tampered with from
the browser. It then inserts one document into `orders`, and only after a successful
insert clears `req.session.cart`.

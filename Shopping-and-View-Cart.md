# Shopping and view cart demo

> **Video (unlisted YouTube):** _paste the link here — replace this line_

The video walks through shopping: several **different product pages**, each one added to
the cart, with the cart opened at **different points during the shopping trip** so the
running list of items is visible each time.

## What is on screen, in order

1. **Shop** — the 25 products loaded from MongoDB.
2. Open **one product**, choose a size and a colour, set the quantity, **Add to Cart** —
   the nav bar count goes from 0 to 1.
3. Go back, open **a different product**, add it — the count goes to 2, and the cart now
   holds two different products.
4. **Open the cart mid-shop** — the list shows both products with name, size, colour,
   quantity and price, plus the subtotal. Then close it and keep shopping.
5. Add a **third product**, then open the cart again — three lines, and the count matches
   what is listed.
6. On the cart page, press **+** and **−** on a line and watch the count and subtotal
   follow; **Remove** one line and watch it leave the list.

## What the demo is proving

- The cart survives moving between pages — it is **not** held in the browser tab's memory
  alone, it is a session on the server, and the app asks `GET /api/cart` for the truth
  after every change.
- The nav bar count and the cart page always agree, because both come from the same
  server answer.
- Adding the same product twice in the same size raises the quantity instead of making a
  duplicate line; a different size makes a separate line.

## What happens in the code

`POST /api/cart` runs `cartController.addToCart`. It looks the product up in the
`products` collection, so the price stored on the line is the database's price and not
whatever the browser sent. It then finds the matching line by product **+ size + colour**
and increments it, capped at the product's stock.

Every cart change answers with the whole cart and its count, so the React side never has
to guess — it redraws from the response. The cart code is explained line by line on
[the cart code explained](Cart-Code-Explained).

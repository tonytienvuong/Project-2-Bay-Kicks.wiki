# The cart code, explained

The rubric allows reusing existing cart code, "but you must be able to explain it". This
page walks through `server/controllers/cartController.js` and the React side that talks to
it. It is the whole cart, top to bottom.

## Where the cart actually lives

Not in the browser and not in MongoDB — in the **Express session**:

    req.session.cart = [
      { productId: 4, name: "Embarcadero Knit", price: 84.99, qty: 2,
        size: "10", color: "Black", image: "/images/shoe-04.jpg" },
      ...
    ]

`express-session` gives each browser a signed cookie holding a session id. The array
itself stays on the server, keyed by that id. Three consequences, and all three are worth
saying out loud in the demo:

- the cart **survives page changes and refreshes** — the React app is thrown away and
  rebuilt, the session is not;
- a **second tab sees the same cart**, because both tabs present the same cookie;
- the cart is **gone after a server restart**, because the default session store is
  memory. That is fine for a class project and is called out in the README.

The browser never sends a cart id and never sends prices. It sends a cookie, a product id,
a size, a colour and a quantity.

## The five helpers, in the order they are used

| Helper | What it is for |
|---|---|
| `products()` | hands back the `products` collection from the one shared Mongo connection |
| `getCart(req)` | returns `req.session.cart`, creating an empty array the first time |
| `findLine(cart, productId, size, color)` | finds a line — **same product in a different size is a different line** |
| `priceOf(product)` | the sale price when there is one, otherwise the normal price, rounded to cents |
| `readQty(value)` | turns whatever arrived in the body into a whole number, or `null` if it is not a number |
| `resolveProduct(body, query)` | loads the product and checks the size and colour are ones it actually comes in |
| `summarize(req)` | the response shape every cart route returns: `{ cart, count, subtotal }` |

`summarize` is why the nav bar badge and the cart page can never disagree: both are drawn
from the same answer, and `count` is the number of **pairs**, not the number of lines.

## Adding to the cart — `POST /api/cart`

1. `resolveProduct` looks the product up by id in `products`. **The name and the price on
   the line come from the database, not from the request body** — a posted price would be
   trivial to forge, which is exactly what the project page warns about.
2. The size and colour must both be ones the product offers. `Choose size and color` in
   the product page is not just a UI hint; the server rejects a size the product does not
   come in with a 400.
3. `readQty` clamps the quantity to a whole number in range, and the line cannot go past
   the product's `quantityInStock`.
4. `findLine` decides between *increment the existing line* and *push a new line*.
5. The route answers `summarize(req)`.

## Changing a quantity — `PUT /api/cart/:itemId`

`:itemId` is the product id. The body carries the new `qty`, plus `size` and `color` when
the same product sits in the cart in two sizes, so the right line is meant. A quantity of
zero removes the line; anything above stock is capped; a line that does not exist answers
404. Then `summarize(req)` again.

## Removing a line — `DELETE /api/cart/:itemId`

A DELETE has no body, so the size and colour arrive in the query string.
`resolveProduct` reads from `body || query`, finds the matching line and splices it out.
Answer: `summarize(req)`.

## The React side

`client/src/api.js` holds one function per endpoint (`getCart`, `addToCart`,
`updateCartItem`, `removeCartItem`), each a `fetch` with `credentials: 'include'` so the
session cookie travels.

- `NavBar.jsx` renders the count it is given.
- `App.jsx` calls `getCart()` on load and after every change, and passes the result down.
- `ProductDetailView.jsx` is the only place a line is created; the Add to Cart button stays
  disabled until a size **and** a colour are chosen.
- `CartView.jsx` / `CartItem.jsx` send the +/− and Remove requests.

The React state is a **mirror**. It is never the source of truth: after each write the app
re-reads `GET /api/cart` and redraws from the server's answer, which is why a reload never
loses a line.

## Things a reviewer should be able to answer

- Why is the cart in the session and not in `localStorage`? Because the rubric asks for the
  session, and because a price in `localStorage` is a price the user can edit.
- Why does `count` count pairs rather than lines? Because the badge means "how many shoes
  am I buying", and one line of two pairs is two.
- What happens if the same product is added in two sizes? Two lines; `findLine` matches on
  product **and** size **and** colour.
- What happens to the cart at checkout? It is emptied only after the order insert succeeds,
  so a failed insert does not lose the shopping.

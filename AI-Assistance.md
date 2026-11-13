# AI assistance

What AI was used for on Project 2, what it produced, and what the group did with it.
The course allows AI assistance and asks that submitted code be understood, explained and
maintainable by the people who submit it — this page is the honest record.

## What was asked for

- Restructure the Project 1 React storefront into the top-level `client/` and `server/`
  layout the project page asks for, keeping the views and styling from Project 1.
- An Express server with `body-parser`, `express-session`, routes → controllers, and one
  MongoDB connection opened in `startServer()`.
- The account endpoints: create, login, logout, read and update a profile, with bcrypt
  hashes and server-side re-validation.
- The session cart and the cart page endpoints.
- Checkout that writes an order with a reference to the user document.
- A Dockerfile so one Cloud Run service serves the API and the built React app.
- The `/docs` site, the Wiki pages, and the wording of the README.

## What came back

The server in `server/`, the new `client/src/api.js`, the restructured `App.jsx` and
components, the `Dockerfile`, the `docs/` site, and this Wiki.

## What the group changed or checked

- Ran the app and the endpoints locally against a real Atlas database, end to end:
  signup, duplicate signup, login, wrong password, add to cart, quantity change, remove,
  checkout, order visible in `orders`, empty-cart refused.
- Checked that `users` documents contain `passwordHash` and no plain password, and that
  `orders` documents contain `cardType` + `last4` and no card number.
- Adapted the naming to the course material (`body-parser`, the `Mat/MongoDB` sample's
  controller/route split, `ServerApiVersion` from Lab 10).
- Rewrote the parts that did not fit the Project 1 code the group had written, and fixed
  what the first live run broke.

## What the group can explain without the tool

Every file that carries a rubric item is walked through in
[the cart code explained](Cart-Code-Explained) and in the
[code tour](https://tonytienvuong.github.io/Project-2-Bay-Kicks/code-tour.html), which maps
each requirement to the function that implements it.

# AI assistance

What AI was used for on Project 2, what it produced, and what the group did with it.
The course allows AI assistance and asks that submitted code be understood, explained and
maintainable by the people who submit it — this page is the honest record.

What ai assisted

- An Express server with `body-parser`, `express-session`, routes → controllers, and one
  MongoDB connection opened in `startServer()`.
- The account endpoints: create, login, logout, read and update a profile, with bcrypt
  hashes and server-side re-validation.
- The session cart and the cart page endpoints.
- Checkout that writes an order with a reference to the user document.
- A Dockerfile so one Cloud Run service serves the API and the built React app.
- The `/docs` site, the Wiki pages, and the wording of the README.




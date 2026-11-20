****1. **Intro**:****
 Bay Kicks is a website that allows customers to browse products, create accounts, manage their shopping carts, place orders, and view their order history.

System Architecture : 
<img width="600" height="900" alt="download" src="https://github.com/user-attachments/assets/cfb1c67d-7a9e-4b27-8bc7-650f743b643f" />

**2. About application**
The application is divided into three main layers.

Frontend: we use React to manage the user interface, components, and application states.

Backend: we use Node.js and Express to handle API requests, data validation, and business logic.

Database: we use MongoDB Atlas to permanently store our products, users, and orders.

**3. Decision trees**





Create Account: 
<img width="1200" height="1800" alt="mermaid-diagram (1)" src="https://github.com/user-attachments/assets/a03980d2-b627-4b11-b062-0b32fec1104a" />
When a user creates an account, the frontend collects their information and sends a POST request to our backend.

The backend validates the information and communicates with MongoDB to check whether the username or email already exists.

If everything is valid, we hash the password using bcrypt for security and insert the new user into our database.

The backend then returns a successful response, and the user can proceed to log in.







Login: 
<img width="1200" height="1800" alt="mermaid-diagram (2)" src="https://github.com/user-attachments/assets/ae46f46a-a609-46c8-a1c1-d48cc7664bc3" />
When a user attempts to log in, the frontend sends their credentials to the backend.

The backend searches MongoDB for the user and uses bcrypt to compare the submitted password against the stored password hash.

If the credentials are correct, the backend stores the user's information in an Express session, allowing the application to recognize the authenticated user.

When the user logs out, the backend destroys that session.







Logout: 
<img width="1200" height="1800" alt="mermaid-diagram (3)" src="https://github.com/user-attachments/assets/85f797cf-1f80-4e2c-b80a-7623bb3b4184" />
The customer selects Logout.

The frontend sends a logout request to the backend.

The backend destroys the authenticated session.

The frontend updates the application to reflect the logged-out state.








Add to cart 
<img width="1200" height="1800" alt="image" src="https://github.com/user-attachments/assets/91bf4392-badc-4b42-8a53-47c0aed82dd9" />
When a customer adds a product to their shopping cart, the frontend sends the selected product information to the backend.

The backend communicates with MongoDB to verify the product, its available variations, and its inventory.

If the same product with the same size and color already exists in the cart, we increase its quantity. Otherwise, we create a new cart item.

The shopping cart itself is stored in the server-side session rather than MongoDB.





Add, Minus Quantity of a product AND Remove Product:
<img width="1200" height="1800" alt="image" src="https://github.com/user-attachments/assets/a3c601f5-01e7-4a3f-9a7d-3b23ac935213" />
The customer selects a product and its options.

The frontend sends an API request to the backend.

The backend checks MongoDB to verify the product, variation, and inventory.

The backend checks whether the same product, size, and color already exist in the cart.

If the item exists, its quantity is increased. Otherwise, a new cart item is created.

The updated cart is maintained in the server-side session.






Checkout and Place Order: 
<img width="1200" height="1800" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/3dbbc92d-596f-463e-8c0e-c924ac909bbf" />
The customer proceeds to checkout.

The application requires an authenticated user and a nonempty shopping cart.

The customer provides shipping, billing, and payment information.

The frontend submits the order information to the backend.

The backend retrieves current product prices from MongoDB.

The backend recalculates the subtotal, applies 9.5% sales tax, and determines the final total.

The completed order is inserted into MongoDB.

After successful order creation, the backend clears the shopping cart.

The frontend displays the order confirmation.







View Cart and Calculate Subtotal:
<img width="1200" height="1800" alt="image" src="https://github.com/user-attachments/assets/bec5d0c7-fafd-4fed-bc78-e76ebd46b321" />
The customer opens the shopping cart.

The frontend requests the current cart information from the backend.

The backend retrieves the cart information from the session.

The frontend displays the cart items and quantities.

The displayed subtotal is calculated by multiplying each item's price by its quantity and adding the results.





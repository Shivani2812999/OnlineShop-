# OnlineShop-Shopping Cart
A minimal e-commerce app where users can browse products, add items to a cart, update quantities, and checkout. The backend provides a hardcoded product list and simulates order processing. The frontend uses React and Redux for state management, with cart data saved in localStorage to persist across sessions.


## Project Goal
A minimal e-commerce site to list products and manage a shopping cart.

---

## Core Features

### Backend
- Provides an API endpoint that returns a hardcoded JSON list of products (5-6 items including id, name, price, and imageUrl). No database required.
- Provides a checkout API endpoint that accepts a list of product IDs and quantities, logs the order on the server console, and returns a success message.

### Frontend
- Fetches and displays products in a grid layout.
- Implements an "Add to Cart" button for each product.
- Manages cart state client-side using Redux Toolkit.
- Displays a cart view page listing items, quantities, and total price.
- "Checkout" button sends cart data to the backend checkout endpoint.
--------------------------------------------------------------------------------------------------------------------------------------------------------

## Bonus Features ✨​
- Allows users to modify the quantity of items in the cart.
- Persists cart contents in `localStorage` to survive page refreshes.
- Includes backend test cases for the `/products` endpoint.

---------------------------------------------------------------------------------------------------------------------------------------------------------

## Setup & Run Instructions

### Backend
1. Navigate to the backend folder:
   ```bash
   cd backend

2. Install dependencies:
   npm install
   
3. Start the backend server:
   npm start

4. The server will run at http://localhost:5000.

### Frontend
1. Navigate to the frontend folder:
   ```bash
   cd frontend

2. Install dependencies:
   npm install
   
3. Start the frontend app:
   npm start

4. The app will be accessible at http://localhost:3000.

### Testing
/products endpoint
Run backend tests with: npm test

------------------------------------------------------------------------------------------------------------------------------------------------------------

  ## Design Choices & Assumptions

1. Frontend state management uses Redux Toolkit for simplicity and scalability.

2. Cart state is persisted in localStorage to improve UX on page reloads.

3. Backend API is intentionally simple, with hardcoded product data and no database.

4. Checkout endpoint logs orders instead of processing payments (simulation only).

5. UI focuses on clarity and basic functionality over complex styling.
   
6. React toaster, localstorage, cloudinary to store images, etc



# FoodCloud — College Project
**Cloud-Based Food Ordering and Delivery Management System**

A responsive demo website built with HTML, CSS, JavaScript, Node.js, Express and SQLite.

## Features
- Responsive food menu with category filters and search
- Add/remove food from cart and automatic total calculation
- Checkout form and order placement
- SQLite database stores food items and orders
- Admin/restaurant dashboard to view orders and update order status
- Server checks food prices and quantities instead of trusting client totals
- Seeded demo food menu and demo admin access

## Requirements
- Node.js 18 or newer
- npm

## Run on your computer
1. Extract the ZIP.
2. Open a terminal in the project folder.
3. Run `npm install`
4. Run `npm start`
5. Open `http://localhost:3000`

## Demo admin
- Admin key: `admin123`
- Click **Restaurant / Admin panel** at the bottom of the page.
- This simple demo uses an admin key, not production-grade authentication.

## Project modules
1. Customer: browse menu, search, cart, checkout
2. Order management: create order, calculate price, save order
3. Restaurant/Admin: view incoming orders and change status
4. Database: users, food catalogue, order records
5. Cloud deployment: app can be hosted on a Node-compatible cloud service

## Suggested college project architecture
Customer browser → Web frontend → Express REST API → SQLite database
Restaurant dashboard → Express REST API → Order database
A real delivery partner module can be added later to assign riders and update delivery progress.

## API endpoints
- `GET /api/foods` — list available foods
- `POST /api/orders` — place order
- `GET /api/orders?admin_key=admin123` — admin order list
- `PATCH /api/orders/:id` — update order status

## Cloud deployment notes
For a demonstration, deploy the Node app to a service that supports Node.js and configure a persistent database volume. SQLite is convenient for a college prototype; for a multi-user production cloud deployment, replace it with PostgreSQL/MySQL, use secure password hashing and proper sessions/JWT, environment-based secrets, HTTPS, input validation, payment gateway integration and a separate delivery-partner login.

## Important
This is an educational prototype. It does not process real payments, send SMS notifications, authenticate customer accounts, or assign delivery agents. Do not use the demo admin key for a public production deployment.

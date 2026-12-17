# ShopSphere — E-Commerce Web Application

A beginner-friendly full-stack online store built with **Node.js, Express.js, MongoDB, HTML, CSS and JavaScript**.

## Features

- Product catalogue with search
- Shopping cart and checkout
- User registration and login with JWT authentication
- Role-based access: regular user and admin
- Admin product management (create, read, update, delete)
- Order placement and order tracking
- Admin order list and status management
- Responsive layout for desktop and mobile

## Tech stack

- Frontend: HTML5, CSS3, Vanilla JavaScript
- Backend: Node.js, Express.js
- Database: MongoDB + Mongoose
- Authentication: JSON Web Tokens (JWT) and bcrypt password hashing

## Requirements

Install Node.js (LTS) and MongoDB Community Server, or create a MongoDB Atlas database.

## Run locally

1. Download or clone this repository.
2. Open the project folder in VS Code.
3. Install packages:

   ```bash
   npm install
   ```

4. Create a `.env` file by copying `.env.example`. Add your MongoDB connection string and a long random JWT secret.
5. Start MongoDB if you are using a local database.
6. Create the admin account:

   ```bash
   npm run seed:admin
   ```

   The admin email and password are read from `.env`. Change the example credentials before using the app.

7. Start the server:

   ```bash
   npm run dev
   ```

8. Open **http://localhost:5000** in your browser.

## Default admin setup

Set these values in `.env` before running the seed command:

```env
ADMIN_NAME=Store Admin
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=ChangeMe123!
```

These are example values only. Replace the password with your own strong password. Never commit `.env` to GitHub.

## Main API routes

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Register user |
| POST | `/api/auth/login` | Public | Login |
| GET | `/api/auth/me` | Signed in | Current user |
| GET | `/api/products` | Public | List products |
| GET | `/api/products/:id` | Public | Product details |
| POST | `/api/products` | Admin | Create product |
| PUT | `/api/products/:id` | Admin | Update product |
| DELETE | `/api/products/:id` | Admin | Delete product |
| POST | `/api/orders` | Signed in | Place order |
| GET | `/api/orders/my-orders` | Signed in | View own orders |
| GET | `/api/orders` | Admin | View all orders |
| PATCH | `/api/orders/:id/status` | Admin | Update order status |

## Suggested GitHub repository description

A responsive full-stack e-commerce web application featuring product management, shopping cart, checkout, JWT authentication, role-based admin access, MongoDB integration and order tracking.

## Important notes

- This is a learning/demo project, not a production-ready commerce platform.
- Checkout records an order but does not process real payments.
- For production, add payment gateway integration, stronger validation, rate limiting, image uploads, transactional stock updates, automated tests and deployment configuration.
- Use a strong `JWT_SECRET`; do not upload `.env` or real credentials to GitHub.

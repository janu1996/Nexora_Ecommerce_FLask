# NEXORA | Flask E-commerce Application

NEXORA is a full-stack e-commerce web application developed using Python, Flask, and MySQL. It provides customers with a complete online shopping experience, including account registration, email verification, product discovery, wishlist management, cart operations, secure online payments, and order management.

The application also includes convenient shopping features such as **Reorder**, allowing customers to purchase previously ordered products again, and **Delete Order**, enabling customers to manage their order history.

## Features

- **Customer Authentication** — Register, verify email using OTP, log in, and log out securely.
- **Product Catalog** — Browse products, search by product name, filter by category, and view product details.
- **Wishlist Management** — Add products to a wishlist, view saved products, and manage wishlist items.
- **Shopping Cart** — Add products, remove items, update quantities, and manage cart contents.
- **Secure Checkout** — Review cart items and proceed through the checkout process.
- **Payment Integration** — Integrated Razorpay payment gateway for online transactions, including payment processing and server-side payment verification.
- **Order Management** — Place orders and view previous purchases through order history.
- **Reorder Functionality** — Reorder previously purchased products directly from order history without manually searching for each product again.
- **Order History Management** — Delete orders from order history and manage previous purchases.
- **Invoices** — View order invoices and print or save them as PDF.
- **Database Management** — MySQL database integration for storing customer information, products, cart items, orders, payments, and related records.

## Backend and Software Environment

| Area | Technology |
|---|---|
| Backend | Python, Flask |
| Frontend | HTML, CSS, Bootstrap, JavaScript, Jinja2 |
| Database | MySQL |
| Database Connectivity | MySQL Connector/Python |
| Authentication | Flask sessions, bcrypt |
| Email Integration | SMTP, Email OTP Verification |
| Payment Gateway | Razorpay |
| Development Environment | Python 3, Virtual Environment, MySQL |
| Deployment | EthioDeploy |

## Payment Integration – Razorpay

**Razorpay integration is one of the key features of NEXORA.**

The application integrates the Razorpay payment gateway to provide customers with an online payment experience during checkout.

### Payment Workflow

1. Customer adds products to the shopping cart.
2. Customer proceeds to checkout and confirms the order.
3. Flask creates a payment order using Razorpay.
4. Razorpay Checkout opens in the browser.
5. Customer completes the payment using the available test payment methods.
6. Razorpay returns the payment details to the application.
7. Flask verifies the payment signature on the server.
8. After successful verification, the payment reference and order status are updated in MySQL.

### Payment Security

- Server-side payment signature verification.
- Secure handling of Razorpay API credentials through environment variables.
- Payment and order information stored in MySQL.
- Payment confirmation handled by the Flask backend.

**Note:** Razorpay test credentials should be used for development. Live transactions require valid production API credentials.

## Additional Shopping Features

### 1. Wishlist

Customers can save products they are interested in and access them later through their wishlist.

### 2. Reorder

Customers can use the Reorder option from order history to purchase previously ordered products again, making repeat purchases easier.

### 3. Delete Order from History

Customers can remove orders from their order history using the Delete Order functionality.

### 4. Order History

Customers can review their previous purchases, access order details, and use the available order management options.

## Database Structure

NEXORA uses MySQL to store and manage application data.

The database contains the following core tables:

| Table Name | Purpose |
|---|---|
| `USERS` | Stores customer account information. |
| `PRODUCTS` | Stores product details, prices, and stock information. |
| `CATEGORIES` | Maintains product categories. |
| `CART` | Stores shopping cart information. |
| `ORDERS` | Maintains customer order records. |
| `ORDER_DETAILS` | Stores individual products associated with orders. |
| `PAYMENTS` | Stores payment transaction information. |

## Project Structure

The application is organized into separate modules for database operations, application routes, templates, and static resources.

| File / Folder | Purpose |
|---|---|
| `app.py` | Main Flask application and application routes. |
| `payment.py` | Payment gateway integration and payment verification. |
| `admin.py` | Admin-related functionality, if enabled. |
| `utils.py` | Common utility functions and email OTP functionality. |
| `database/` | Database connectivity, table creation, and SQL operations. |
| `templates/` | HTML templates rendered using Jinja2. |
| `templates/user/` | Customer-facing product, cart, wishlist, checkout, and order pages. |
| `templates/admin/` | Admin dashboard templates, if enabled. |
| `static/css/` | Application stylesheets. |
| `static/js/` | JavaScript files, including checkout functionality. |
| `static/images/` | Product images and other static assets. |
| `requirements.txt` | Python package dependencies. |
| `.env` | Environment-specific configuration and secret credentials. |
| `.gitignore` | Excludes sensitive files and unnecessary project folders from Git. |

## Local Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd NEXORA
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate on Windows:

```bash
venv\Scripts\activate
```

Activate on Linux/macOS:

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root directory and configure the required credentials.

```env
MYSQLHOST=localhost
MYSQLUSER=your_mysql_user
MYSQLPASSWORD=your_mysql_password
MYSQL_DATABASE=ecommerce

SECRET_KEY=your_secret_key

SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email
SMTP_PASSWORD=your_email_app_password

RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
```

Replace the example values with your actual configuration.

**Important:** Never upload `.env` or payment gateway secret credentials to GitHub.

### 5. Configure MySQL

1. Start your MySQL server.
2. Create the `ecommerce` database.
3. Import the provided database schema or initialize the database using the application's database initialization process.
4. Configure the database credentials in `.env`.
5. Verify that all required tables and relationships are available.

### 6. Run the Application

```bash
python app.py
```

Open the application in your browser using the local URL displayed by Flask, for example:

```text
http://127.0.0.1:5000
```

## SQL Queries and Database Operations

| Feature | SQL Operations |
|---|---|
| User Registration | `INSERT` |
| User Authentication | `SELECT` |
| Email Verification | `UPDATE` and `SELECT` |
| Product Search | `SELECT`, `WHERE`, `LIKE` |
| Wishlist | `INSERT`, `SELECT`, `DELETE` |
| Cart Management | `INSERT`, `UPDATE`, `DELETE` |
| Order Creation | `INSERT` and database transactions |
| Order History | `SELECT`, `JOIN`, `GROUP BY` |
| Reorder | Retrieve previous order details and create a new cart/order flow |
| Delete Order | `DELETE` or the application's configured order removal operation |
| Payment Management | `INSERT`, `SELECT`, `UPDATE` |

## Deployment

NEXORA is prepared for deployment using EthioDeploy.

The deployment process includes:

1. Preparing the production database schema.
2. Configuring database connection details.
3. Setting production environment variables.
4. Configuring Flask application startup.
5. Adding Razorpay and SMTP credentials through the deployment environment.
6. Deploying the application and testing the production URL.

## Demo Flow

1. Register a new customer account.
2. Verify the email using OTP.
3. Log in to the application.
4. Browse products and search for a product.
5. Add products to the wishlist.
6. Add products to the shopping cart and update quantities.
7. Proceed to checkout.
8. Complete a Razorpay test payment.
9. Verify the successful payment and order confirmation.
10. Open order history and view previous purchases.
11. Use Reorder to purchase previously ordered products again.
12. Use Delete Order to manage order history.
13. Open an invoice and print or save it as PDF.

## Technical Interview Questions

| Question | Answer |
|---|---|
| What is NEXORA? | A full-stack e-commerce application developed using Flask, Python, and MySQL. |
| Why did you use Flask? | Flask provides a lightweight framework for building backend routes, handling requests, and integrating database operations. |
| Which database is used? | MySQL is used to store customer, product, cart, order, and payment information. |
| How does the wishlist work? | It allows customers to save products for future reference. |
| What is the Reorder feature? | It allows customers to purchase previously ordered products again without repeating the entire product discovery process. |
| How does Delete Order work? | It allows customers to remove orders from their order history through the application's order management functionality. |
| How is payment integrated? | Razorpay Checkout is integrated into the application, with payment verification performed by the Flask backend. |
| Why is payment signature verification important? | It helps verify that the payment response is authentic and has not been tampered with. |
| How does order creation work? | The application stores order information and associated product details in MySQL. |
| What is the purpose of environment variables? | They keep sensitive credentials and environment-specific settings outside the application source code. |

## Future Enhancements

- Product ratings and customer reviews.
- Advanced product recommendations.
- Discount coupons and promotional offers.
- Real-time order tracking.
- Enhanced sales and order analytics.
- Additional payment options.

---

**NEXORA – Your Shopping Experience, Simplified.**

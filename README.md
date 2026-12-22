
# ShopSphere – AI-Powered E-Commerce Platform

ShopSphere is a full-stack e-commerce application built with the MERN stack. It provides customers with an online shopping experience and administrators with a dashboard for managing products, inventory, orders, and users.

The platform integrates **Google Gemini 2.5 Flash** for natural-language product recommendations and **Brevo** for transactional order emails.

## Features

### Customer Module

- User registration, login, and profile management.
- Browse products by category and search by name or description.
- Sort products by price, rating, and listing order.
- View product details, prices, and stock availability.
- Add products to a cart, update quantities, and remove items.
- Persist the shopping cart in browser local storage.
- Complete a three-step checkout: shipping, payment-method selection, and order review.
- View order history and order status.
- Receive order confirmation and status-update emails when email delivery is configured.
- Discover products through natural-language AI recommendations.

### Admin Module

- View dashboard statistics.
- Create, update, and delete products.
- Manage product categories, prices, and stock quantities through the product form.
- View customer accounts and manage user details and roles.
- View customer orders and update order status.
- Restore stock when an order is cancelled and check stock before reactivating a cancelled order.

## AI-Powered Product Recommendations

ShopSphere's AI Predictor helps customers find relevant products using natural-language requests rather than relying solely on keyword searches.

Example prompt:

> Suggest suitable laptops for programming and content creation.

### Recommendation Workflow

1. The React frontend sends the customer's prompt to `POST /api/ai/predict`.
2. The Express backend retrieves the product catalog from MongoDB.
3. The backend constructs a structured prompt containing the user request and available product IDs, names, categories, and descriptions.
4. Google Gemini 2.5 Flash is asked to return a JSON array of matching product IDs.
5. The backend parses the response and retrieves the corresponding product records from MongoDB.
6. The frontend is designed to display the matching products.

This is a catalog-grounded LLM recommendation approach. It uses the current product catalog rather than customer purchase history or a separately trained recommendation model.

## Technology Stack

| Layer | Technology |
| --- | --- |
| Frontend | React.js, Vite, JavaScript, CSS |
| Routing | React Router |
| State Management | React Context API |
| HTTP Client | Axios |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT and bcryptjs |
| Authorization | Role-based access control |
| AI Integration | Google Gemini 2.5 Flash API |
| Email Notifications | Brevo API |
| Configuration | dotenv, CORS |
| Version Control | Git and GitHub |

## System Architecture

## System Architecture

              Customer / Admin
                     |
              React Frontend
                     |
              Axios / REST APIs
                     |
           Node.js + Express.js
                     |
    +----------------+----------------+
    |                |                |
Authentication   Product & Order   AI Recommendation
 JWT + RBAC        Management        Controller
    |                |                |
    +--------- MongoDB Database ------+
                     |                |
              Email Service     Gemini 2.5 Flash
                     |
                 Brevo API
                     |
           Email Notifications


## Order Processing Workflow

1. A customer adds products to the shopping cart.
2. The customer enters shipping details, selects a payment method, and reviews the order.
3. The backend checks product availability and stock.
4. Product stock is decremented and the order is stored in MongoDB.
5. An order-confirmation email is requested through Brevo.
6. An administrator can update the order status to Pending, Processing, Shipped, Delivered, or Cancelled.
7. Cancelling an order restores its stock. Supported status changes trigger email notifications.

**Payment scope:** Cash on Delivery, UPI, and card are available as checkout method choices. The project does not currently integrate a live online payment gateway.

## Project Structure

```text
Ecommerce/
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   │   └── emailService.js
│   ├── makeAdmin.js
│   ├── server.js
│   └── package.json
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- Node.js 22.13 or later (or a compatible Node.js 20.19+ release)
- npm
- MongoDB instance or MongoDB Atlas account
- Google Gemini API key
- Brevo API key and verified sender address for transactional emails

### 1. Clone the Repository

```bash
git clone https://github.com/AnandRao05/Ecommerce.git
cd Ecommerce
```

### 2. Configure the Backend

```bash
cd backend
npm ci
```

Create a `.env` file in the backend directory:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/shopx
JWT_SECRET=replace_with_a_long_random_secret
FRONTEND_URL=http://localhost:5173

GEMINI_API_KEY=your_gemini_api_key

BREVO_API_KEY=your_brevo_api_key
BREVO_SENDER_EMAIL=your_verified_sender@example.com
BREVO_SENDER_NAME=ShopSphere
```

For MongoDB Atlas, replace the local MongoDB URI with your Atlas connection string.

Start the backend from the backend directory:

```bash
node --env-file=.env server.js
```

The backend will be available at `http://localhost:5000`, and the REST API at `http://localhost:5000/api`.

### 3. Configure the Frontend

Open a separate terminal in the repository root:

```bash
cd frontend
npm ci
```

Create `frontend/.env`:

```env
VITE_API_URL=http://localhost:5000/api
```

Start the frontend:

```bash
npm run dev
```

Open the application in your browser:

```text
http://localhost:5173
```

### 4. Create an Administrator

1. Register a new account through the signup page.
2. In the backend directory, run:

```bash
node makeAdmin.js your-email@example.com
```

3. Sign out and sign in again using the promoted account.
4. Visit `http://localhost:5173/admin` to manage products and orders.

Add sample products through the admin dashboard to populate the storefront and enable catalog-based AI recommendations.

## REST API Endpoints

Protected endpoints use an `Authorization: Bearer <JWT>` header.

### Authentication

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/auth/register` | Register a customer |
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/auth/me` | Get authenticated user details |
| PUT | `/api/auth/profile` | Update the authenticated user's profile |

### Products

| Method | Endpoint | Access |
| --- | --- | --- |
| GET | `/api/products` | Public |
| GET | `/api/products/:id` | Public |
| POST | `/api/products` | Admin |
| PUT | `/api/products/:id` | Admin |
| DELETE | `/api/products/:id` | Admin |

### Orders

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/orders` | Place an order (authenticated) |
| GET | `/api/orders/me` | View own orders (authenticated) |
| GET | `/api/orders/:id` | Retrieve an order (authenticated) |
| GET | `/api/orders` | View all orders (admin) |
| PUT | `/api/orders/:id/status` | Update order status (admin) |

### User Management

| Method | Endpoint | Access |
| --- | --- | --- |
| GET | `/api/users` | Admin |
| PUT | `/api/users/:id` | Admin |
| DELETE | `/api/users/:id` | Admin |

### AI Recommendations

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/ai/predict` | Recommend products from a natural-language prompt |

Example request body:

```json
{
  "prompt": "Suggest products for a home workout"
}
```

The endpoint returns an array of matching product records.

## Engineering Highlights

- Modular REST API architecture using routes, controllers, and Mongoose models.
- JWT authentication and bcrypt password hashing.
- Role-based administrator middleware and protected frontend routes.
- Axios interceptors for authorization headers and handling unauthorized responses.
- React Context API for authentication, cart, and toast state.
- Catalog-grounded LLM recommendations using structured prompts and JSON parsing.
- Stock management integrated with order creation and cancellation.
- Transactional order notifications using Brevo.

## Future Improvements

- Real payment gateway integration and payment verification.
- Production hardening: order ownership checks, server-side price calculation, atomic inventory operations, and AI endpoint rate limiting.
- Improve AI recommendation UI state handling and validate generated product IDs.
- Improve environment configuration and remove insecure development defaults.
- Automated unit and integration tests.
- Wishlist, product reviews, and analytics.
- Personalized recommendations using user preferences and purchase history.
- Docker and CI/CD integration.

## Author

**Khetavath Anand Rao**  
B.Tech in Computer Science and Engineering, RGUKT Basar

- [GitHub](https://github.com/AnandRao05)
- [LinkedIn](https://www.linkedin.com/in/khetavath-anand-rao-0ba2b730b/)
- [Project Repository](https://github.com/AnandRao05/Ecommerce)

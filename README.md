# Syntecxhub_Product_CRUD_API

RESTful **Product CRUD API** with **Category & Price Range Filtering** and **Pagination**, built with **Node.js**, **Express**, and **MongoDB (Mongoose)** for the **Syntecxhub Back-End Development Internship (Week 1 - Project 2)**.

---

## Features

- **Full CRUD Operations**: Create, Read (List + Single by ID), Update, and Delete `Product` resources (`name`, `price`, `description`, `category`).
- **Filtering**: Filter products by `category` (case-insensitive), price range (`minPrice`, `maxPrice`), and optional keyword `search`.
- **Pagination**: Paginate results with `?page=1&limit=10` and receive full pagination metadata (`totalItems`, `totalPages`, `currentPage`, `limit`, `hasNextPage`, `hasPrevPage`).
- **Graceful Error Handling**: Centralized handling for missing resources (`404 Not Found`), invalid MongoDB `ObjectId`s (`400 Bad Request`), and validation errors.
- **Postman Ready**: Includes `postman_collection.json` for immediate testing.

---

## Project Structure

```text
Syntecxhub_Product_CRUD_API/
├── .env.example
├── .gitignore
├── README.md
├── package.json
├── postman_collection.json
├── server.js
└── src/
    ├── app.js
    ├── config/
    │   └── db.js
    ├── controllers/
    │   └── productController.js
    ├── middleware/
    │   └── errorHandler.js
    ├── models/
    │   └── Product.js
    └── routes/
        └── productRoutes.js
```

---

## Getting Started

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment Variables
```bash
cp .env.example .env
```

```env
PORT=5001
MONGO_URI=mongodb://127.0.0.1:27017/syntecxhub_products_db
NODE_ENV=development
```

### 3. Start the Server
```bash
# Development mode
npm run dev

# Production mode
npm start
```

---

## API Endpoints

| Method | Endpoint | Description | Success Status |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/products` | Create a new product | `201 Created` |
| `GET` | `/api/products` | List products (supports `category`, `minPrice`, `maxPrice`, `search`, `page`, `limit`) | `200 OK` |
| `GET` | `/api/products/:id` | Get a single product by ID | `200 OK` |
| `PUT` | `/api/products/:id` | Update a product by ID | `200 OK` |
| `DELETE` | `/api/products/:id` | Delete a product by ID | `200 OK` |

### Sample Requests

#### 1. Create a Product (`POST /api/products`)
```bash
curl -X POST http://localhost:5001/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Mechanical Keyboard",
    "price": 129.99,
    "description": "RGB hot-swappable mechanical keyboard",
    "category": "Electronics"
  }'
```

#### 2. Filter & Paginate Products (`GET /api/products`)
```bash
curl "http://localhost:5001/api/products?category=Electronics&minPrice=50&maxPrice=200&page=1&limit=10"
```

#### 3. Get Product by ID (`GET /api/products/:id`)
```bash
curl http://localhost:5001/api/products/<PRODUCT_ID>
```

#### 4. Update Product (`PUT /api/products/:id`)
```bash
curl -X PUT http://localhost:5001/api/products/<PRODUCT_ID> \
  -H "Content-Type: application/json" \
  -d '{
    "price": 109.99
  }'
```

#### 5. Delete Product (`DELETE /api/products/:id`)
```bash
curl -X DELETE http://localhost:5001/api/products/<PRODUCT_ID>
```

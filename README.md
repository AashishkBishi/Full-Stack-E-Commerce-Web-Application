# Django React E-Commerce Project

A full-stack e-commerce application built with Django REST Framework and React. This project simulates a real online shopping experience where users can browse products, manage their cart, and place orders through a clean and responsive interface.

The main goal of this project was to learn how a modern e-commerce application works by building both the frontend and backend from scratch and connecting them through REST APIs.

## About the Project

This application allows users to create an account, browse products by category, view product details, and manage their shopping cart. Authentication is handled using JWT, and cart data is stored on the backend so users can access it across sessions.

On the administration side, Django Admin makes it easy to manage products, categories, and customer orders.

## Features

* User registration and login using JWT authentication
* Browse products and categories
* View detailed product information
* Add products to the shopping cart
* Update quantities or remove items from the cart
* Persistent cart for authenticated users
* Protected checkout functionality
* Responsive design using Tailwind CSS
* Product and order management through Django Admin

## Tech Stack

### Frontend

* React
* Vite
* Tailwind CSS
* React Router
* Context API

### Backend

* Django
* Django REST Framework
* Simple JWT
* PostgreSQL
* Django CORS Headers

## Project Structure

```text
backend/
├── backend/
├── store/
├── media/
└── manage.py

frontend/
├── src/
│   ├── components/
│   ├── context/
│   ├── pages/
│   ├── utils/
│   └── App.jsx
├── package.json
└── vite.config.js
```

## Getting Started

### Backend Setup

Move to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it:

Windows:

```bash
venv\Scripts\activate
```

Linux/macOS:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file and add your database configuration:

```env
DB_NAME=your_db_name
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_HOST=localhost
DB_PORT=5432
```

Apply migrations:

```bash
python manage.py migrate
```

Create an admin account:

```bash
python manage.py createsuperuser
```

Start the backend server:

```bash
python manage.py runserver
```

Backend URL:

```text
http://127.0.0.1:8000
```

## Frontend Setup

Navigate to the frontend folder:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Run the development server:

```bash
npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

## API Endpoints

| Method | Endpoint            | Description         |
| ------ | ------------------- | ------------------- |
| POST   | /api/register/      | Register a new user |
| POST   | /api/token/         | User login          |
| POST   | /api/token/refresh/ | Refresh JWT token   |
| GET    | /api/products/      | Get all products    |
| GET    | /api/products/{id}/ | Get product details |
| GET    | /api/categories/    | Get all categories  |
| GET    | /api/cart/          | View user cart      |
| POST   | /api/cart/add/      | Add item to cart    |
| POST   | /api/orders/create/ | Create an order     |

## What I Learned

This project helped me improve my understanding of:

* Building REST APIs with Django REST Framework
* JWT-based authentication
* Managing application state in React
* Working with PostgreSQL databases
* Connecting frontend and backend applications
* Handling shopping cart logic
* Creating responsive user interfaces with Tailwind CSS

## Future Improvements

Some features I would like to add in future versions:

* Product search and filtering
* Wishlist functionality
* Payment gateway integration
* Order history page
* Product reviews and ratings
* Email notifications
* User profile management

## License

This project was built for learning and portfolio purposes.

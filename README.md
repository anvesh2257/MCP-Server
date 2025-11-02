# E-Commerce App

A full-stack e-commerce application built with React frontend and Hono API backend.

## Project Structure

```
.
├── backend/          # Hono API server
│   ├── src/
│   │   └── index.ts  # API routes and server setup
│   ├── package.json
│   └── tsconfig.json
├── frontend/         # React application
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── package.json
│   └── vite.config.ts
└── README.md
```

## Features

- **Product Catalog**: Browse products with filtering by category
- **Product Details**: View detailed product information
- **Shopping Cart**: Add, update, and remove items from cart
- **RESTful API**: Clean API endpoints for products and cart management

## Tech Stack

### Backend
- **Hono**: Fast web framework for the Edge
- **TypeScript**: Type-safe development

### Frontend
- **React**: UI library
- **React Router**: Client-side routing
- **Vite**: Fast build tool and dev server
- **TypeScript**: Type-safe development

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

The API will be running on `http://localhost:3000`

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

The frontend will be running on `http://localhost:5173`

## API Endpoints

### Products
- `GET /api/products` - Get all products (optional query: `?category=Electronics`)
- `GET /api/products/:id` - Get product by ID
- `POST /api/products` - Create a new product

### Cart
- `GET /api/cart/:userId` - Get user's cart
- `POST /api/cart/:userId` - Add item to cart
- `PUT /api/cart/:userId/:productId` - Update cart item quantity
- `DELETE /api/cart/:userId/:productId` - Remove item from cart

## Development

### Backend
```bash
cd backend
npm run dev      # Start dev server with hot reload
npm run build    # Build for production
npm start        # Run production build
```

### Frontend
```bash
cd frontend
npm run dev      # Start dev server
npm run build    # Build for production
npm run preview  # Preview production build
```

## Notes

- The backend uses in-memory storage for products and cart. For production, you should integrate with a database.
- User authentication is not implemented. Currently using a hardcoded `userId` ('user1').
- Replace placeholder images with actual product images.

## Future Enhancements

- User authentication and authorization
- Database integration (PostgreSQL, MySQL, or MongoDB)
- Payment processing integration
- Order management system
- Product search functionality
- User reviews and ratings
- Admin dashboard
- Image upload functionality

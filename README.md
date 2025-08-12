# Bikini E-commerce Monorepo

This is a monorepo containing both the frontend and backend for the Bikini e-commerce application.

## Project Structure

```
bikini/
├── frontend/     # Nuxt Commerce frontend (cloned from template)
├── backend/      # Medusa.js backend (v2)
└── README.md     # This file
```

## Frontend (Nuxt Commerce)

The frontend is based on the [Nuxt Commerce template](https://github.com/Baroshem/nuxt-commerce) and provides a modern e-commerce storefront built with Nuxt.js.

### Setup

```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

The frontend will be available at http://localhost:3000

## Backend (Medusa.js v2)

The backend is built with Medusa.js v2, a modern headless commerce engine that provides all the necessary APIs for e-commerce functionality.

### ✅ Current Status: RUNNING

The Medusa backend is now successfully running with:
- Database: PostgreSQL on Neon (remote)
- Cache: In-memory (can be upgraded to Redis later)
- Admin Dashboard: Available at http://localhost:9000/app

### Setup

```bash
cd backend
cp .env.template .env
# Update .env with your database connection string
yarn install
yarn build
yarn medusa db:migrate  # Run database migrations
yarn dev                 # Start development server
```

### Access Points

- **Admin Dashboard**: http://localhost:9000/app
- **Store API**: http://localhost:9000
- **Admin API**: http://localhost:9000/admin

## Database

The backend connects to a remote PostgreSQL database hosted on Neon. The connection string is configured in the backend's `.env` file.

## Development

Both projects can be run simultaneously for full-stack development:

1. **Backend**: `cd backend && yarn dev` (runs on port 9000)
2. **Frontend**: `cd frontend && npm run dev` (runs on port 3000)

## Next Steps

1. **Test the Admin Dashboard**: Visit http://localhost:9000/app to access the Medusa admin panel
2. **Create Products**: Use the admin dashboard to add products, categories, and inventory
3. **Configure Payment/Shipping**: Set up payment providers and shipping options
4. **Frontend Integration**: Later, we'll integrate the frontend with the backend APIs

## Features

- **Frontend**: Modern e-commerce storefront with Nuxt.js
- **Backend**: Headless commerce API with Medusa.js v2
- **Database**: PostgreSQL with Neon hosting
- **Cache**: In-memory cache (Redis can be configured later)
- **Admin**: Built-in admin dashboard for product management
- **API**: RESTful APIs for all e-commerce operations 
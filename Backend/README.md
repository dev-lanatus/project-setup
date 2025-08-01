# Backend - Express Server

A Node.js Express backend server with basic API endpoints.

## Features

- Express.js server with middleware setup
- CORS enabled for frontend communication
- Security headers with Helmet
- Request logging with Morgan
- Environment variable support
- Basic API endpoints
- Error handling middleware

## Setup

1. Install dependencies:

```bash
npm install
```

2. Create environment file:

```bash
cp env.example .env
```

3. Start the development server:

```bash
npm run dev
```

## Available Scripts

- `npm start` - Start production server
- `npm run dev` - Start development server with nodemon
- `npm test` - Run tests (not configured yet)

## API Endpoints

- `GET /` - Welcome message
- `GET /api/health` - Health check
- `GET /api/users` - Get mock users

## Server Information

- Default port: 5000
- Development URL: http://localhost:5000
- Health check: http://localhost:5000/api/health

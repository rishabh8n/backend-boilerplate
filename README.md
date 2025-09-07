# Backend Template

A robust backend template built with **Express.js** and a curated set of essential packages for rapid API development.

## Features

- **Express.js**: Fast, unopinionated web framework for Node.js.
- **Redis**: In-memory data store for caching and session management.
- **Mongoose**: Elegant MongoDB object modeling for Node.js.
- **Resend**: Email sending made simple.
- **bcryptjs**: Secure password hashing.
- **Morgan**: HTTP request logger middleware.
- **Rate Limiter**: Protect your APIs from abuse and brute-force attacks.

## Getting Started

### Prerequisites

- Node.js (v16+)
- MongoDB
- Redis

### Installation

```bash
git clone https://github.com/yourusername/backend-template.git
cd backend-template
npm install
```

### Running the Server

```bash
npm start
```

## Folder Structure

```
backend-template/
├── src/
│   ├── config/
│   ├── models/
│   ├── routes/
│   ├── features/
│   │   └── feature-1/
│   │       └── feature-1/
│   │           ├── controllers/
│   │           ├── models/
│   │           └── routes/
│   ├── middlewares/
│   └── utils/
├── .env
├── package.json
└── README.md
```

## Scripts

- `npm start` — Start the server
- `npm run dev` — Start the server with nodemon for development

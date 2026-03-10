# ConnectHub Backend

Node.js + Express + MongoDB backend for a centralized contact management system with JWT-based authentication, contact CRUD, tagging, and search.

## Setup

1. Install dependencies:
   - `npm install`
2. Copy `.env.example` to `.env` and adjust values:
   - `PORT`
   - `MONGO_URI`
   - `MONGO_DB_NAME`
   - `JWT_SECRET`
3. Start MongoDB locally (or point `MONGO_URI` to your MongoDB instance).

## Run the server

- Development with auto-restart: `npm run dev`
- Production-style run: `npm start`

Server will start on `http://localhost:5000` and respond with **Backend is running** on the root path.

## API Overview

- `POST /api/auth/register` – Register user (name, email, password)
- `POST /api/auth/login` – Login and get JWT
- `GET /api/auth/me` – Get current user (requires `Authorization: Bearer <token>`)
- `GET /api/contacts` – List/search contacts (query: `q`, `tag`)
- `POST /api/contacts` – Create contact
- `GET /api/contacts/:id` – Get contact by id
- `PUT /api/contacts/:id` – Update contact
- `DELETE /api/contacts/:id` – Delete contact

You can test these endpoints using Thunder Client or Postman.

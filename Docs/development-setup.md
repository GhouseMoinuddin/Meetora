# Meetora — Development Setup

## Prerequisites

- **Node.js**: v20.6+ recommended (verified on **v24.19.0**, which natively supports `process.loadEnvFile` used in `backend/src/app.js`).
- **npm**: Included with Node.js.
- **MongoDB**: A MongoDB Atlas cluster or local MongoDB instance (`mongodb://127.0.0.1:27017/meetora`).

## 1. Install Dependencies

Install packages separately for the backend and frontend:

```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

## 2. Configure Backend Environment

Create `backend/.env` with your MongoDB connection string and optional port:

```env
MONGODB_URL=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/meetora
PORT=8000
```

Notes:
- `backend/src/app.js` accepts either `MONGODB_URI` or `MONGODB_URL`.
- If neither is set, the server logs a warning and falls back to `mongodb://127.0.0.1:27017/meetora`.
- If your MongoDB password contains special characters (`@`, `:`, `/`, `#`, `?`, `%`), URL-encode them in the connection string.

## 3. Run the Application Locally

Start the backend and frontend in separate terminals:

```bash
# Terminal 1 — Backend (http://localhost:8000)
cd backend
npm run dev       # uses nodemon src/app.js
# or: npm start   # uses node src/app.js
```

```bash
# Terminal 2 — Frontend (http://localhost:3000)
cd frontend
npm start
```

## 4. Available Scripts

### Backend (`backend/package.json`)
- `npm run dev`: Runs `nodemon src/app.js` for development auto-reload.
- `npm start`: Runs `node src/app.js`.
- `npm run prod`: Runs `pm2 src/app.js`.

### Frontend (`frontend/package.json`)
- `npm start`: Starts the Create React App development server on port `3000`.
- `npm run build`: Builds the production bundle into `frontend/build/`.
- `npm test`: Runs Jest unit/component tests in watch mode (`CI=true npm test -- --watchAll=false` for a single run).

# Zerodha Clone

A full-stack clone of the Zerodha trading platform, built with the MERN stack. The project is split into three independent apps:

| App | Description | Tech Stack | Default Port |
|---|---|---|---|
| `frontend` | Public landing page (Home, Signup, About, Product, Pricing, Support) | React, React Router, Bootstrap 5 | `3001`* |
| `dashboard` | Trading dashboard (Holdings, Positions, Orders, Watchlist, Funds) | React, MUI, Chart.js, Axios | `3000` |
| `backend` | REST API + database | Node.js, Express, MongoDB (Mongoose) | `3002` |

\* CRA auto-picks the next free port if `3000` is taken, which is why `frontend` runs on `3001` when `dashboard` is already running on `3000`.

---

## Project Structure

```
├── frontend/       # Landing page (marketing site)
├── dashboard/      # Trading dashboard (post-login app)
└── backend/        # Express + MongoDB API
```

---

## Prerequisites

- Node.js (v16 or higher recommended)
- npm
- A MongoDB connection string (local MongoDB or MongoDB Atlas)

---

## 1. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside `backend/`:

```
PORT=3002
MONGO_URL=your_mongodb_connection_string
```

Start the server:

```bash
npm start
```

The backend runs on `http://localhost:3002` (or the `PORT` you set).

### API Endpoints

| Method | Route | Description |
|---|---|---|
| GET | `/allHoldings` | Fetch all holdings |
| GET | `/allPositions` | Fetch all positions |
| POST | `/newOrder` | Place a new buy/sell order |

---

## 2. Frontend Setup (Landing Page)

```bash
cd frontend
npm install
npm start
```

Runs on `http://localhost:3000` (or `3001` if `3000` is busy).

**Routes:**

| Path | Page |
|---|---|
| `/` | Home |
| `/signup` | Signup |
| `/about` | About |
| `/product` | Product |
| `/pricing` | Pricing |
| `/support` | Support |

On successful signup, the user is redirected to the dashboard app (`http://localhost:3000` by default — update this in `src/landing_page/signup/Signup.js` when deploying).

**Assets:** Place all images referenced in the code (`logo.svg`, `homeHero.png`, `ecosystem.png`, etc.) inside `public/media/images/`.

---

## 3. Dashboard Setup

```bash
cd dashboard
npm install
npm start
```

Runs on `http://localhost:3000`.

Make sure the backend URL used inside the dashboard's Axios calls points to your running backend instance (`http://localhost:3002` locally, or your deployed backend URL in production).

---

## Running the Full Project Locally

Open three terminals:

```bash
# Terminal 1 - Backend
cd backend && npm start

# Terminal 2 - Dashboard
cd dashboard && npm start

# Terminal 3 - Frontend
cd frontend && npm start
```

---

## Deployment Notes

- Each app (`frontend`, `dashboard`, `backend`) should be deployed **separately** (e.g. frontend/dashboard on Vercel/Netlify, backend on Render/Railway).
- After deploying, update:
  - `localhost:3000` references in `frontend/src/landing_page/signup/Signup.js` → your deployed **dashboard** URL.
  - `localhost:3002` references in `dashboard` Axios calls → your deployed **backend** URL.
  - `MONGO_URL` in the backend's environment variables on your hosting provider.

---

## Tech Stack Summary

- **Frontend:** React 18, React Router v6, Bootstrap 5, Font Awesome
- **Dashboard:** React 18, MUI, Chart.js, react-chartjs-2, Axios
- **Backend:** Node.js, Express, Mongoose, MongoDB, CORS, dotenv

---

## License

This project is for educational purposes only and is not affiliated with Zerodha Broking Ltd.

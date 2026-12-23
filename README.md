# RachKart — E-commerce Fullstack Application

RachKart is a modern e-commerce starter built with React, Vite, Tailwind CSS on the frontend and Express + Prisma on the backend.

**Live demo:** [rach-kart.vercel.app](https://rach-kart.vercel.app)

## Project Structure

```
RachKart/
├── frontend/          # React + Vite + Tailwind CSS (UI)
│   ├── src/
│   ├── package.json
│   ├── vite.config.js
│   └── tailwind.config.js
└── backend/           # Express + Prisma (API)
    ├── src/
    ├── prisma/
    ├── package.json
    └── .env.example
```

## Getting Started (local)

### Frontend
```bash
cd frontend
npm install
npm run dev
```

The frontend defaults to `http://localhost:3001` in local development (adjust `VITE_API_BASE_URL` in `frontend/.env` if needed).

### Backend
```bash
cd backend
npm install
npm run dev
```

The backend defaults to `http://localhost:5001` (update `.env` as needed).

## Tech Stack

- **Frontend**: React 18, Vite, Tailwind CSS
- **Backend**: Express.js, Prisma ORM
- **Database**: SQLite (or PostgreSQL) via Prisma

## Useful Scripts

- Frontend: `npm run dev` (start dev server), `npm run build`, `npm run preview`
- Backend: `npm run dev` (nodemon), `npm start`, `npm run prisma:generate`, `npm run prisma:migrate`

## Configuration

Copy `backend/.env.example` to `backend/.env` and update values. Example values:

```
DATABASE_URL="file:./dev.db"
PORT=5001
NODE_ENV=development
JWT_SECRET=replace-with-a-long-random-string
```

For the frontend, set the API base URL in `frontend/src/config/env.js` or `frontend/.env`:

```
VITE_API_BASE_URL=http://localhost:5001
```

## Roadmap

- Wire the frontend product mock data to a Prisma-backed products table
- Add cart persistence and a checkout flow (Stripe/PayPal)
- Create product detail and category pages

## License

MIT, see [LICENSE](LICENSE).

# QuizBuzz — Full Stack Quiz Application

A complete MERN starter project for the MetaSkillGroup 75-day assignment.

## Stack
- React + Vite + Tailwind CSS
- Node.js + Express
- MongoDB Atlas + Mongoose
- JWT + bcrypt authentication
- CSV question import
- Vercel frontend / Render backend deployment

## Requirements
Node.js 18+, npm, and a MongoDB Atlas connection string (or local MongoDB).

## 1. Backend setup
```bash
cd server
cp .env.example .env
npm install
npm run seed:admin
npm run dev
```
Edit `server/.env` and set `MONGODB_URI`, `JWT_SECRET`, and admin credentials before running the seed.
Backend runs at `http://localhost:5000`.

Seeded admin credentials are read from `.env` (`ADMIN_EMAIL`, `ADMIN_PASSWORD`).

## 2. Frontend setup
Open a second terminal:
```bash
cd client
cp .env.example .env
npm install
npm run dev
```
Frontend runs at `http://localhost:5173`.

## Run backend tests
```bash
cd server
npm test
```

The question API normalizes existing MongoDB question records that use `text`/`options`, `questionText`, `question`, keyed A–D options, or `optionA`–`optionD`. Existing question documents are read as-is; no dummy questions or database reset is required.

## Included functionality
- Admin/student registration and login with hashed passwords and JWT
- Role-protected admin endpoints
- Question bank CRUD, question types, difficulty, explanations
- CSV import (headers documented in `server/sample-questions.csv`)
- Quiz creation and publication
- Student quiz list and timed attempts
- Server-side attempt timer validation, autosave answers, resume unfinished attempt
- Automatic scoring, negative marking, answer review
- Attempt history and leaderboard

## Important notes
- Never commit `.env` files. Use `.env.example` as a template.
- For production, set `CLIENT_URL`, `JWT_SECRET`, and `MONGODB_URI` in Render.
- Set `VITE_API_URL` in Vercel to your deployed backend URL plus `/api`.
- This project is a functional academic project baseline. Test with your own quiz data before submission.
- The timer is enforced by the server using `startedAt` and quiz duration; client countdown is only a display.
- Multiple-correct questions are supported in data/scoring; the UI currently renders checkbox options for this type.

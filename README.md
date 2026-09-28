# MedVision Backend

Backend API for the MedVision medical appointment platform.

## Stack

- Node.js and Express
- Prisma ORM with PostgreSQL
- JWT authentication
- Jest and Supertest
- Pusher for realtime messaging and notifications

## Features

- Authentication and email verification
- Role-based access for patients, doctors, and admins
- User profiles and profile images
- Schedules and appointments
- Realtime messages and notifications
- Laboratory management
- Request validation, rate limiting, Helmet security headers, and CORS

## Requirements

- Node.js 18+
- PostgreSQL
- npm

## Setup

```bash
git clone https://github.com/tgrilhm/Medvision-backend.git
cd Medvision-backend
npm install
```

Create `.env` and configure the database and application secrets. Keep `.env` out of version control.

Generate Prisma Client and apply migrations:

```bash
npx prisma generate
npx prisma migrate deploy
```

Start the API:

```bash
npm start
```

Development mode:

```bash
npm run dev
```

API runs on `http://localhost:5000` by default. Set `PORT` to use another port.

## Tests

Configure `.env.test`, then run:

```bash
npm test
npm run test:unit
npm run test:integration
npm run test:security
```

## Main Routes

- `/api/auth`
- `/api/users`
- `/api/schedule`
- `/api/messages`
- `/api/notifications`
- `/api/appointments`
- `/api/admin`
- `/api/labs`

Security controls and known limitations are documented in [SECURITY.md](SECURITY.md).

# Scheduler

A shift-scheduling app for a workplace (a "facility"). Workers send in the shifts they can work, an admin builds the weekly schedule from those choices, and workers can ask each other to swap shifts.

Status: a learning project from 2023-2024. It is no longer developed. At the last commit, `npm run build` in the back end stops on two TypeScript errors (`src/schedule/schedule.service.ts` and `src/shift/shift.services.ts`).

## Features

- Sign up and log in with email and password; JWT login tokens; admin and user roles.
- Admin sets up a facility: schedule template (days, shift times), shift types and the roles each shift needs.
- Workers fill in their preferences for the next schedule.
- The back end generates a schedule from the submitted preferences; the admin can edit it, replace a worker on a shift, and publish it.
- Shift-swap requests between workers, delivered live over WebSockets (Socket.IO).
- Per-worker shift statistics.

## Stack

- Back end: NestJS 9, TypeScript, Prisma 4, PostgreSQL 13 (Docker), Passport JWT, Socket.IO.
- Front end: React Native with Expo 49, TypeScript, React Navigation, React Native Paper, Axios.

## Folder layout

```
back/scedualer/          NestJS API
  src/auth               sign-up, sign-in, JWT guards, WebSocket auth
  src/schedule           schedule templates and schedule generation
  src/shift              shifts
  src/user               users and admin user management
  src/user-request       shift-swap requests
  src/user-statistics    per-user shift statistics
  src/events             Socket.IO gateway
  prisma/                schema, migrations, ERD
  docker-compose.yml     dev and test PostgreSQL databases
frontend/                Expo (React Native) app
  Screens/               login, sign-up, dashboard, admin panel, requests, settings
  app/context/           auth state and API address
  utils/Socket.ts        Socket.IO client
```

## Run it locally

You need Node.js, npm and Docker.

### Back end

```sh
cd back/scedualer
npm install
cp .env.example .env              # then set the database password and a JWT secret
npm run db:dev:up                 # start PostgreSQL in Docker on port 5434
npx prisma migrate dev            # create the tables
npm run start:dev                 # API on http://localhost:3000
```

The database password in `.env` must match `POSTGRES_PASSWORD` in `docker-compose.yml`.

### Front end

```sh
cd frontend
npm install
npm start                         # Expo dev server; press w for web, a for Android, i for iOS
```

The app calls the API at `http://127.0.0.1:3000/` (set in `frontend/app/context/AuthContext.tsx`) and the WebSocket at `http://localhost:3000/events` (`frontend/utils/Socket.ts`). On a phone, change these to your computer's address and add it to the CORS list in `back/scedualer/src/main.ts`.

## Tests

The back end has end-to-end tests in `back/scedualer/test` that use a separate database:

```sh
cd back/scedualer
cp .env.test.example .env.test
npm run test:e2e                  # first recreates the test database (port 5435), then runs jest in watch mode
```

The test-database restart script uses the Windows `timeout` command, so on macOS or Linux it may need `sleep` instead.

## License

No license has been chosen yet.

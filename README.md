# Utsho Coaching Management System

A mobile-first app for running a coaching centre. Admins, teachers and students sign in with their own ID and see a dashboard for their role. It runs in the browser and as an Android app.

## Features

| Role | What they can do |
| --- | --- |
| **Admin** | Manage students and teachers, create login accounts, build class schedules, and post, edit and pin notices |
| **Teacher** | See their own class schedule and read notices |
| **Student** | See the schedule for their class and read notices |

The Attendance and Study Resources screens are designed but not connected to the backend yet.

## Built with

- **Client:** React 19, Vite, Tailwind CSS 4, React Router and Axios
- **Android:** Capacitor 8
- **Backend:** Node.js, Express 5, MongoDB with Mongoose, JWT sign-in and bcrypt password hashing

## Project structure

```text
utsho-app/
├── utsho-backend/     # Express API
│   ├── middleware/    # Sign-in and role checks
│   ├── models/        # Mongoose models
│   ├── routes/        # API routes
│   └── server.js
└── utsho-client/      # React app
    ├── android/       # Capacitor Android project
    └── src/
```

## Getting started

You need Node.js, npm and a MongoDB database.

### 1. Start the backend

```bash
git clone https://github.com/SarafatAlamIrfan/utsho-app.git
cd utsho-app/utsho-backend
npm install
```

Create a `.env` file in `utsho-backend`:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=a_long_random_string
PORT=5000
```

Then run:

```bash
npm run dev
```

New accounts can only be created by an admin, so add the first admin user directly in the database, with a bcrypt-hashed password.

### 2. Start the client

In a second terminal:

```bash
cd utsho-app/utsho-client
npm install
npm run dev
```

The client calls the hosted API at `https://utsho-app.onrender.com`. To use your local backend, change that address in `src/pages/`.

### 3. Build the Android app

```bash
npm run build
npx cap sync android
npx cap open android
```

## API

All routes except sign-in need an `Authorization: Bearer <token>` header.

| Route | Purpose |
| --- | --- |
| `POST /api/auth/login` | Sign in |
| `POST /api/auth/create-user` | Create an account (admin) |
| `GET /api/auth/me` | Current user |
| `/api/students` | Student records |
| `/api/teachers` | Teacher records |
| `/api/schedule` | Class schedules, filtered by role |
| `/api/notices` | Notices |
| `GET /api/stats` | Totals for the dashboard |

Only admins can create, change or delete records.

## Author

**Md. Sarafat Alam Mozumder** · [@SarafatAlamIrfan](https://github.com/SarafatAlamIrfan)

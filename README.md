# Hospital Appointment System (MERN)

A working prototype of a hospital appointment booking system.

- **Backend:** Node.js + Express + MongoDB (Mongoose) + JWT auth
- **Frontend:** React (Vite) + React Router + Axios

## Features implemented

| Feature | Endpoint |
|---|---|
| Register patient/doctor | `POST /api/auth/register` |
| Login (JWT) | `POST /api/auth/login` |
| Get current user | `GET /api/auth/me` |
| List doctors | `GET /api/users/doctors` |
| List patients | `GET /api/users/patients` |
| Book appointment | `POST /api/appointments` |
| Get my appointments | `GET /api/appointments` |
| Cancel appointment | `DELETE /api/appointments/:id` |

Passwords are hashed with bcrypt. Routes are protected with JWT middleware.
A patient can only book/cancel their own appointments; a doctor sees
appointments booked with them and can cancel too. Double-booking the same
doctor/date/time slot is blocked server-side.

## Project structure

```
has/
├── backend/
│   ├── config/db.js
│   ├── controllers/        # authController, userController, appointmentController
│   ├── middleware/auth.js  # JWT verify + role guard
│   ├── models/              # User, Appointment
│   ├── routes/
│   ├── server.js
│   └── .env.example
└── frontend/
    ├── src/
    │   ├── api/axios.js     # axios instance, auto-attaches JWT
    │   ├── context/AuthContext.jsx
    │   ├── components/      # Navbar, PrivateRoute
    │   ├── pages/            # Login, Register, Doctors, BookAppointment, Appointments
    │   └── App.jsx
    └── .env.example
```

## 1. Prerequisites

- Node.js 18+
- A MongoDB instance — either:
  - Local: install MongoDB Community Server and run `mongod`, or
  - Free cloud one: [MongoDB Atlas](https://www.mongodb.com/atlas) (get a connection string)

## 2. Run the backend

```bash
cd backend
npm install
cp .env.example .env
# edit .env: set MONGO_URI (and change JWT_SECRET to something random)
npm run dev        # starts on http://localhost:5000 (uses nodemon)
# or: npm start
```

Sanity check: open `http://localhost:5000/api/health` — should return `{"status":"ok",...}`.

## 3. Run the frontend

In a second terminal:

```bash
cd frontend
npm install
cp .env.example .env
# .env already points to http://localhost:5000/api — adjust if your backend runs elsewhere
npm run dev         # starts on http://localhost:5173
```

Open `http://localhost:5173` in your browser.

## 4. Try it out

1. Register a **doctor** account (e.g. username `dr_lee`, role Doctor, specialization "Cardiology").
2. Log out, register a **patient** account (e.g. username `patient1`, role Patient).
3. As the patient, go to **Doctors**, click **Book Appointment** on Dr. Lee, pick a date/time, submit.
4. Go to **My Appointments** — you'll see it listed as `booked`. Click **Cancel** to cancel it.
5. Log in as `dr_lee` — their **My Appointments** page shows the same appointment from the doctor's side.

Everything is stored in MongoDB in real time — refreshing or reopening the app reflects the current DB state, and two browser tabs (patient + doctor) will both see appointment changes on refresh.

## Quick API test with curl

```bash
# Register a doctor
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Dr Lee","username":"drlee","email":"drlee@example.com","password":"secret123","role":"doctor","specialization":"Cardiology"}'

# Login
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"drlee","password":"secret123"}'
# -> copy the "token" from the response

# List doctors (needs a valid token from any registered user)
curl http://localhost:5000/api/users/doctors -H "Authorization: Bearer <TOKEN>"
```

## What I'd extend next

1. **Appointment slots & availability** — right now any date/time can be picked; a real system would let doctors define working hours and available slots, and gray out taken ones in the UI.
2. **Email/SMS reminders** — hook appointment creation into a notification service (e.g. Nodemailer/Twilio) to confirm bookings and send reminders.
3. **Admin role** — an admin who can manage/verify doctor accounts, view all appointments across the hospital, and deactivate users.
4. **Pagination & search** — `getDoctors`/`getPatients`/`getAppointments` should support pagination, search by name/specialization, and date-range filters as data grows.
5. **Validation & error handling** — add a schema validator (e.g. Zod/Joi) on both client and server instead of relying on basic required-field checks.
6. **Refresh tokens** — current JWT is long-lived (7d) with no refresh/rotation; add refresh tokens + shorter access-token expiry for better security.
7. **Tests** — no automated tests yet; add Jest + Supertest for the API and React Testing Library for the frontend.
8. **Deployment config** — containerize with Docker Compose (Mongo + backend + frontend) for one-command startup.

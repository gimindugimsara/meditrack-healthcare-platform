# MediTrack

MediTrack is a full-stack hospital appointment management application. Patients can find doctors and manage appointments, doctors can review their schedules, and administrators can manage hospital records.


## Features

- **Authentication and roles:** Register and sign in with JWT-based authentication. The application has patient, doctor, and administrator roles.
- **Patient portal:** Browse doctors and departments, book appointments, and view or cancel appointments.
- **Doctor portal:** View a doctor profile and assigned appointments, update appointment statuses, and review patients associated with visits.
- **Admin portal:** View dashboard statistics and manage doctors, patients, appointments, and departments.
- **Responsive interface:** React single-page app with role-specific dashboards and Tailwind CSS styling.

## Technology

| Area | Stack |
| --- | --- |
| Frontend | React 18, Vite, React Router, Axios, Tailwind CSS |
| Backend | Java 17, Spring Boot 3, Spring Security, Spring Data MongoDB |
| Authentication | JSON Web Tokens (JWT) |
| Database | MongoDB |

## Project layout

```text
.
├── backend/   Spring Boot API and MongoDB integration
├── frontend/  React and Vite application
└── README.md
```

## Requirements

- Java 17 or newer
- Maven 3.6 or newer
- Node.js 18 or newer and npm
- MongoDB running locally, or a MongoDB connection URI

Check that the tools are available:

```bash
java -version
mvn -version
node --version
npm --version
```

## Run locally

### 1. Start MongoDB

Start a local MongoDB server, or have a MongoDB connection URI ready. The default backend configuration connects to:

```text
mongodb://localhost:27017/meditrack
```

### 2. Configure and start the backend

The backend reads `MONGODB_URI`, `JWT_SECRET`, and `CORS_ORIGINS` from the process environment. Defaults are provided in `backend/src/main/resources/application.yml` for local development.

To use the example environment values, copy `backend/.env.example` to a local environment file for reference and export the values in the shell that starts Maven. Spring Boot does **not** load `.env` files automatically.

PowerShell:

```powershell
$env:MONGODB_URI = "mongodb://localhost:27017/meditrack"
$env:JWT_SECRET = "replace-this-with-a-long-random-secret-of-at-least-32-characters"
$env:CORS_ORIGINS = "http://localhost:5173"
cd backend
mvn spring-boot:run
```

macOS/Linux:

```bash
export MONGODB_URI="mongodb://localhost:27017/meditrack"
export JWT_SECRET="replace-this-with-a-long-random-secret-of-at-least-32-characters"
export CORS_ORIGINS="http://localhost:5173"
cd backend
mvn spring-boot:run
```

The API starts at `http://localhost:8080`. Keep the backend running in this terminal.

### 3. Install and start the frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. Vite proxies `/api` requests to `http://localhost:8080`, so the frontend `.env` file is optional for local development. To use a different API base URL, set `VITE_API_URL` in `frontend/.env` (for example, `VITE_API_URL=http://localhost:8080/api`) and restart Vite.

On Windows PowerShell, use `Copy-Item .env.example .env` if you choose to create a frontend environment file. On macOS/Linux, use `cp .env.example .env`.

## Demo accounts

On first startup, the backend seeds sample departments, doctors, patients, and appointments **only when the database has no users**. If your database already contains users, the demo data is not added.

| Role | Email | Password |
| --- | --- | --- |
| Admin | `admin@meditrack.com` | `admin123` |
| Doctor | `dr.sharma@meditrack.com` | `doctor123` |
| Patient | `john.doe@email.com` | `patient123` |

These are public demo credentials. Use them only with a disposable local development database.

## API overview

Base URL: `http://localhost:8080/api`

Authenticated endpoints use the JWT returned by login or registration:

```http
Authorization: Bearer <token>
```

| Method | Endpoint | Access |
| --- | --- | --- |
| `POST` | `/auth/register` | Public; patient or doctor registration |
| `POST` | `/auth/login` | Public |
| `GET` | `/departments`, `/departments/{id}` | Public |
| `POST`, `PUT`, `DELETE` | `/departments` and `/departments/{id}` | Admin |
| `GET` | `/doctors`, `/doctors/{id}` | Public |
| `GET` | `/doctor/profile`, `/doctor/appointments` | Doctor or admin |
| `PATCH` | `/doctor/appointments/{id}/status` | Doctor or admin |
| `GET` | `/patient/profile`, `/patient/appointments` | Patient or admin |
| `POST` | `/patient/appointments` | Patient or admin |
| `PATCH` | `/patient/appointments/{id}/cancel` | Patient or admin |
| `GET` | `/admin/dashboard`, `/admin/doctors`, `/admin/patients`, `/admin/appointments` | Admin |
| `PUT`, `DELETE` | `/admin/doctors/{id}`, `/admin/patients/{id}` | Admin |
| `PATCH` | `/admin/users/{id}/toggle-active` | Admin |
| `GET` | `/appointments`, `/appointments/{id}` | Authenticated user |

The public doctor listing supports optional `departmentId` and `search` query parameters, for example:

```text
GET /api/doctors?departmentId=<department-id>
GET /api/doctors?search=sharma
```

## Build and test

Build the frontend production bundle:

```bash
cd frontend
npm run build
```

Run the backend Maven test lifecycle:

```bash
cd backend
mvn test
```

## Configuration reference

| Variable | Used by | Purpose |
| --- | --- | --- |
| `MONGODB_URI` | Backend | MongoDB connection URI; defaults to the local `meditrack` database |
| `JWT_SECRET` | Backend | Secret used to sign JWTs; set a unique, strong value outside local development |
| `CORS_ORIGINS` | Backend | Comma-separated allowed browser origins; defaults to `http://localhost:5173` |
| `VITE_API_URL` | Frontend | API base URL; defaults to `/api` and uses the Vite development proxy |

Local examples are provided in `backend/.env.example` and `frontend/.env.example`. Do not commit real credentials, production secrets, or populated environment files.

## Security and privacy

- Replace the development JWT secret with a strong, unique secret before any deployment.
- Change or remove the seeded demo credentials and sample data before exposing an instance to other users.
- Restrict CORS origins and database access to the environments that need them.
- Do not store real patient, medical, or other sensitive data in this development project.

## License

No license is currently specified. Contact the repository owner before redistributing or reusing this project.


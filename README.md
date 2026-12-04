# Diagnostic Laboratory System

Independent MERN application with JWT authentication, rotating refresh tokens, role-based authorization, Mongoose models, REST CRUD, search/filter/pagination, notifications, tests, seed data and CI.

## Roles
- Admin
- Lab Technician
- Receptionist
- Patient

## Models
User, Notification, RefreshToken, Patient, Test, TestOrder, Sample, Result, Report, Payment.

## Start
Copy `server/.env.example` to `server/.env`, run `npm install` in server and client, then `npm run dev` in both.

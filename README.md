# Project Management API

A Node.js/Express backend built while completing **Node.js - Beginner to Advance with Projects** (Udemy, by Hitesh Choudhary & Piyush Garg). Focused on production-style backend patterns rather than a toy CRUD demo.

## Features

- **Authentication & Authorization**
  - Register / login with hashed passwords (bcrypt)
  - JWT access tokens + refresh token rotation
  - Email verification flow (Mailgen + Nodemailer)
  - Forgot password / reset password with hashed, expiring tokens
  - Auth middleware protecting private routes (`/me`, `/logout`, `/changepassword`)
- **Validation**
  - Request validation via `express-validator`, wired through a shared validation middleware
- **Error & response handling**
  - Centralized `asyncHandler` wrapper to avoid repetitive try/catch
  - Custom `ApiError` and `ApiResponse` classes for consistent API responses
  - Global error-handling middleware
- **Containerization**
  - Multi-stage-ready `Dockerfile` running as a non-root user (`nodejsuser`)
  - Configurable port exposure for local/dev use

## Tech Stack

Node.js · Express 5 · MongoDB / Mongoose · JWT · bcrypt · express-validator · Mailgen · Nodemailer · Docker

## API Overview

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/auth/register` | Register a new user, sends verification email |
| POST | `/api/v1/auth/login` | Login, issues access + refresh tokens |
| GET | `/api/v1/auth/verify-email/:verificationToken` | Verify email via token |
| POST | `/api/v1/auth/resendEmailVerification` | Resend verification email |
| POST | `/api/v1/auth/refreshAccessToken` | Rotate access token using refresh token |
| POST | `/api/v1/auth/forgotPassword` | Trigger password reset email |
| GET/PATCH | `/api/v1/auth/reset-password/:unHashedToken` | Validate token / reset password |
| GET | `/api/v1/auth/me` | Get current user (auth required) |
| POST | `/api/v1/auth/logout` | Logout (auth required) |
| POST | `/api/v1/auth/changepassword` | Change password (auth required) |
| GET | `/api/v1/healthcheck` | Service healthcheck |

## Running Locally

```bash
npm install
npm run dev        # nodemon, auto-reload
```

## Running with Docker

```bash
docker build -t project_management .
docker run -it -p 8000:3000 --env-file .env project_management
```

## Environment Variables

Create a `.env` file with values for MongoDB connection string, JWT secrets, mail service credentials, and `CORSORIGIN`.

## What This Project Demonstrates

Built as the capstone project for the course, this covers full-cycle backend development: request validation, secure auth flows with token rotation, transactional email, centralized error handling, and containerized deployment — the core patterns behind most production Node.js APIs.

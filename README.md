# Task Management Backend API

A backend API for daily task management built with Node.js, Express.js, MongoDB, and Mongoose.

This project focuses on authentication, task workflow rules, business rule enforcement, async error handling, and reliable backend API structure.

---

## Tech Stack

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT
- bcrypt
- dotenv

---

## Features

### Authentication

- User registration
- User login
- JWT access token generation
- Refresh token flow
- Logout with refresh token invalidation
- Password hashing using bcrypt
- Protected routes using auth middleware

### Task Management

- Create daily tasks
- Primary and secondary task types
- Task status tracking
- Estimated time and actual time tracking
- Task history
- Rename task
- Delete secondary tasks
- Single active task handling

### Backend Engineering Concepts

- Centralized error handling
- Async handler wrapper for Express controllers
- Controller-level validation
- Database constraint strategy for duplicate prevention
- MongoDB indexing for frequently queried fields
- Race condition prevention for primary task creation

---

## Business Rules

- A user can create only one primary task per day.
- Secondary tasks require a primary task to exist first.
- Secondary task limits depend on primary task progress.
- Only one task should be active at a time.
- Completed tasks cannot be renamed.
- Users can only access their own tasks.

---

## Authentication Flow

1. User registers with name, email, and password.
2. Password is hashed using bcrypt before saving.
3. User logs in with email and password.
4. Server verifies password and generates an access token and refresh token.
5. Refresh token is stored in the database.
6. Protected routes verify the access token using auth middleware.
7. If the access token expires, the refresh token can be used to generate a new access token.
8. On logout, the refresh token is removed from the database.

---

## API Endpoints

### Auth Routes

```txt
POST /api/auth/register
POST /api/auth/login
POST /api/auth/logout
POST /api/auth/refresh-token

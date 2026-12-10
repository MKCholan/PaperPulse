# PaperPulse (Sales Dashboard)

A React and Supabase web application for managing sales deals, user roles, and authenticated dashboard access.

## Features

- **Authentication & Route Protection:** Sign up, sign in, and sign out flows backed by Supabase Auth, paired with protected routes and session state via React Context (`AuthContext`).
- **Role-Based Display:** Identifies the active user from `users` / profile data and maps account types (`rep` → `Sales Rep`, `admin` → `Admin`) in the header.
- **Sales Deal Management:** Create and view sales deals linked to user profiles (`user_id`), with Row Level Security (RLS) and database triggers enforcing data integrity.

## Tech Stack

- **Frontend:** React, React Router, Vite
- **Backend & Auth:** Supabase (Auth, Postgres, Row Level Security)
- **Linting:** ESLint

## Project Structure

```text
src/
├── components/
│   ├── Form.jsx
│   ├── Header.jsx
│   ├── ProtectedRoute.jsx
│   ├── Signin.jsx
│   └── Signup.jsx
├── context/
│   └── AuthContext.jsx
├── routes/
│   ├── Dashboard.jsx
│   └── RootRedirect.jsx
├── index.css
├── main.jsx
├── router.jsx
└── supabase-client.js

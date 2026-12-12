# Auth Login & Protect API

A secure authentication and route-protection REST API built with **Node.js**, **Express**, and **Supabase Auth**. This project implements user registration, login, and logout flows, verifies Supabase-issued JSON Web Tokens (JWT) via reusable authentication middleware, protects private endpoints, and provides interactive API documentation with Bearer token support via Swagger UI.

## Features

- **User Authentication:** Sign up, log in, and log out powered by Supabase Auth (`@supabase/supabase-js`).
- **JWT Verification:** Validates incoming `Authorization: Bearer <token>` headers against Supabase (`supabase.auth.getUser(token)`).
- **Reusable Auth Middleware:** Centralizes token extraction and verification (`requireAuth`) across protected routes.
- **Interactive API Docs:** OpenAPI 3.0 specification served via `swagger-ui-express` at `/docs` with built-in JWT Bearer authorization.

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express
- **Identity Provider / Auth:** Supabase Auth (`@supabase/supabase-js`)
- **Documentation:** Swagger UI (`swagger-ui-express`)
- **Environment Config:** `dotenv`

## Setup & Environment Variables

1. Clone the repository and install dependencies:
   ```bash
 git clone https://github.com/serenaysl/auth-login-protect.git
cd auth-login-protect
npm install
![Swagger UI](swagger-ui.png) 

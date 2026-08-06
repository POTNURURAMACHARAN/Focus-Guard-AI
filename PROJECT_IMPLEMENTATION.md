# FocusGuard AI — Project Implementation Document

## 1. Project Overview

**FocusGuard AI** is a full-stack productivity application that helps users stay focused and productive. It combines a beautiful, animated **Next.js** frontend with a **FastAPI** (Python) backend that handles real user authentication, JWT token issuance, and protected dashboard data.

The project is split into two main parts:

| Part | Technology | Folder | Purpose |
|------|-----------|--------|---------|
| Frontend | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, Framer Motion | `src/` | UI, pages, components, validation, API route placeholders |
| Backend | FastAPI, SQLModel, SQLite, python-jose | `backend/` | Real authentication, JWT tokens, database, protected endpoints |

A standalone static prototype also exists in `auth-app/` (plain HTML/CSS/JS) that mirrors the design.

---

## 2. Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        BROWSER (Client)                      │
│                                                              │
│   / landing page  →  /auth page  →  /confirmation            │
│   /dashboard (protected, requires JWT)                       │
│                                                              │
│   Next.js fetches the FastAPI backend over HTTP              │
└───────────────┬──────────────────────────────┬───────────────┘
                │  fetch() http://localhost:8000 │
                ▼                              ▼
┌──────────────────────────┐      ┌──────────────────────────┐
│  Next.js API Routes      │      │   FastAPI Backend        │
│  /api/auth/signin        │      │   /register              │
│  /api/auth/signup        │      │   /login                 │
│  /api/auth/logout        │      │   /dashboard             │
│  (placeholder/demo)      │      │   /logout, /healthz      │
└──────────────────────────┘      └────────────┬─────────────┘
                                               │
                                               ▼
                                   ┌──────────────────────────┐
                                   │   Database (SQLModel)     │
                                   │   SQLite → dev.db         │
                                   │   Tables: User,          │
                                   │   FocusSession,           │
                                   │   DeviceUsage             │
                                   └──────────────────────────┘
```

**Key flow:**
1. User opens the landing page or visits `/`.
2. User signs in or signs up through the `AuthPage` component.
3. The frontend posts credentials to the FastAPI backend (`/login` or `/register`).
4. The backend validates, hashes/verifies the password, issues a **JWT**, and returns user info + token.
5. The frontend stores the token in `localStorage` and redirects to `/dashboard`.
6. The dashboard calls `/dashboard` with `Authorization: Bearer <token>` to fetch focus-session and device-usage data.

---

## 3. What Has Been Implemented

### 3.1 Frontend Pages

| Route | File | Description |
|-------|------|-------------|
| `/` | `src/app/page.tsx` | Renders the `AuthPage` (sign in / sign up) |
| — | `src/app/landing/page.tsx` | Marketing landing page with hero, features, benefits, pricing, footer |
| `/confirmation` | `src/app/confirmation/page.tsx` | Post-signup success page with animated checkmark and "what's next" steps |
| `/dashboard` | `src/app/dashboard/page.tsx` | Protected dashboard: stats grid, focus timer (Pomodoro), quick actions, recent activity, device usage |
| `/dashboard` layout | `src/app/dashboard/layout.tsx` | Sidebar navigation, top navbar, profile dropdown, auth guard, logout |

### 3.2 Frontend Components (`src/components/`)

| Component | Purpose |
|-----------|---------|
| `AuthPage.tsx` | Main auth component: mode toggle (sign in/sign up), form state, validation, toast notifications, API calls to FastAPI |
| `TextInput.tsx` | Reusable input field with icons, error/success states, password visibility toggle, helper text |
| `Button.tsx` | Reusable button with variants (primary, secondary, outline, social), sizes, loading states, animations |
| `PasswordStrengthMeter.tsx` | Real-time password strength indicator with animated progress bars |
| `SocialAuthButtons.tsx` | Google, GitHub, and Apple social buttons (OAuth flow is a TODO) |
| `Toast.tsx` | Toast notification system with success/error/warning/info types and auto-dismiss |
| `AnimatedBackground.tsx` | Animated gradient orbs + subtle grid background pattern |
| `index.ts` | Central barrel export for all components |

### 3.3 Validation (`src/lib/validation.ts`)

Client-side validation utilities:
- `validateEmail` — required + format check
- `validatePassword` — min 8 chars, lowercase, uppercase, numbers
- `validateConfirmPassword` — must match password
- `validateFullName` — required, 2–50 characters
- `validateUsername` — required, 3–20 chars, alphanumeric with `_` and `-`

### 3.4 Next.js API Routes (`src/app/api/auth/`)

These are **demo/placeholder** handlers that mirror the real backend:
- `POST /api/auth/signin` — validates credentials, returns user + token (uses Base64 demo hashing)
- `POST /api/auth/signup` — validates fields, creates user, returns user + token
- `POST /api/auth/logout` — clears the auth cookie

> Note: The `AuthPage` currently calls the **FastAPI backend directly** (`http://localhost:8000`), not these Next.js routes. These routes serve as a reference/alernative implementation.

### 3.5 Backend (`backend/`)

| File | Purpose |
|------|---------|
| `main.py` | FastAPI app, CORS config, all endpoints |
| `auth.py` | PBKDF2 password hashing + JWT creation/verification (python-jose) |
| `database.py` | SQLModel engine + table creation (SQLite default, Postgres optional) |
| `models.py` | ORM models: `User`, `FocusSession`, `DeviceUsage` |

**Backend Endpoints:**

| Method | Route | Description |
|--------|-------|-------------|
| POST | `/register` | Create a new user (validates password length, confirm match, duplicate email) |
| POST | `/login` | Verify credentials, return JWT + user info |
| GET | `/dashboard` | Protected; returns focus sessions + device usage (with mock fallback data) |
| POST | `/logout` | Stateless JWT convenience endpoint |
| GET | `/healthz` | Health check returning `{"status":"ok"}` |

**Security implemented:**
- **PBKDF2 password hashing** with per-user random salt (100,000 iterations, SHA-256)
- **JWT tokens** with expiration (7 days) signed via HS256
- **Bearer token** auth dependency for protected routes
- **HTTP-only cookies** in the Next.js demo routes
- **CORS** restricted to `localhost:3000`

---

## 4. Steps Followed (Build Process)

1. **Project scaffolding** — Initialized a Next.js 14 app with TypeScript, Tailwind CSS, and Framer Motion.
2. **Design system** — Defined dark theme colors (indigo/violet) and global styles in `globals.css` and `tailwind.config.ts`.
3. **Reusable components** — Built `TextInput`, `Button`, `PasswordStrengthMeter`, `Toast`, `SocialAuthButtons`, and `AnimatedBackground`.
4. **Auth page** — Built `AuthPage` with sign in/sign up toggle, real-time validation, remember-me, forgot-password, and toast feedback.
5. **Validation utilities** — Centralized validation logic in `src/lib/validation.ts`.
6. **Demo API routes** — Added Next.js `/api/auth/signin`, `/signup`, `/logout` handlers.
7. **Backend setup** — Created the FastAPI backend with SQLModel models, SQLite database, PBKDF2 hashing, and JWT auth.
8. **Backend endpoints** — Implemented `/register`, `/login`, `/dashboard`, `/logout`, `/healthz`.
9. **Frontend integration** — Updated `AuthPage` to call the real FastAPI endpoints and store the JWT in `localStorage`.
10. **Dashboard** — Built the protected dashboard with a Pomodoro focus timer, stats, activity feed, and API-driven data.
11. **Confirmation page** — Added post-signup success/email-verification prompt page.
12. **Landing page** — Added a marketing landing page linking to the auth flow.
13. **Documentation** — Authored multiple docs (README, API_INTEGRATION, DATABASE_SCHEMAS, TESTING_API, ARCHITECTURE, etc.).

---

## 5. How the Frontend Connects to the Backend

The `AuthPage` reads a configurable backend URL:

```typescript
const BACKEND = process.env.NEXT_PUBLIC_BACKEND_URL || 'http://localhost:8000'
```

- **Sign in** → `POST {BACKEND}/login` with `{ email, password }`
- **Sign up** → `POST {BACKEND}/register` with `{ fullName, email, password, confirmPassword }`
- **Dashboard** → `GET {BACKEND}/dashboard` with `Authorization: Bearer <token>`
- **Logout** → `POST {BACKEND}/logout`

The token is stored in `localStorage` under `authToken`, and user info under `userName` / `userEmail`. The dashboard layout checks for the token and redirects to `/` if missing.

---

## 6. How to Run the Project

### Prerequisites
- Node.js 18+ and npm
- Python 3.9+ and pip

### Frontend (Next.js)
```bash
npm install
npm run dev
# Open http://localhost:3000
```

### Backend (FastAPI)
```bash
python -m pip install -r backend/requirements.txt
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000 --reload
```

### Health check
```bash
curl http://127.0.0.1:8000/healthz
# -> {"status":"ok"}
```

> Run the backend first, then the frontend, so the auth and dashboard calls succeed.

### ⚠️ Important: "Network error" on Login

If you see **"Network error. Please check your connection."** after entering credentials, it means the **FastAPI backend is not running**. The frontend posts to `http://localhost:8000`, so:

1. **Start the FastAPI backend** (it must be running before logging in):
   ```bash
   python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000 --reload
   ```
2. **Verify it's up**:
   ```bash
   curl http://127.0.0.1:8000/healthz
   # -> {"status":"ok"}
   ```
3. Now log in via http://localhost:3000 — a successful sign-in redirects to **/dashboard**.

**Verified end-to-end flow:**
- `POST /register` → returns user + JWT token ✅
- `POST /login` → returns user + JWT token ✅
- `GET /dashboard` (Bearer token) → returns user, focus sessions, device usage ✅

---

## 7. Security Status

### ✅ Implemented
- PBKDF2 password hashing (real, salted)
- JWT tokens with 7-day expiration
- Bearer-token protected routes
- Server-side validation
- CORS restrictional (localhost:3000)
- HTTP-only cookies (in demo Next.js routes)

### ⚠️ Demo / Needs Upgrade
- Next.js demo routes use Base64 hashing (not for production)
- No rate limiting
- No email verification (page exists but no email service)
- No HTTPS enforcement in dev
- Social OAuth is a TODO (buttons only)

### 🔒 Recommended for Production
- Add bcrypt/argon2 (though PBKDF2 is already solid)
- Add rate limiting (e.g., slowapi)
- Complete email verification flow
- Password reset endpoints
- 2FA/MFA
- Move to PostgreSQL (already supported via `DATABASE_URL`)
- Use proper secret management (env vars / secrets manager)

---

## 8. Next Steps

1. Wire up email verification (currently UI-only).
2. Implement OAuth flows for Google/GitHub/Apple.
3. Add password reset (`/forgot-password`, `/reset-password`).
4. Add rate limiting on auth endpoints.
5. Expand dashboard analytics charts.
6. Deploy frontend (Vercel) and backend (Railway/Heroku), configure CORS origins and env vars.
7. Add automated tests (unit + integration).

---

*This document summarizes everything implemented in the FocusGuard AI project and the steps taken to build it.*

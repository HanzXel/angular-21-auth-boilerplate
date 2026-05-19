# Angular 21 Auth Boilerplate

A full-featured Angular authentication frontend with JWT, refresh tokens, email verification, role-based access control, and an admin panel.

## Live URLs
- **Frontend:** https://your-frontend.onrender.com
- **Backend API:** https://your-backend.onrender.com
- **Swagger Docs:** https://your-backend.onrender.com/api-docs

> Update the URLs above after deployment.

## Features
- User registration with email verification
- Login / Logout with JWT + HttpOnly refresh token cookie
- Auto token refresh before expiry
- Forgot password & reset password flow
- Role-based access control (Admin & User)
- Admin panel for managing all accounts
- Profile management
- Styled with Bootstrap 5
- Fake backend for local testing (Stage A)

## Local Setup

### Prerequisites
- Node.js 18+
- Angular CLI (`npm install -g @angular/cli`)

### Install & Run
```bash
npm install
ng serve
```

App runs at `http://localhost:4200`

## Testing Stages

### Stage A — Fake Backend (local, no server needed)
1. Open `src/app/app.module.ts`
2. Uncomment the fake backend import and `fakeBackendProvider`
3. Run `ng serve`
4. Register → check the on-screen "email" alert → click the verification link → login

### Stage B — Live Backend (production)
1. Ensure `src/app/app.module.ts` has fake backend **commented out**
2. Ensure `src/environments/environment.prod.ts` has your real backend URL
3. Build: `npm ci && npm run build`
4. Deploy the `dist/angular-15-example` folder to Render as a Static Site

## Render Deployment (Frontend)

| Setting | Value |
|---|---|
| Build Command | `npm ci && npm run build` |
| Publish Directory | `dist/angular-15-example` |
| SPA Rewrite Rule Source | `/*` |
| SPA Rewrite Rule Destination | `/index.html` |
| SPA Rewrite Rule Action | **Rewrite** (NOT Redirect) |

## Setup Instructions

1. Clone the repo
2. Run `npm install`
3. For local testing with fake backend: uncomment `fakeBackendProvider` in `app.module.ts`
4. For production: update `environment.prod.ts` with your backend URL, keep fake backend commented out
5. Deploy backend (LAB6) first, then update the `apiUrl` in `environment.prod.ts` before building

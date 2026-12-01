# GoBarber (web)

Web front-end for GoBarber, a barbershop scheduling app, built as a study project during the Rocketseat GoStack bootcamp.

## About

GoBarber lets barbers (service providers) sign in and see their appointments for a chosen day. This repository contains only the **web client** for providers; it talks to a separate GoBarber REST API (not included here) at the URL set in `REACT_APP_API_URL`.

## Status

**Study project (complete).** Every screen of the bootcamp's web app is implemented and wired to the API (`src/routes/index.tsx`), with unit tests for sign-in, the input component and the auth hook. Last activity: November 2020.

Implemented ✅
- Sign in / sign out with JWT stored in `localStorage` (`src/hooks/auth.tsx`, `src/pages/SignIn`)
- Sign up (`POST /users`, `src/pages/SignUp`)
- Forgot password and reset password (`POST /password/forgot`, `POST /password/reset`)
- Private routes guard (`src/routes/Route.tsx`)
- Dashboard with calendar, next appointment, morning/afternoon appointments for the selected day (`GET /appointments/me`, `src/pages/Dashboard`)
- Profile editing and avatar upload (`PUT /profile`, `PATCH /users/avatar`)
- Toast notifications and form validation with Yup
- Tests: `src/__tests__/` (Jest + Testing Library)

Limitations 🚧
- Requires the GoBarber back-end API running separately; it is not part of this repo.
- Dependencies are from 2020 (react-scripts 3.4, TypeScript 3.7) and may need an older Node.js version to install and run.

## Tech stack

React 16, TypeScript, React Router 5, styled-components, Unform + Yup, Axios, date-fns, react-day-picker, react-spring, Jest + Testing Library.

## Getting started

Prerequisites: Node.js (an older LTS such as 12/14 is recommended for react-scripts 3), Yarn or npm, and a running GoBarber API.

```bash
git clone https://github.com/geovane-gc/GoBarber.git
cd GoBarber
yarn            # or: npm install
cp .env.example .env
```

Environment variables (`.env.example`):

| Variable | Example | Description |
|---|---|---|
| `REACT_APP_API_URL` | `http://localhost:3333` | Base URL of the GoBarber API |

Run:

```bash
yarn start            # dev server
yarn build            # production build
yarn test             # tests in watch mode
yarn test:coverage    # tests with coverage
```

## Project structure

```
src/
  pages/        SignIn, SignUp, ForgotPassword, ResetPassword, Dashboard, Profile
  components/   Button, Input, Tooltip, ToastContainer
  hooks/        auth and toast contexts
  routes/       route definitions and private-route guard
  services/     Axios API client
  __tests__/    unit tests
```

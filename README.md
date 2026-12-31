# Free-API-Build-Authentication-App

A React app that connects to FreeAPI for user authentication.

## Live Link

https://freeapi-auth-app-orpin.vercel.app

## Tech stack

React 19, Vite, TanStack Router, React Hook Form, Fetch API

## Features

- Register, login and logout
- View user profile
- Token refresh when the session expires
- List of computer scientists from the Wikipedia API

## Folder structure

- `src/routes` - file-based routes
- `src/pages` - Login, Register, Home and Profile
- `src/components` - reusable Button and Input
- `src/service.js` - API calls
- `src/storage` - localStorage helper

## Run locally

You need Node.js 22.13+.

```bash
git clone [https://github.com/HiteshChoudhary4554/Free-API-Build-Authentication-App.git](https://github.com/HiteshChoudhary4554/Free-API-Build-Authentication-App.git)
cd Free-API-Build-Authentication-App
npm install
npm run dev

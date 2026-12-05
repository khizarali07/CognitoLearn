# CognitoLearn

CognitoLearn is a learning platform for organizing video courses and PDF books. It includes course and book pages, progress tracking, account flows and a reader with notes and AI-assisted explanations.

## Features

- Course catalog, video lessons and completion progress
- PDF library and in-browser reader
- Bookmarks, annotations and saved notes
- Account registration, sign-in and password reset flows
- Optional Gemini-powered help for book content

## Built with

- Next.js 15 App Router, React 19 and TypeScript
- MongoDB and Mongoose
- Appwrite services
- Google Gemini API
- Tailwind CSS 4

## Run locally

Requires Node.js 20 or newer, npm and the service credentials for the features you want to use.

1. Install dependencies:

   ```bash
   npm ci
   ```

2. Copy `.env.local.example` to `.env.local` and fill in the values for your services.
3. Start the development server:

   ```bash
   npm run dev
   ```

Open `http://localhost:3000`. To check a production build, run `npm run build`; use `npm start` to serve that build locally.

## Environment variables

The app reads configuration from server-side environment variables. The example file lists the names used by the code. Add only the credentials for services you have configured. MongoDB, authentication, email and AI features need their corresponding values; never commit `.env.local` or expose private keys in browser code.

## Deployment

The project is configured for Vercel. Add the required environment variables to the project settings before enabling features that depend on external services.

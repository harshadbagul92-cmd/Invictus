# Invictus

**Real-World Problem Solving & AI Mentorship Platform**

Invictus connects ambitious students with high-impact problem statements from companies and governments, guided by AI and industry expert mentors.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-11-FFCA28?logo=firebase&logoColor=black)
![Node](https://img.shields.io/badge/Node-%3E%3D22-339933?logo=nodedotjs&logoColor=white)

---

## Table of Contents

- [About](#about)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [Project Structure](#project-structure)
- [Deployment](#deployment)
- [Contributing](#contributing)

---

## About

Invictus is a platform where students move beyond textbook exercises and work on real problems posed by organizations. Students pick up problem statements, build solutions, and get feedback from AI tooling and experienced industry mentors along the way.

## Tech Stack

| Layer      | Technology                                      |
| ---------- | ----------------------------------------------- |
| Frontend   | React 18, Vite 6, Tailwind CSS 3                |
| UI         | Lucide React icons, Recharts, canvas-confetti   |
| Backend    | Node.js (>= 22), Express, CORS, dotenv          |
| Data/Auth  | Firebase                                        |
| Tooling    | PostCSS, Autoprefixer, Oxlint                   |
| Hosting    | Netlify or Vercel                               |

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) **v22 or higher**
- npm (comes with Node.js)
- A Firebase project (for authentication and database)

### Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/invictus-platform.git
cd invictus-platform

# Install dependencies
npm install
```

### Configure environment

Create a `.env` file in the project root (see [Environment Variables](#environment-variables)).

### Run locally

Start the backend and frontend in two terminals:

```bash
# Terminal 1 - API server (runs on http://localhost:3001)
npm run server

# Terminal 2 - Vite dev server (runs on http://localhost:5173)
npm run dev
```

During development, Vite proxies all `/api` requests to `http://localhost:3001`, so no extra CORS setup is needed.

## Environment Variables

Create a `.env` file in the root directory. Never commit it — it is already covered by `.gitignore`.

```env
# Server
PORT=3001

# Firebase (from your Firebase project settings)
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

> Adjust the variable names to match what your code actually reads. Only variables prefixed with `VITE_` are exposed to the browser.

## Available Scripts

| Command           | Description                                   |
| ----------------- | --------------------------------------------- |
| `npm run dev`     | Start the Vite development server             |
| `npm run build`   | Create a production build in `dist/`          |
| `npm run preview` | Preview the production build locally          |
| `npm run server`  | Start the Express API server                  |
| `npm start`       | Start the Express API server (production)     |

## Project Structure

```
invictus-platform/
├── api/                # Serverless entry point (Vercel)
├── server/             # Express server
├── src/                # React application
│   └── main.jsx        # App entry point
├── index.html          # HTML template
├── vite.config.js      # Vite config (dev proxy for /api)
├── tailwind.config.js  # Tailwind theme (Invictus brand colors)
├── postcss.config.js   # PostCSS config
├── netlify.toml        # Netlify build & redirects
├── vercel.json         # Vercel builds & routes
└── package.json
```

## Deployment

### Vercel

hosted link - https://invictus-6nz8.vercel.app/

### Self-hosted

```bash
npm run build
npm start
```

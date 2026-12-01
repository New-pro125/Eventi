# Eventi

## Introduction

This project is a full-stack social experiences app where people can discover, share, and interact around experiences. It is built with React, Vite, TanStack Router, TanStack Query, tRPC, Tailwind CSS, Express, Drizzle ORM, and SQLite.

## Prerequisites

Before you start, make sure you have these installed:

- **Node.js** – A recent LTS version is recommended. This project was developed with Node.js available in the environment.
- **pnpm** – This repository uses pnpm workspaces. The project declares `pnpm@12.10.1` as its package manager.
- **Git** – Useful for cloning and managing the repository.

You can check your installed versions with:

```bash
node -v
pnpm -v
```

If you do not have pnpm installed, you can install it using one of the official pnpm installation methods.

## Installation and How to Run the Project

### 1. Install dependencies

From the root of the repository, install all workspace dependencies:

```bash
pnpm install
```

This installs dependencies for the client, server, and shared packages.

### 2. Set up environment variables

This project needs environment variables for both the backend and the frontend. Example files are provided:

- `server/.env.example`
- `client/.env.example`

Create your local environment files by copying the examples:

```bash
cp server/.env.example server/.env
cp client/.env.example client/.env
```

#### Server environment variables (`server/.env`)

The server validates these variables on startup, so all of them are required.

- **`CLIENT_BASE_URL`**

  - What it is: The URL where the frontend app runs.
  - Why it matters: The server uses it to allow requests from the frontend (CORS configuration).
  - Typical local value: `http://localhost:5173`
  - Example: `CLIENT_BASE_URL=http://localhost:5173`

- **`SERVER_BASE_URL`**

  - What it is: The public/base URL of the backend server.
  - Why it matters: The server can use it when it needs to build absolute URLs.
  - Typical local value: `http://localhost:3000`
  - Example: `SERVER_BASE_URL=http://localhost:3000`

- **`AUTH_SECRET`**
  - What it is: A secret key used to sign and verify authentication tokens.
  - Why it matters: It protects user sessions/authentication. If this value is weak or exposed, authentication security is compromised.
  - What to set: Use a long, random string. Do not use the placeholder value from the example file in a real setup.
  - Example: `AUTH_SECRET=replace-with-a-long-random-secret`

#### Client environment variables (`client/.env`)

The client validates this variable at build/runtime startup, so it is required.

- **`VITE_SERVER_BASE_URL`**
  - What it is: The base URL of the backend API server.
  - Why it matters: The frontend uses it to know where to send API requests.
  - Typical local value: `http://localhost:3000`
  - Example: `VITE_SERVER_BASE_URL=http://localhost:3000`

> Important: After changing environment variables, restart the affected dev server so the new values are picked up.

### 3. Set up the database

The backend uses SQLite with Drizzle ORM. From the root of the repository, run the database migration and seed commands:

```bash
pnpm --filter @advanced-react/server drizzle:migrate
pnpm --filter @advanced-react/server drizzle:seed
```

- `drizzle:migrate` applies the existing database migrations.
- `drizzle:seed` adds sample data so you can explore the app more easily.

If you need to fully reset the local database during development, the server package also includes a `drizzle:regenerate` script, but be careful because it removes the existing local database before recreating it.

### 4. Run the backend server

In one terminal, start the server:

```bash
pnpm --filter @advanced-react/server dev
```

By default, the backend runs on `http://localhost:3000`.

### 5. Run the frontend app

In another terminal, start the client:

```bash
pnpm --filter @advanced-react/client dev
```

Vite will print the local frontend URL in the terminal (commonly `http://localhost:5173`). Open that URL in your browser to use the app.

## Project Structure

This repository is organized as a pnpm workspace with three main packages:

- **`client/`** – The React frontend application, including pages, UI components, routing, and client-side data fetching.
- **`server/`** – The Express + tRPC backend, including API routes, authentication, database access, and business logic.
- **`shared/`** – Shared code used by both client and server, such as validation schemas and shared localization resources.

## Features

- **Account access** – Create an account, log in, log out, and manage your account details.
- **Experience feed** – Browse experiences shared by the community in an easy-to-scroll feed.
- **Create experiences** – Share a new experience with a title, details, date, location, image, and tags.
- **Search and discover** – Find experiences by searching and exploring related tags.
- **Experience details** – Open an experience to see its full information, attendees, and discussion.
- **Attend and favorite** – Mark experiences you plan to attend or save them to your favorites.
- **Comments and likes** – Join the conversation by commenting on experiences and liking comments.
- **User profiles and follows** – View profiles, see hosted experiences, and follow other users.
- **Notifications** – Stay updated when people interact with you or your experiences.
- **Language support** – Use the app in English or Arabic.

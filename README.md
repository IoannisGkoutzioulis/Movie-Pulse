# Movie Review & Rating Platform

A modern full-stack web application that allows users to discover, rate, and review movies. The platform supports user authentication, personalized profiles, favorites and watchlists, and a community-driven commenting system, all integrated with a secure backend API.

---

## Table of Contents

- [Introduction](#introduction)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [Dependencies](#dependencies)
- [API Overview](#api-overview)
- [Troubleshooting](#troubleshooting)
- [Contributors](#contributors)
- [License](#license)

---

## Introduction

The Movie Review & Rating Platform is a React-based web application built with Vite and Tailwind CSS. It enables movie enthusiasts to browse films, submit ratings and reviews, and manage personalized movie collections.

The system communicates with a backend API for authentication, data persistence, and movie information retrieval, using JWT-based security and RESTful endpoints.

---

## Features

- 🔐 User registration and JWT-based authentication  
- 🎬 Movie browsing by popularity, rating, genre, and upcoming releases  
- 🔍 Real-time movie search functionality  
- ⭐ Movie rating system (1–10 scale)  
- 💬 Commenting and review system  
- ❤️ Favorites and 📋 Watchlist management  
- 👤 Public and private user profiles  
- 📊 User activity statistics and engagement tracking  
- 🎨 Grid and list view modes  
- 📱 Fully responsive UI with Tailwind CSS  

---

## Installation

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Git
- Running backend API

### Setup Steps

1. **Clone the Repository**
   ```bash
   git clone <repository-url>
   cd movie-review-platform
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Environment Configuration**
   Create a `.env` file in the project root:
   ```env
   VITE_API_URL=http://localhost:5000/api
   ```

4. **Run Development Server**
   ```bash
   npm run dev
   ```
   The application will be available at `http://localhost:3000`.

5. **Production Build**
   ```bash
   npm run build
   ```
   Output files are generated in the `dist/` directory.

---

## Usage

- Users can register and log in securely
- Browse movies by category or search by title
- Rate movies and submit reviews
- Manage personal favorites and watchlists
- View personal and public user profiles
- Track activity history and statistics

---

## Configuration

- **`.env`** – Stores backend API URL  
- **Authentication** – Managed via JWT tokens stored in `localStorage`  
- **API Communication** – Centralized in `src/services/api.js`  

---

## Project Structure

```
src/
├── components/        # UI and profile components
├── services/          # API client and authentication context
├── assets/            # UI assets and types
├── data/              # Sample movie and comment data
├── main.jsx           # Application entry point
├── index.css          # Global styles and Tailwind directives
└── vite.config.js     # Vite configuration

public/
└── Static assets
```

---

## Dependencies

### Core

- `react`, `react-dom`
- `vite`
- `tailwindcss`
- `lucide-react`

### Development

- `@vitejs/plugin-react`
- `@tailwindcss/vite`

### Browser APIs

- Fetch API
- localStorage
- React Hooks

---

## API Overview

The frontend expects a RESTful backend providing:

### Authentication
- Register, login, profile management
- Password updates

### Movies
- Popular, top-rated, upcoming, genre-based listings
- Search and movie details

### User Data
- Ratings, favorites, watchlist
- User statistics and activity feed

### Comments
- Add, edit, delete, and fetch movie comments

---

## Troubleshooting

| Issue | Solution |
|------|----------|
| API not responding | Verify backend is running and `VITE_API_URL` is correct |
| Blank page | Run `npm install` and restart the dev server |
| Login issues | Check backend authentication configuration |
| Movies not loading | Confirm movie endpoints are available |
| Styling issues | Ensure Tailwind CSS dependencies are installed |

---

## Contributors

- Project designed and implemented by the original development team  
- Documentation maintained for academic and portfolio use  

---

## License

This project is open-source and intended for educational and personal use.

# WorldWise – Application Documentation

> A travel-tracking web app that lets users log visited cities on an interactive world map.

## Table of Contents

- [Quick Start](#quick-start)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Features](#features)
- [Pages & Routes](#pages--routes)
- [State Management](#state-management)
- [API / Data Layer](#api--data-layer)
- [Authentication](#authentication)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)

---

## Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Start the JSON Server (mock API on port 9000)
npm run server

# 3. In a separate terminal, start the Vite dev server
npm run dev
```

**Login credentials (dev):** `nikolozgori@example.com` / `qwerty`

---

## Architecture

```
React 18 (Vite)  ←→  JSON Server (REST API)
     ↓                       ↓
  Context API           data/cities.json
  (useReducer)
```

- **Frontend:** React 18 with Vite, React Router v6, CSS Modules
- **Backend:** json-server (mock REST API serving `data/cities.json`)
- **Map:** Leaflet + react-leaflet
- **State:** React Context + `useReducer` (no Redux)

---

## Project Structure

```
World/
├── data/
│   └── cities.json          # Mock database (json-server)
├── public/
│   ├── icon.png
│   └── logo.png
├── src/
│   ├── components/
│   │   ├── AppNav.jsx        # In-app navigation (Cities / Countries tabs)
│   │   ├── BackButton.jsx    # Reusable back-navigation button
│   │   ├── Button.jsx        # Generic styled button
│   │   ├── City.jsx          # City detail view
│   │   ├── CityItem.jsx      # Single city list item
│   │   ├── CityList.jsx      # List of visited cities
│   │   ├── CountryItem.jsx   # Single country list item
│   │   ├── CountryList.jsx   # List of visited countries (derived from cities)
│   │   ├── Form.jsx          # Add-new-city form (reverse geocoding)
│   │   ├── Logo.jsx          # App logo
│   │   ├── Map.jsx           # Interactive Leaflet map
│   │   ├── Message.jsx       # Info/empty-state message
│   │   ├── PageNav.jsx       # Public-page navigation bar
│   │   ├── Sidebar.jsx       # App sidebar (logo + nav + outlet)
│   │   ├── Spinner.jsx       # Loading spinner
│   │   ├── SpinnerFullPage.jsx # Full-page loading spinner
│   │   └── User.jsx          # Logged-in user info + logout
│   ├── contexts/
│   │   ├── CitiesContext.jsx  # Cities state (CRUD, reducer)
│   │   └── FakeAuthContext.jsx # Auth state (login/logout)
│   ├── hooks/
│   │   ├── useGeolocation.js  # Browser geolocation hook
│   │   └── useUrlPosition.js  # Read lat/lng from URL search params
│   ├── pages/
│   │   ├── AppLayout.jsx      # Main app layout (sidebar + map)
│   │   ├── Homepage.jsx       # Landing page
│   │   ├── Login.jsx          # Login page
│   │   ├── PageNotFound.jsx   # 404 page
│   │   ├── Pricing.jsx        # Pricing info page
│   │   ├── Product.jsx        # Product info page
│   │   └── ProtectedRoute.jsx # Auth guard (redirects to / if not logged in)
│   ├── App.jsx               # Root component with routing
│   ├── index.css             # Global styles & CSS variables
│   └── main.jsx              # React DOM entry point
├── .eslintrc.cjs             # ESLint configuration
├── vite.config.js            # Vite configuration
├── package.json
└── index.html
```

---

## Features

| Feature | Description |
|---|---|
| **Interactive Map** | Click anywhere to add a city; uses OpenStreetMap tiles via Leaflet |
| **City CRUD** | Create and delete cities; data persisted via json-server |
| **Reverse Geocoding** | Clicking the map auto-fills city/country via BigDataCloud API |
| **Geolocation** | "Use your position" button centers map on user's location |
| **Country List** | Auto-derived from unique countries of tracked cities |
| **Lazy Loading** | Pages loaded on demand via `React.lazy` + `Suspense` |
| **Protected Routes** | App section requires login; unauthenticated users redirected |
| **Date Picker** | Select visit date via `react-datepicker` |

---

## Pages & Routes

| Route | Component | Access |
|---|---|---|
| `/` | Homepage | Public |
| `/product` | Product | Public |
| `/pricing` | Pricing | Public |
| `/login` | Login | Public |
| `/app` | AppLayout (→ redirects to `/app/cities`) | Protected |
| `/app/cities` | CityList | Protected |
| `/app/cities/:id` | City (detail view) | Protected |
| `/app/countries` | CountryList | Protected |
| `/app/form` | Form (add city) | Protected |
| `*` | PageNotFound | Public |

---

## State Management

### CitiesContext (`src/contexts/CitiesContext.jsx`)

Uses `useReducer` with the following actions:

| Action | Effect |
|---|---|
| `loading` | Sets `isLoading: true` |
| `cities/loaded` | Stores all cities from API |
| `city/loaded` | Stores a single city (detail view) |
| `city/created` | Appends new city to state |
| `city/deleted` | Removes city from state |
| `rejected` | Stores error message |

**Exposed values:** `cities`, `isLoading`, `currentCity`, `error`, `getCity()`, `createCity()`, `deleteCity()`

### FakeAuthContext (`src/contexts/FakeAuthContext.jsx`)

Simple login/logout with a hardcoded user. No real backend auth.

**Exposed values:** `user`, `isAuthenticated`, `login()`, `logout()`

---

## API / Data Layer

All API calls go to `http://localhost:9000` (json-server).

| Endpoint | Method | Description |
|---|---|---|
| `/cities` | GET | Fetch all cities |
| `/cities/:id` | GET | Fetch single city |
| `/cities` | POST | Create new city |
| `/cities/:id` | DELETE | Delete a city |

**External API:** Form component uses `https://api.bigdatacloud.net/data/reverse-geocode-client` for reverse geocoding.

---

## Authentication

This app uses **fake authentication** for demonstration:

- **Email:** `nikolozgori@example.com`
- **Password:** `qwerty`
- Login/logout managed in `FakeAuthContext`
- `ProtectedRoute` wraps the `/app` route tree and redirects unauthenticated users to `/`

---

## Configuration

### ESLint (`.eslintrc.cjs`)
- Extends `eslint:recommended` and `plugin:react/recommended`
- `react/react-in-jsx-scope` disabled (React 17+ JSX transform)
- `react/prop-types` disabled

### Vite (`vite.config.js`)
- `@vitejs/plugin-react` for React Fast Refresh
- `vite-plugin-eslint` for build-time linting

### CSS
- CSS Modules for component-scoped styling
- Global variables in `src/index.css` (color palette, typography)
- Leaflet CSS imported via CDN
- Google Fonts: **Manrope** (400, 600, 700, 800)

---

## NPM Scripts

| Script | Command | Description |
|---|---|---|
| `dev` | `vite` | Start development server |
| `build` | `vite build` | Build for production |
| `preview` | `vite preview` | Preview production build |
| `server` | `json-server --watch data/cities.json --port 9000 --delay 500` | Start mock API |

---

## Troubleshooting

### "No ESLint configuration found"
The `vite-plugin-eslint` v1.x requires a traditional `.eslintrc.*` file (not the flat `eslint.config.js` format). Ensure `.eslintrc.cjs` exists at the project root.

### "React must be in scope when using JSX"
Ensure `.eslintrc.cjs` has `"react/react-in-jsx-scope": "off"` in its rules.

### Case-sensitive file imports (Linux)
Linux filesystems are case-sensitive. File names must exactly match their import paths (e.g., `CityItem.jsx` not `Cityitem.jsx`).

### json-server not starting
Run `npm run server` in a separate terminal before `npm run dev`. The app expects the API on port 9000.

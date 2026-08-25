[![Back to Repository](https://img.shields.io/badge/%E2%86%A9%EF%B8%8E_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Nivedreddy6/LibraryManagement) [![Live App](https://img.shields.io/badge/%E2%96%B2_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://library-management-six-silk.vercel.app)

# 🏗️ Architecture & Technology Stack

This document details the architectural design patterns, state management strategies, routing structures, and library choices behind the **Library Management System**.

---

## 📐 High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    React 19 Application                     │
│                                                             │
│  ┌──────────────────────┐        ┌───────────────────────┐  │
│  │   React Router DOM   │        │     Redux Toolkit     │  │
│  │  - Public Routes     │        │  - favoriteSlice      │  │
│  │  - ProtectedRoute    │        │  - LocalStorage Sync  │  │
│  └──────────┬───────────┘        └───────────┬───────────┘  │
│             │                                │              │
│             ▼                                ▼              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                     Page Views                        │  │
│  │  (Home, Books, Details, Favorites, Login, AddBook)    │  │
│  └──────────────────────────┬────────────────────────────┘  │
│                             │                               │
│                             ▼                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                   Axios API Layer                     │  │
│  │             (src/services/api.js instance)            │  │
│  └──────────────────────────┬────────────────────────────┘  │
└─────────────────────────────┼───────────────────────────────┘
                              │
               ┌──────────────┴──────────────┐
               ▼                             ▼
       [ Local JSON Server ]      [ My JSON Server (Prod) ]
         http://localhost:3000      GitHub Repo REST Mirror
```

---

## 🧩 Core Architectural Components

### 1. State Management (Redux Toolkit)
- **Store Configuration** (`src/app/store.js`): Single global Redux store initialized with Redux Toolkit's `configureStore`.
- **Favorites Slice** (`src/features/favoriteSlice.js`):
  - Manages an array of favorited books (`items`).
  - Automatically initializes from `localStorage.getItem("favorites")`.
  - Dispatches `addToFavorites`, `removeFromFavorites`, and `clearFavorites` actions.
  - Automatically synchronizes updates to browser `localStorage`.

### 2. Client-Side Routing (React Router DOM v7)
- Defined in `src/routes/AppRoutes.jsx`.
- Supports dynamic URL params (e.g. `/books/:id`, `/edit-book/:id`).
- Route Guarding with `ProtectedRoute`:
  ```jsx
  // Checks localStorage authentication session before rendering protected child views
  const isAuth = localStorage.getItem("isLoggedIn") === "true";
  return isAuth ? children : <Navigate to="/login" replace />;
  ```

### 3. Service Layer (Axios)
- Centralized Axios client (`src/services/api.js`) handles base URLs:
  - **Dev Mode**: Uses `http://localhost:3000` (or `VITE_API_BASE_URL`).
  - **Prod Mode**: Automatically points to My JSON Server online endpoint.

### 4. UI & Design System
- Built with custom CSS utilizing modern CSS variables for dark themes and glassmorphism.
- Responsive CSS Grid and Flexbox layouts.
- Dynamic icons powered by **Lucide React**.

---

## 🛠️ Complete Tech Stack Reference

| Technology | Role | Key Benefit |
| :--- | :--- | :--- |
| **React 19** | View Library | Component composition, modern concurrent features |
| **Vite 8** | Build Engine | Sub-millisecond HMR and lightning fast bundling |
| **Redux Toolkit** | State Container | Standardized, boilerplate-free state management |
| **React Router v7** | Routing | Declarative routing with route guards |
| **Axios** | HTTP Client | Promise-based request handling with interceptor support |
| **JSON Server** | Mock Backend | Full REST simulation with zero backend setup |
| **Oxlint** | Static Analysis | Rust-powered linting ensuring code quality |
| **Lucide React** | Iconography | High-quality, tree-shakeable SVG icons |

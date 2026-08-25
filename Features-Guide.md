# ✨ Features Guide

A comprehensive deep dive into the user-facing features, interactive capabilities, and data flows of the **Library Management System**.

---

## 1. 📖 Book Catalog & Exploration

- **Catalog Grid**: Displays books with cover images, titles, authors, category badges, ratings, shelf location, and loan durations.
- **Detailed Book View** (`/books/:id`): Deep dive into specific book information, highlights, ISBN/metadata, and availability status.

---

## 2. 🔍 Advanced Dynamic Search & Filtering

The catalog supports instantaneous multi-dimensional filtering without page reloads:

- **Live Search**: Case-insensitive instant title search.
- **Genre & Category Filter**:
  - Filter by topics: *Computer Science, Software Engineering, Science Fiction, Self-Help, Psychology, Business*, and more.
- **Budget / Value Filter**:
  - Filter books by value tier (*Low, Medium, High*).
- **Rating Sort**:
  - Sort results by rating (Highest first or Lowest first).

---

## 3. ❤️ Favorites System (Redux Toolkit + LocalStorage)

- **One-Click Bookmarking**: Toggle books into your favorites list directly from cards or detail views.
- **Persistent State**:
  - State is managed via Redux Toolkit (`favoriteSlice`).
  - Synced to browser `localStorage` to ensure bookmarks remain saved across browser restarts.
- **Dedicated Favorites Dashboard** (`/favorites`): View and manage your saved collection.

---

## 4. ➕ Complete CRUD Book Management

Users can perform full lifecycle management of library resources:

| Operation | HTTP Method | Endpoint | Description |
| :--- | :--- | :--- | :--- |
| **Create** | `POST` | `/books` | Add new books with custom metadata |
| **Read** | `GET` | `/books` or `/books/:id` | Fetch all books or individual details |
| **Update** | `PUT` / `PATCH` | `/books/:id` | Edit existing book details |
| **Delete** | `DELETE` | `/books/:id` | Remove a book from the library catalog |

---

## 5. 🔐 Authentication & Protected Routes

- **Authentication Flow**:
  - **Register** (`/register`): User account registration simulation.
  - **Login** (`/login`): Session creation storing auth tokens in `localStorage`.
  - **Logout** (`/logout`): Clears authentication state and redirects to home.
- **Route Guarding**:
  - Protects privileged routes like `/add-book` using `ProtectedRoute.jsx`.
  - Unauthorized visitors attempting to access protected pages are automatically redirected to `/login`.

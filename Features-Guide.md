<div align="center">

[![Back to Repository](https://img.shields.io/badge/%E2%86%A9%EF%B8%8E_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Nivedreddy6/LibraryManagement)
[![Live Demo](https://img.shields.io/badge/%E2%96%B2_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://library-management-six-silk.vercel.app)

# ✨ Comprehensive Features Guide

</div>

---

## 📖 1. Interactive Book Catalog

The catalog is designed for frictionless browsing with rich contextual metadata:
- **Visual Card Elements**: Book cover imagery, title, author, category badges, shelf location, and loan duration tags.
- **Deep Book Details (`/books/:id`)**: Comprehensive view containing extended book summaries, ISBN identifiers, condition highlights, and status.

---

## 🔍 2. Real-Time Search & Multi-Filtering

A client-side search engine providing instantaneous query feedback:

```
┌────────────────────────────────────────────────────────────────────────┐
│  🔎 [ Search by Title... ]  [ Genre ▾ ]  [ Budget ▾ ]  [ Sort By ▾ ]  │
└────────────────────────────────────────────────────────────────────────┘
```

- **Instant Title Search**: Case-insensitive substring matching in real time.
- **Category Filter**: Filter books across specialized genres (*Computer Science, Software Engineering, Science Fiction, Self-Help, Business, Psychology*).
- **Budget / Value Tier**: Low, Medium, and High valuation filters.
- **Rating Sorter**: Sort books ascending or descending based on reader review scores.

---

## ❤️ 3. Redux Favorites System

```mermaid
sequenceDiagram
    participant U as 👤 User
    participant C as 🎴 BookCard
    participant R as 📦 Redux Store (favoriteSlice)
    participant LS as 💾 LocalStorage

    U->>C: Click Favorite Heart (❤️)
    C->>R: dispatch(addToFavorites(book))
    R->>R: Update State array
    R->>LS: localStorage.setItem("favorites", JSON.stringify(items))
    R-->>C: UI Heart Icon Glows Active
```

- **Persistence**: Bookmarks survive page refreshes, tab closures, and browser restarts.
- **Favorites Center (`/favorites`)**: Centralized view for managing, filtering, and removing saved books.

---

## ➕ 4. Full CRUD Book Management

Complete lifecycle management with RESTful operations:

| Action | Route / Endpoint | Operation Details |
| :--- | :--- | :--- |
| **View Catalog** | `GET /books` | Loads book listings with pagination and filter support |
| **Inspect Details** | `GET /books/:id` | Loads comprehensive single book entity |
| **Add New Book** | `POST /books` | Protected form with category tags and image URL support |
| **Edit Book** | `PUT /books/:id` | Modifies existing metadata and shelf coordinates |
| **Delete Book** | `DELETE /books/:id` | Removes records with immediate UI synchronization |

---

## 🔐 5. Authentication & Route Protection

- **Simulated Auth Workflow**: Login and registration with credential storage in `localStorage`.
- **Route Guards**: `ProtectedRoute` protects `/add-book` and administrative actions, automatically redirecting unauthenticated users to `/login`.

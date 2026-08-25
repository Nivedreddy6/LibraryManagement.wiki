<div align="center">

<img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/banner-features.svg" width="100%" alt="Features Guide Banner" />

<br/>

<a href="https://github.com/Nivedreddy6/LibraryManagement">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=3000&pause=1000&color=34D399&center=true&vCenter=true&width=650&height=40&lines=Dynamic+Live+Search+%26+Multi-Genre+Filters;One-Click+Redux+Bookmarking+with+Persistence;Full+CRUD+Lifecycle+for+Library+Books;Protected+Auth+Guards+for+Admin+Actions" alt="Typing Animation" />
</a>

<br/>

[![Back to Repository](https://img.shields.io/badge/%E2%86%A9%EF%B8%8E_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Nivedreddy6/LibraryManagement)
[![Live Demo](https://img.shields.io/badge/%E2%96%B2_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://library-management-six-silk.vercel.app)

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
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#1e293b', 'primaryTextColor': '#f472b6', 'primaryBorderColor': '#db2777', 'lineColor': '#f472b6', 'secondaryColor': '#064e3b', 'tertiaryColor': '#4c0519'}}}%%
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

<table>
  <thead>
    <tr>
      <th>Action</th>
      <th>HTTP Method</th>
      <th>Endpoint</th>
      <th>Operation Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>View Catalog</b></td>
      <td><img src="https://img.shields.io/badge/GET-0284c7?style=flat-square" /></td>
      <td><code>/books</code></td>
      <td>Loads book listings with pagination and filter support</td>
    </tr>
    <tr>
      <td><b>Inspect Details</b></td>
      <td><img src="https://img.shields.io/badge/GET-0284c7?style=flat-square" /></td>
      <td><code>/books/:id</code></td>
      <td>Loads comprehensive single book entity</td>
    </tr>
    <tr>
      <td><b>Add New Book</b></td>
      <td><img src="https://img.shields.io/badge/POST-059669?style=flat-square" /></td>
      <td><code>/books</code></td>
      <td>Protected form with category tags and image URL support</td>
    </tr>
    <tr>
      <td><b>Edit Book</b></td>
      <td><img src="https://img.shields.io/badge/PUT-d97706?style=flat-square" /></td>
      <td><code>/books/:id</code></td>
      <td>Modifies existing metadata and shelf coordinates</td>
    </tr>
    <tr>
      <td><b>Delete Book</b></td>
      <td><img src="https://img.shields.io/badge/DELETE-dc2626?style=flat-square" /></td>
      <td><code>/books/:id</code></td>
      <td>Removes records with immediate UI synchronization</td>
    </tr>
  </tbody>
</table>

---

## 🔐 5. Authentication & Route Protection

- **Simulated Auth Workflow**: Login and registration with credential storage in `localStorage`.
- **Route Guards**: `ProtectedRoute` protects `/add-book` and administrative actions, automatically redirecting unauthenticated users to `/login`.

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

## 📖 1. Interactive Book Catalog & Detail View

<img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/card-catalog-details.svg" width="100%" alt="Catalog and Details" />

> [!TIP]
> **Instant Browsing**: Click on any book card to navigate directly to its detailed view with full synopsis, shelf location, and loan duration.

---

## 🔍 2. Real-Time Search & Multi-Filter Engine

<img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/card-filter-engine.svg" width="100%" alt="Filter Engine" />

> [!NOTE]
> **Client-Side Filtering**: Filters operate simultaneously with zero page reloads for instant query response.

---

## ❤️ 3. Redux Favorites System & Persistence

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

---

## ➕ 4. Full CRUD Book Management

<img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/card-crud-matrix.svg" width="100%" alt="CRUD Operations Matrix" />

> [!IMPORTANT]
> **Protected Mutations**: Creating, editing, or deleting a book requires an authenticated session. Unauthorized requests redirect to `/login`.

<div align="center">

<img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/banner-architecture.svg" width="100%" alt="Architecture Banner" />

<br/>

<a href="https://github.com/Nivedreddy6/LibraryManagement">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=3000&pause=1000&color=C084FC&center=true&vCenter=true&width=650&height=40&lines=React+19+Component+Hierarchy;Redux+Toolkit+Favorites+State+Lifecycle;React+Router+v7+Protected+Routes;Centralized+Axios+API+Client+Abstraction" alt="Typing Animation" />
</a>

<br/>

[![Back to Repository](https://img.shields.io/badge/%E2%86%A9%EF%B8%8E_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Nivedreddy6/LibraryManagement)
[![Live Demo](https://img.shields.io/badge/%E2%96%B2_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://library-management-six-silk.vercel.app)

</div>

---

## 🏛️ System Architecture Blueprint

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#1e293b', 'primaryTextColor': '#38bdf8', 'primaryBorderColor': '#38bdf8', 'lineColor': '#a855f7', 'secondaryColor': '#064e3b', 'tertiaryColor': '#4c0519'}}}%%
graph TD
    Client[🖥️ Client Web Browser] --> Router[🚦 React Router DOM v7]
    
    subgraph Frontend Core [React 19 + Redux State]
        Router --> PublicViews[📖 Public Views: Home, Books, Details, Login]
        Router --> ProtectedViews[🔒 Protected Views: AddBook, EditBook]
        PublicViews & ProtectedViews <--> ReduxStore[📦 Redux Toolkit Store]
        ReduxStore <--> LocalStorage[(💾 LocalStorage Favorites)]
    end
    
    subgraph Data & Network Layer
        PublicViews & ProtectedViews --> Axios[⚡ Axios API Client]
        Axios -->|Development| LocalAPI[(🗄️ JSON Server @ localhost:3000)]
        Axios -->|Production| RemoteAPI[(☁️ My JSON Server Cloud)]
    end
```

---

## 🧩 Architectural Breakdown & Core Systems

### 📦 1. Global State Management & Persistence

![Redux](https://img.shields.io/badge/STATE_CONTAINER-Redux_Toolkit-764ABC?style=for-the-badge&logo=redux&logoColor=white)
![LocalStorage](https://img.shields.io/badge/PERSISTENCE-LocalStorage_Synced-059669?style=for-the-badge&logo=icloud&logoColor=white)

| Module / Layer | Path Reference | Implementation Details |
| :--- | :--- | :--- |
| **Store Configuration** | `src/app/store.js` | Single centralized Redux store configured via `configureStore({ reducer: { favorites: favoriteReducer } })` |
| **Favorites Slice** | `src/features/favoriteSlice.js` | Manages book bookmark collection array with instant optimistic UI updates |
| **State Rehydration** | `favoriteSlice.js` | Automatically reads and hydrates initial state from `localStorage.getItem("favorites")` |
| **Dispatched Actions** | `favoriteSlice.js` | `addToFavorites(book)`, `removeFromFavorites(id)`, `clearFavorites()` |

---

### 🚦 2. Client-Side Routing & Protected Route Guards

![Router](https://img.shields.io/badge/CLIENT_ROUTER-React_Router_v7-CA4245?style=for-the-badge&logo=react-router&logoColor=white)
![Auth Guard](https://img.shields.io/badge/ROUTE_GUARD-ProtectedRoute-0284c7?style=for-the-badge&logo=auth0&logoColor=white)

| Route Path | View Component | Access Type | Description |
| :--- | :--- | :---: | :--- |
| `/` | `Home.jsx` | ![Public](https://img.shields.io/badge/Public-059669?style=flat-square) | Landing showcase & overview |
| `/books` | `Books.jsx` | ![Public](https://img.shields.io/badge/Public-059669?style=flat-square) | Catalog grid with real-time filters |
| `/books/:id` | `BookDetails.jsx` | ![Public](https://img.shields.io/badge/Public-059669?style=flat-square) | Deep metadata, ratings & synopsis |
| `/favorites` | `Favorites.jsx` | ![Public](https://img.shields.io/badge/Public-059669?style=flat-square) | Saved Redux bookmarks dashboard |
| `/add-book` | `AddBook.jsx` | ![Protected](https://img.shields.io/badge/Protected-dc2626?style=flat-square) | Restricted to authenticated users |
| `/edit-book/:id` | `EditBook.jsx` | ![Protected](https://img.shields.io/badge/Protected-dc2626?style=flat-square) | Restricted to authenticated users |

```jsx
// src/routes/ProtectedRoute.jsx
import { Navigate } from "react-router-dom";

export default function ProtectedRoute({ children }) {
  const isAuthenticated = localStorage.getItem("isLoggedIn") === "true";
  return isAuthenticated ? children : <Navigate to="/login" replace />;
}
```

---

### ⚡ 3. Automated Dual-Environment Service Layer

![Axios](https://img.shields.io/badge/SERVICE_LAYER-Axios_HTTP_Client-5A29E4?style=for-the-badge&logo=axios&logoColor=white)
![JSON Server](https://img.shields.io/badge/REST_API-Dual_Environment-059669?style=for-the-badge&logo=json&logoColor=white)

| Environment | Base URL Target | Description |
| :--- | :--- | :--- |
| **Local Development** | `http://localhost:3000` | Points to local JSON Server instance watching `db.json` |
| **Production Cloud** | `https://my-json-server.typicode.com/...` | Routes API requests to GitHub-synchronized cloud REST mirror |

```javascript
// src/services/api.js
import axios from "axios";

const API_BASE_URL =
  import.meta.env.VITE_API_BASE_URL ||
  (import.meta.env.DEV
    ? "http://localhost:3000"
    : "https://my-json-server.typicode.com/Nivedreddy6/LibraryManagement");

const api = axios.create({ baseURL: API_BASE_URL });
export default api;
```

---

## 🛠️ Complete Technology Matrix

| Layer | Framework / Library | Version | Role in Project |
| :--- | :--- | :---: | :--- |
| **Core Framework** | ![React 19](https://img.shields.io/badge/React-19.2-20232A?style=flat-square&logo=react&logoColor=61DAFB) | `19.2.x` | Component composition, state hooks, and virtual DOM |
| **Build Engine** | ![Vite 8](https://img.shields.io/badge/Vite-8.1-646CFF?style=flat-square&logo=vite&logoColor=FFD62E) | `8.1.x` | Instant HMR development server & production bundler |
| **State Container** | ![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-2.12-764ABC?style=flat-square&logo=redux&logoColor=white) | `2.12.x` | Centralized favorites state with localStorage sync |
| **Routing** | ![React Router](https://img.shields.io/badge/React_Router-v7.18-CA4245?style=flat-square&logo=react-router&logoColor=white) | `7.18.x` | Dynamic client-side routing & auth protection |
| **HTTP Client** | ![Axios](https://img.shields.io/badge/Axios-1.18-5A29E4?style=flat-square&logo=axios&logoColor=white) | `1.18.x` | Promise-based HTTP client with baseURL management |
| **Mock API** | ![JSON Server](https://img.shields.io/badge/JSON_Server-0.17-080808?style=flat-square&logo=json&logoColor=white) | `0.17.x` | Local full-fake REST API server serving `db.json` |
| **Iconography** | ![Lucide](https://img.shields.io/badge/Lucide_React-F56565?style=flat-square&logo=lucide&logoColor=white) | Latest | Modern tree-shakable SVG icon collection |
| **Hosting** | ![Vercel](https://img.shields.io/badge/Vercel-Deployed-000000?style=flat-square&logo=vercel&logoColor=white) | Production | Edge CDN with automatic continuous deployment |

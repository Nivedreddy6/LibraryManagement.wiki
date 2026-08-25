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

<img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/card-full-architecture.svg" width="100%" alt="Complete Project Architecture Blueprint" />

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

<img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/card-redux-lifecycle.svg" width="100%" alt="Redux Lifecycle" />

> [!TIP]
> **State Persistence**: The favorites collection automatically syncs with `localStorage`. When the user closes or refreshes the page, the state is rehydrated seamlessly.

---

### 🚦 2. Client-Side Routing & Protected Route Guards

<img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/card-routing-guard.svg" width="100%" alt="Routing &amp; Guards" />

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

<img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/card-service-layer.svg" width="100%" alt="Service Layer" />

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

<table>
  <tr>
    <td width="50%" align="center" bgcolor="#0d1117">
      <br/>
      <img src="https://img.shields.io/badge/CORE_UI-React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
      <br/><br/>
      <h4>⚛️ React 19.2</h4>
      <p align="center"><img src="https://img.shields.io/badge/Role-Component_Hierarchy-61DAFB?style=flat-square" /></p>
      <br/>
    </td>
    <td width="50%" align="center" bgcolor="#0d1117">
      <br/>
      <img src="https://img.shields.io/badge/BUILD_TOOL-Vite_8-646CFF?style=for-the-badge&logo=vite&logoColor=FFD62E" />
      <br/><br/>
      <h4>⚡ Vite 8.1</h4>
      <p align="center"><img src="https://img.shields.io/badge/Role-Instant_HMR_Engine-FFD62E?style=flat-square" /></p>
      <br/>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" bgcolor="#0d1117">
      <br/>
      <img src="https://img.shields.io/badge/STATE_STORE-Redux_Toolkit-764ABC?style=for-the-badge&logo=redux&logoColor=white" />
      <br/><br/>
      <h4>📦 Redux Toolkit 2.12</h4>
      <p align="center"><img src="https://img.shields.io/badge/Role-Global_Favorites_Sync-764ABC?style=flat-square" /></p>
      <br/>
    </td>
    <td width="50%" align="center" bgcolor="#0d1117">
      <br/>
      <img src="https://img.shields.io/badge/ROUTING-React_Router_7-CA4245?style=for-the-badge&logo=react-router&logoColor=white" />
      <br/><br/>
      <h4>🚦 React Router DOM v7.18</h4>
      <p align="center"><img src="https://img.shields.io/badge/Role-Route_Protection-CA4245?style=flat-square" /></p>
      <br/>
    </td>
  </tr>
</table>

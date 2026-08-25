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

<table>
  <tr>
    <td colspan="2" bgcolor="#0d1117" style="padding: 16px; border-radius: 8px;">
      <br/>
      <img src="https://img.shields.io/badge/STATE_CONTAINER-Redux_Toolkit-764ABC?style=for-the-badge&logo=redux&logoColor=white" />
      <br/><br/>
      <h3>📦 1. Global State Management & Persistence</h3>
      <table>
        <tr>
          <td width="30%" bgcolor="#161b22"><b>Store Configuration</b></td>
          <td bgcolor="#161b22"><code>src/app/store.js</code> orchestrates single central Redux store via <code>configureStore()</code></td>
        </tr>
        <tr>
          <td bgcolor="#161b22"><b>Favorites Slice</b></td>
          <td bgcolor="#161b22"><code>src/features/favoriteSlice.js</code> manages book bookmarking array with optimistic state updates</td>
        </tr>
        <tr>
          <td bgcolor="#161b22"><b>State Rehydration</b></td>
          <td bgcolor="#161b22"><img src="https://img.shields.io/badge/LocalStorage-Auto_Synced-059669?style=flat-square" /> Initializes automatically from browser <code>localStorage.getItem("favorites")</code></td>
        </tr>
        <tr>
          <td bgcolor="#161b22"><b>Dispatched Actions</b></td>
          <td bgcolor="#161b22">
            <img src="https://img.shields.io/badge/Action-addToFavorites-764ABC?style=flat-square" />
            <img src="https://img.shields.io/badge/Action-removeFromFavorites-db2777?style=flat-square" />
            <img src="https://img.shields.io/badge/Action-clearFavorites-d97706?style=flat-square" />
          </td>
        </tr>
      </table>
      <br/>
    </td>
  </tr>
  <tr>
    <td colspan="2" bgcolor="#0d1117" style="padding: 16px; border-radius: 8px;">
      <br/>
      <img src="https://img.shields.io/badge/CLIENT_ROUTER-React_Router_v7-CA4245?style=for-the-badge&logo=react-router&logoColor=white" />
      <br/><br/>
      <h3>🚦 2. Client-Side Routing & Protected Route Guards</h3>
      <p>
        <img src="https://img.shields.io/badge/Route-Public_%2Fbooks-0284c7?style=flat-square" />
        <img src="https://img.shields.io/badge/Route-Dynamic_%2Fbooks%2F%3Aid-059669?style=flat-square" />
        <img src="https://img.shields.io/badge/Route-Guarded_%2Fadd--book-dc2626?style=flat-square" />
        <img src="https://img.shields.io/badge/Route-Guarded_%2Fedit--book%2F%3Aid-d97706?style=flat-square" />
      </p>
```jsx
// src/routes/ProtectedRoute.jsx
export default function ProtectedRoute({ children }) {
  const isAuthenticated = localStorage.getItem("isLoggedIn") === "true";
  return isAuthenticated ? children : <Navigate to="/login" replace />;
}
```
      <br/>
    </td>
  </tr>
  <tr>
    <td colspan="2" bgcolor="#0d1117" style="padding: 16px; border-radius: 8px;">
      <br/>
      <img src="https://img.shields.io/badge/SERVICE_LAYER-Axios_HTTP_Client-5A29E4?style=for-the-badge&logo=axios&logoColor=white" />
      <br/><br/>
      <h3>⚡ 3. Automated Dual-Environment Service Layer</h3>
      <table>
        <tr>
          <td width="30%" bgcolor="#161b22"><b>Local Development</b></td>
          <td bgcolor="#161b22"><img src="https://img.shields.io/badge/DEV_URL-http%3A%2F%2Flocalhost%3A3000-0284c7?style=flat-square" /> Points to local JSON Server instance</td>
        </tr>
        <tr>
          <td bgcolor="#161b22"><b>Production Cloud</b></td>
          <td bgcolor="#161b22"><img src="https://img.shields.io/badge/PROD_URL-My_JSON_Server-059669?style=flat-square" /> Routes requests to GitHub-synced REST API mirror</td>
        </tr>
      </table>
```javascript
// src/services/api.js
const API_BASE_URL =
  import.meta.env.VITE_API_BASE_URL ||
  (import.meta.env.DEV
    ? "http://localhost:3000"
    : "https://my-json-server.typicode.com/Nivedreddy6/LibraryManagement");

const api = axios.create({ baseURL: API_BASE_URL });
export default api;
```
      <br/>
    </td>
  </tr>
</table>

---

## 🛠️ Complete Technology Matrix

<table>
  <tr>
    <td width="50%" align="center" bgcolor="#0d1117">
      <br/>
      <img src="https://img.shields.io/badge/CORE_UI-React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
      <br/><br/>
      <h4>⚛️ React 19.2</h4>
      <p align="left">Declarative component hierarchy, modern React hooks (<code>useState</code>, <code>useEffect</code>, <code>useMemo</code>), and high-performance Virtual DOM reconciliation.</p>
      <br/>
    </td>
    <td width="50%" align="center" bgcolor="#0d1117">
      <br/>
      <img src="https://img.shields.io/badge/BUILD_TOOL-Vite_8-646CFF?style=for-the-badge&logo=vite&logoColor=FFD62E" />
      <br/><br/>
      <h4>⚡ Vite 8.1</h4>
      <p align="left">Ultra-fast ES modules build tool with sub-millisecond Hot Module Replacement (HMR) and optimized Rollup asset bundling.</p>
      <br/>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" bgcolor="#0d1117">
      <br/>
      <img src="https://img.shields.io/badge/STATE_STORE-Redux_Toolkit-764ABC?style=for-the-badge&logo=redux&logoColor=white" />
      <br/><br/>
      <h4>📦 Redux Toolkit 2.12</h4>
      <p align="left">Predictable global state container managing favorites bookmarks with automated synchronization to browser <code>localStorage</code>.</p>
      <br/>
    </td>
    <td width="50%" align="center" bgcolor="#0d1117">
      <br/>
      <img src="https://img.shields.io/badge/ROUTING-React_Router_7-CA4245?style=for-the-badge&logo=react-router&logoColor=white" />
      <br/><br/>
      <h4>🚦 React Router DOM v7.18</h4>
      <p align="left">Declarative client-side routing, URL parameters (<code>/books/:id</code>), and protected authentication route guards.</p>
      <br/>
    </td>
  </tr>
</table>

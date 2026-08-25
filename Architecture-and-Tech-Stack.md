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

## 🧩 Architectural Breakdown

### 1. Global State Management (Redux Toolkit)
- **Store Configuration** (`src/app/store.js`): Single store orchestrating app state with `configureStore`.
- **Favorites Slice** (`src/features/favoriteSlice.js`):
  - **State**: Array of favorited book entities.
  - **Rehydration**: Initial state is seamlessly restored from `localStorage`.
  - **Actions**: `addToFavorites`, `removeFromFavorites`, `clearFavorites`.
  - **Side-Effects**: Synchronous persistence updates to browser `localStorage`.

### 2. Client-Side Routing (React Router v7)
- Dynamic route parameters: `/books/:id`, `/edit-book/:id`.
- **Protected Route Pattern**:
  ```jsx
  export default function ProtectedRoute({ children }) {
    const isAuthenticated = localStorage.getItem("isLoggedIn") === "true";
    return isAuthenticated ? children : <Navigate to="/login" replace />;
  }
  ```

### 3. Service Layer (Axios)
- Automated environment-based endpoint switching (`src/services/api.js`):
  - In `DEV`: points to local mock server `http://localhost:3000`.
  - In `PROD`: routes calls to `https://my-json-server.typicode.com/Nivedreddy6/LibraryManagement`.

---

## 🛠️ Complete Technology Matrix

<table>
  <thead>
    <tr>
      <th>Layer</th>
      <th>Technology</th>
      <th>Badge</th>
      <th>Key Role in Project</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Core Framework</b></td>
      <td><b>React 19</b></td>
      <td><img src="https://img.shields.io/badge/React-19.2-20232A?style=flat-square&logo=react&logoColor=61DAFB" /></td>
      <td>Component architecture, hooks, and virtual DOM rendering</td>
    </tr>
    <tr>
      <td><b>Build Engine</b></td>
      <td><b>Vite 8</b></td>
      <td><img src="https://img.shields.io/badge/Vite-8.1-646CFF?style=flat-square&logo=vite&logoColor=FFD62E" /></td>
      <td>Lightning-fast bundling, ES modules, and instant HMR</td>
    </tr>
    <tr>
      <td><b>State Container</b></td>
      <td><b>Redux Toolkit</b></td>
      <td><img src="https://img.shields.io/badge/Redux_Toolkit-2.12-764ABC?style=flat-square&logo=redux&logoColor=white" /></td>
      <td>Global favorites state and synchronized storage middleware</td>
    </tr>
    <tr>
      <td><b>Routing</b></td>
      <td><b>React Router v7</b></td>
      <td><img src="https://img.shields.io/badge/React_Router-v7.18-CA4245?style=flat-square&logo=react-router&logoColor=white" /></td>
      <td>SPA routing, URL parameters, and auth guards</td>
    </tr>
    <tr>
      <td><b>HTTP Client</b></td>
      <td><b>Axios</b></td>
      <td><img src="https://img.shields.io/badge/Axios-1.18-5A29E4?style=flat-square&logo=axios&logoColor=white" /></td>
      <td>Promise-based HTTP client with baseURL configuration</td>
    </tr>
    <tr>
      <td><b>Mock Server</b></td>
      <td><b>JSON Server</b></td>
      <td><img src="https://img.shields.io/badge/JSON_Server-0.17-080808?style=flat-square&logo=json&logoColor=white" /></td>
      <td>Local REST API mock backend serving <code>db.json</code></td>
    </tr>
    <tr>
      <td><b>Icon Library</b></td>
      <td><b>Lucide React</b></td>
      <td><img src="https://img.shields.io/badge/Lucide_React-F56565?style=flat-square&logo=lucide&logoColor=white" /></td>
      <td>Clean, accessible, tree-shakable SVG UI icons</td>
    </tr>
    <tr>
      <td><b>Hosting</b></td>
      <td><b>Vercel</b></td>
      <td><img src="https://img.shields.io/badge/Vercel-Deployed-000000?style=flat-square&logo=vercel&logoColor=white" /></td>
      <td>Automated CI/CD deployment with SPA URL rewriting</td>
    </tr>
  </tbody>
</table>

<div align="center">

<img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/header-banner.svg" width="100%" alt="Library Management Banner" />

<br/>

[![Back to Repository](https://img.shields.io/badge/%E2%86%A9%EF%B8%8E_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Nivedreddy6/LibraryManagement)
[![Live Demo](https://img.shields.io/badge/%E2%96%B2_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://library-management-six-silk.vercel.app)
[![API Endpoint](https://img.shields.io/badge/📡_REST_API-MY_JSON_SERVER-080808?style=for-the-badge&logo=json&logoColor=61DAFB)](https://my-json-server.typicode.com/Nivedreddy6/LibraryManagement)

</div>

---

> [!TIP]
> **🚀 Live Web Application**: Experience the full live application in production on [**library-management-six-silk.vercel.app**](https://library-management-six-silk.vercel.app).

---

## 🧭 Documentation Matrix

<table>
  <tr>
    <td width="50%" style="padding: 6px; border: none;">
      <a href="Getting-Started">
        <img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/card-getting-started.svg" width="100%" alt="Getting Started Guide" />
      </a>
    </td>
    <td width="50%" style="padding: 6px; border: none;">
      <a href="Architecture-and-Tech-Stack">
        <img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/card-architecture.svg" width="100%" alt="Architecture &amp; Tech Stack" />
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%" style="padding: 6px; border: none;">
      <a href="Features-Guide">
        <img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/card-features.svg" width="100%" alt="Features Guide" />
      </a>
    </td>
    <td width="50%" style="padding: 6px; border: none;">
      <a href="API-Documentation">
        <img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/card-api.svg" width="100%" alt="API Documentation" />
      </a>
    </td>
  </tr>
</table>

---

## 🌟 Core Capabilities Overview

| Feature | Description | Status | Powered By |
| :--- | :--- | :---: | :--- |
| **📖 Catalog & Details** | Rich book cards with covers, metadata, ratings, shelf location | ✅ Active | React 19 + Lucide Icons |
| **🔍 Dynamic Filtering** | Instant search, genre filtering, budget tiers, rating sorting | ✅ Active | Client State Engine |
| **❤️ Redux Favorites** | Global bookmarks stored in Redux & synced to `localStorage` | ✅ Active | Redux Toolkit |
| **➕ CRUD Management** | Create, view, update, and delete books via REST API | ✅ Active | Axios + JSON Server |
| **🔐 Route Protection** | Protected routes restricting management actions to auth users | ✅ Active | React Router DOM v7 |
| **☁️ Edge Deployment** | Continuous deployment with client-side SPA routing rules | ✅ Active | Vercel Platform |

---

## 🏛️ System Architecture

```mermaid
graph TD
    Client[👤 User Browser] --> UI[⚛️ React 19 Frontend]
    UI -->|State Actions| Redux[📦 Redux Toolkit Store]
    Redux <-->|Auto-Sync| LocalStorage[(💾 LocalStorage Favorites)]
    UI -->|Route Guards| Router[🚦 React Router DOM v7]
    UI -->|HTTP Requests| Axios[⚡ Axios API Client]
    
    subgraph Data Layer
        Axios -->|Local DEV: localhost:3000| DevAPI[(🗄️ JSON Server db.json)]
        Axios -->|Production Vercel| LiveAPI[(☁️ My JSON Server Cloud)]
    end
```

---

## ⚡ Quick Start

```bash
# 1. Clone repository
git clone https://github.com/Nivedreddy6/LibraryManagement.git
cd LibraryManagement

# 2. Install dependencies
npm install

# 3. Start Mock REST API (Terminal 1)
npm run server

# 4. Start Vite Frontend (Terminal 2)
npm run dev
```

👉 Visit the **[[Getting Started\|Getting-Started]]** guide for complete instructions.

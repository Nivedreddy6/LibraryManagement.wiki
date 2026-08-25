<div align="center">

<img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/header-banner.svg" width="100%" alt="Library Management Banner" />

<br/>

[![Back to Repository](https://img.shields.io/badge/%E2%86%A9%EF%B8%8E_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Nivedreddy6/LibraryManagement)
[![Live Demo](https://img.shields.io/badge/%E2%96%B2_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://library-management-six-silk.vercel.app)
[![API Endpoint](https://img.shields.io/badge/📡_REST_API-MY_JSON_SERVER-080808?style=for-the-badge&logo=json&logoColor=61DAFB)](https://my-json-server.typicode.com/Nivedreddy6/LibraryManagement)

<br/><br/>

</div>

---

> [!TIP]
> **🚀 Live Web Application**: Experience the full live application in production on [**library-management-six-silk.vercel.app**](https://library-management-six-silk.vercel.app).

---

## 🗺️ Documentation Matrix

Explore the comprehensive guides and architecture specifications:

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🚀 <a href="Getting-Started">Getting Started</a></h3>
      <p>System prerequisites, repository cloning, running the local mock API server, and Vite dev server.</p>
      <ul>
        <li><a href="Getting-Started#-system-prerequisites">Prerequisites & System Setup</a></li>
        <li><a href="Getting-Started#-running-the-local-development-environment">Run Mock API + Vite Dev</a></li>
        <li><a href="Getting-Started#-npm-script-reference">NPM CLI Command Matrix</a></li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🏗️ <a href="Architecture-and-Tech-Stack">Architecture & Tech Stack</a></h3>
      <p>High-level system design, Redux Toolkit favorites state lifecycle, and React Router v7 routes.</p>
      <ul>
        <li><a href="Architecture-and-Tech-Stack#-system-architecture">Interactive Architecture Diagram</a></li>
        <li><a href="Architecture-and-Tech-Stack#1-global-state-management-redux-toolkit">Redux LocalStorage Sync</a></li>
        <li><a href="Architecture-and-Tech-Stack#-complete-technology-matrix">Full Technology Matrix</a></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>✨ <a href="Features-Guide">Features & Capabilities</a></h3>
      <p>Instant search filtering, multi-category selection, budget tiers, and full CRUD operations.</p>
      <ul>
        <li><a href="Features-Guide#-1-interactive-book-catalog">Interactive Book Catalog & Details</a></li>
        <li><a href="Features-Guide#-2-real-time-search--multi-filtering">Multi-faceted Filter Engine</a></li>
        <li><a href="Features-Guide#-3-redux-favorites-system">Persistent Redux Favorites</a></li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>📡 <a href="API-Documentation">API Documentation</a></h3>
      <p>RESTful API contracts, JSON schemas for books and users, and configured Axios service layer.</p>
      <ul>
        <li><a href="API-Documentation#-endpoints-summary">REST Endpoints Matrix</a></li>
        <li><a href="API-Documentation#-book-object-model-books">Book & User JSON Schemas</a></li>
        <li><a href="API-Documentation#-frontend-api-client-srcservicesapijs">Axios Client Integration</a></li>
      </ul>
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
        Axios -->|Production Vercel| ProdAPI[(☁️ My JSON Server Cloud)]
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

<div align="center">

[![Back to Repository](https://img.shields.io/badge/%E2%86%A9%EF%B8%8E_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Nivedreddy6/LibraryManagement)
[![Live Demo](https://img.shields.io/badge/%E2%96%B2_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://library-management-six-silk.vercel.app)
[![API Endpoint](https://img.shields.io/badge/REST_API-MY_JSON_SERVER-080808?style=for-the-badge&logo=json&logoColor=white)](https://my-json-server.typicode.com/Nivedreddy6/LibraryManagement)

<br />

# 📚 Library Management System
### *Next-Generation Book Discovery, Cataloging & Management Platform*

<p align="center">
  A state-of-the-art Single Page Application built with <b>React 19</b>, <b>Vite</b>, <b>Redux Toolkit</b>, and <b>React Router v7</b> featuring dynamic live search, multi-genre filtering, bookmarking persistence, and RESTful API integration.
</p>

<!-- Tech Stack Badges -->
<p align="center">
  <img src="https://img.shields.io/badge/React-19.2-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Vite-8.1-646CFF?style=flat-square&logo=vite&logoColor=FFD62E" alt="Vite" />
  <img src="https://img.shields.io/badge/Redux_Toolkit-2.12-764ABC?style=flat-square&logo=redux&logoColor=white" alt="Redux Toolkit" />
  <img src="https://img.shields.io/badge/React_Router-v7.18-CA4245?style=flat-square&logo=react-router&logoColor=white" alt="React Router" />
  <img src="https://img.shields.io/badge/Axios-1.18-5A29E4?style=flat-square&logo=axios&logoColor=white" alt="Axios" />
  <img src="https://img.shields.io/badge/JSON_Server-0.17-080808?style=flat-square&logo=json&logoColor=white" alt="JSON Server" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License" />
</p>

</div>

---

> [!TIP]
> **Quick Access**: Check out the live application on Vercel at [library-management-six-silk.vercel.app](https://library-management-six-silk.vercel.app) or explore the mock REST API at [my-json-server.typicode.com/Nivedreddy6/LibraryManagement](https://my-json-server.typicode.com/Nivedreddy6/LibraryManagement).

---

## 🗺️ Documentation Matrix

Explore the complete technical and developer documentation for the project:

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🚀 <a href="Getting-Started">Getting Started</a></h3>
      <p>Quick start guide, prerequisites, step-by-step installation, running local mock servers, and development workflows.</p>
      <ul>
        <li><a href="Getting-Started#-system-prerequisites">Prerequisites & Requirements</a></li>
        <li><a href="Getting-Started#-running-the-application-locally">Running Locally with Mock API</a></li>
        <li><a href="Getting-Started#-available-npm-scripts">Available NPM Scripts</a></li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🏗️ <a href="Architecture-and-Tech-Stack">Architecture & Stack</a></h3>
      <p>In-depth architectural breakdown, state flow, routing design, component hierarchy, and design system tokens.</p>
      <ul>
        <li><a href="Architecture-and-Tech-Stack#-core-architectural-components">Redux State Architecture</a></li>
        <li><a href="Architecture-and-Tech-Stack#2-client-side-routing-react-router-dom-v7">Protected Routes & Auth Guards</a></li>
        <li><a href="Architecture-and-Tech-Stack#-complete-tech-stack-reference">Full Technology Matrix</a></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>✨ <a href="Features-Guide">Features & Capabilities</a></h3>
      <p>Deep-dive into live catalog search, multi-category filters, budget tiers, persistent favorites, and CRUD actions.</p>
      <ul>
        <li><a href="Features-Guide#1--book-catalog--exploration">Book Catalog & Deep Details</a></li>
        <li><a href="Features-Guide#2--advanced-dynamic-search--filtering">Multi-faceted Filter Engine</a></li>
        <li><a href="Features-Guide#3-️-favorites-system-redux-toolkit--localstorage">Redux LocalStorage Sync</a></li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>📡 <a href="API-Documentation">API Documentation</a></h3>
      <p>Detailed REST API endpoint documentation, data schemas for books and users, and Axios client usage examples.</p>
      <ul>
        <li><a href="API-Documentation#-endpoints-overview">Endpoints Summary Table</a></li>
        <li><a href="API-Documentation#-book-object-schema-books">Book JSON Schema & Data Models</a></li>
        <li><a href="API-Documentation#-axios-client-integration">Axios Service Layer Code</a></li>
      </ul>
    </td>
  </tr>
</table>

---

## 🌟 Core Highlights & Feature Showcase

```
  ┌───────────────────────┐   ┌───────────────────────┐   ┌───────────────────────┐
  │   ⚡ Modern Core      │   │   🔍 Smart Filtering  │   │   ❤️ Redux Favorites  │
  │   React 19 + Vite     │   │   Category, Budget &  │   │   Persistent Local-   │
  │   Instant HMR Engine  │   │   Live Rating Sorts   │   │   Storage Synced      │
  └───────────────────────┘   └───────────────────────┘   └───────────────────────┘
  ┌───────────────────────┐   ┌───────────────────────┐   ┌───────────────────────┐
  │   ➕ Full CRUD Engine │   │   🔐 Protected Routes │   │   🌐 Cloud Deployment │
  │   Add, Edit, Delete   │   │   Simulated Auth with │   │   Vercel + My JSON    │
  │   & View Book Details │   │   Protected Guards    │   │   Server Continuous   │
  └───────────────────────┘   └───────────────────────┘   └───────────────────────┘
```

---

## 🏛️ System Data Flow

```mermaid
graph TD
    User([👤 User Browser]) -->|Interacts| UI[⚛️ React 19 Frontend]
    UI -->|Dispatches Actions| Redux[📦 Redux Toolkit Store]
    Redux <-->|Auto-Sync| Storage[(💾 LocalStorage Favorites)]
    UI -->|Guards Navigation| Router[🚦 React Router DOM v7]
    UI -->|Async HTTP Requests| Axios[⚡ Axios API Client]
    
    subgraph Environments
        Axios -->|Local DEV: localhost:3000| LocalDB[(🗄️ json-server db.json)]
        Axios -->|Production Vercel| LiveAPI[(☁️ My JSON Server Cloud)]
    end
```

---

## ⚡ 60-Second Quick Start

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

> [!NOTE]
> For advanced configuration, environment variables, and production builds, see the **[[Getting Started|Getting-Started]]** guide.

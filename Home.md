[![Back to Repository](https://img.shields.io/badge/%E2%86%A9%EF%B8%8E_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Nivedreddy6/LibraryManagement) [![Live App](https://img.shields.io/badge/%E2%96%B2_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://library-management-six-silk.vercel.app)

# 📚 Welcome to the LibraryManagement Wiki

Welcome to the official documentation and technical wiki for **LibraryManagement**, a modern full-stack React web application designed for exploring, cataloging, bookmarking, and managing books with Redux Toolkit, React Router v7, and RESTful APIs.

---

## 🧭 Wiki Documentation Index

| Page | Description |
| :--- | :--- |
| 🚀 **[[Getting Started\|Getting-Started]]** | Prerequisites, step-by-step installation, and local development |
| 🏗️ **[[Architecture & Tech Stack\|Architecture-and-Tech-Stack]]** | Architectural patterns, state flow, routing design, and technologies |
| ✨ **[[Features Guide\|Features-Guide]]** | Catalog search, dynamic filters, Redux favorites, and CRUD actions |
| 📡 **[[API Documentation\|API-Documentation]]** | Endpoints schema, request/response models for `/books` and `/users` |
| 🚀 **[[Deployment & CI/CD\|Deployment-and-CI-CD]]** | Vercel production hosting, SPA rewrites, and live mock API integration |

---

## 🌐 Live Environments & Quick Links

- **🚀 Live Application (Vercel)**: [https://library-management-six-silk.vercel.app](https://library-management-six-silk.vercel.app)
- **🗄️ Live Mock REST API (My JSON Server)**: [https://my-json-server.typicode.com/Nivedreddy6/LibraryManagement](https://my-json-server.typicode.com/Nivedreddy6/LibraryManagement)
  - 📚 **Books Endpoint**: `https://my-json-server.typicode.com/Nivedreddy6/LibraryManagement/books`
  - 👤 **Users Endpoint**: `https://my-json-server.typicode.com/Nivedreddy6/LibraryManagement/users`
- **💻 Source Code**: [GitHub Repository](https://github.com/Nivedreddy6/LibraryManagement)

---

## 🌟 Key Capabilities

- **📖 Complete Book Catalog**: Browse a wide array of curated books with cover images, descriptions, shelf locations, loan periods, and ratings.
- **🔍 Instant Search & Multi-Filter**: Real-time filtering by keyword, genre category, budget/value tier, and ascending/descending rating sorts.
- **❤️ Global Favorites with Persistence**: Manage book favorites using Redux Toolkit with automated synchronization to browser `localStorage`.
- **➕ Full CRUD Operations**: Seamlessly create, view, modify, and delete books via RESTful API calls.
- **🔐 Auth & Route Guards**: Protected management routes with simulated user authentication workflows.

---

## 🏗️ High-Level System Architecture

```
[ Client Browser (SPA) ]
        │
        ├──► React 19 UI & Pages (Home, Books, Details, Favorites, Auth)
        ├──► Redux Store (favoriteSlice + localStorage Sync)
        ├──► React Router DOM v7 (Public Routes & ProtectedRoute Guard)
        └──► Axios API Layer (Base URL switching: DEV vs PROD)
                 │
                 ├──► [ Local Dev: json-server @ http://127.0.0.1:3000 ]
                 └──► [ Production: My JSON Server (GitHub Synced) ]
```

---

## ⚡ Quick Start Command

```bash
git clone https://github.com/Nivedreddy6/LibraryManagement.git
cd LibraryManagement
npm install
npm run server  # Terminal 1: Starts mock API on http://127.0.0.1:3000
npm run dev     # Terminal 2: Starts frontend on http://localhost:5173
```

👉 For more in-depth instructions, visit the **[[Getting Started\|Getting-Started]]** guide.

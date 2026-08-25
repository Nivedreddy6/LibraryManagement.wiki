# 📚 Welcome to the LibraryManagement Wiki

Welcome to the official documentation and technical wiki for **LibraryManagement**, a full-stack React web application designed for exploring, cataloging, bookmarking, and managing books with Redux Toolkit, React Router v7, and a RESTful API.

---

## 🧭 Wiki Navigation

| Section | Description |
| :--- | :--- |
| 🚀 **[Getting Started](#-getting-started-quick-start)** | Prerequisites, local setup, and running both mock API & frontend |
| 🏗️ **[Architecture & Tech Stack](#-technology-stack--architecture)** | Core frameworks, tools, state management, and routing structure |
| 🌟 **[Key Features](#-core-features)** | Search, filtering, CRUD operations, Redux favorites, and auth |
| 📡 **[API & Data Services](#-api--data-endpoints)** | Endpoints schema and local `json-server` / live My JSON Server details |
| 📁 **[Project Structure](#-project-directory-overview)** | Directory layout and component organization |

---

## 🌐 Live Environments

- **🚀 Live Web Application**: [https://library-management-six-silk.vercel.app](https://library-management-six-silk.vercel.app)
- **🗄️ Live REST API**: [https://my-json-server.typicode.com/Nivedreddy6/LibraryManagement](https://my-json-server.typicode.com/Nivedreddy6/LibraryManagement)
  - **Books**: `https://my-json-server.typicode.com/Nivedreddy6/LibraryManagement/books`
  - **Users**: `https://my-json-server.typicode.com/Nivedreddy6/LibraryManagement/users`

---

## 🌟 Core Features

- **📖 Book Catalog & Details**: Complete book discovery with cover imagery, author info, genre tags, shelf location, loan durations, and ratings.
- **🔍 Multi-faceted Filtering & Live Search**:
  - Real-time search query filtering.
  - Multi-category selection (Computer Science, Sci-Fi, Self-Help, etc.).
  - Budget/Value filtering (Low, Medium, High).
  - Rating sorting (Ascending / Descending).
- **❤️ Persistent Favorites**: Global bookmark state managed via Redux Toolkit with automated `localStorage` persistence.
- **➕ CRUD Management**: Add new books, update metadata, view details, or delete records.
- **🔐 User Authentication**: Route guards (`ProtectedRoute`) protecting management actions with login, registration, and session simulation.

---

## 🏗️ Technology Stack & Architecture


[![Back to Repository](https://img.shields.io/badge/%E2%86%A9%EF%B8%8E_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Nivedreddy6/LibraryManagement) [![Live App](https://img.shields.io/badge/%E2%96%B2_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://library-management-six-silk.vercel.app)

# 🚀 Getting Started Guide

This guide provides step-by-step instructions to get the **Library Management System** running on your local development machine.

---

## 📋 System Prerequisites

Ensure you have the following software installed on your machine:

- **Node.js**: `v18.0.0` or higher (Recommended: LTS `v20.x` or `v22.x`)
- **npm**: `v9.0.0` or higher (comes bundled with Node.js)
- **Git**: Installed and configured

Check versions in your terminal:
```bash
node -v
npm -v
git --version
```

---

## 📥 Installation

### 1. Clone the Repository
```bash
git clone https://github.com/Nivedreddy6/LibraryManagement.git
cd LibraryManagement
```

### 2. Install Project Dependencies
```bash
npm install
```

This installs all dependencies including React 19, Vite, Redux Toolkit, React Router DOM v7, Axios, Lucide React, and JSON Server.

---

## 🏃‍♂️ Running the Application Locally

The project consists of two components:
1. **Mock REST API Server** (`json-server`)
2. **Frontend Client** (Vite Dev Server)

### Step 1: Start Mock API Server (Terminal 1)
```bash
npm run server
```
- **Port**: `http://127.0.0.1:3000`
- **Data Source**: Watches `db.json` for live read/write operations.

### Step 2: Start Vite Dev Server (Terminal 2)
```bash
npm run dev
```
- **Port**: `http://localhost:5173`
- Open your browser and navigate to `http://localhost:5173`.

---

## ⚙️ Environment Variables (Optional)

By default, the application detects development mode (`import.meta.env.DEV`) and connects to `http://localhost:3000`.

To override the API URL manually, create a `.env` file in the root directory:
```env
VITE_API_BASE_URL=http://localhost:3000
```

---

## 🛠️ Available NPM Scripts

| Command | Action |
| :--- | :--- |
| `npm run dev` | Starts the Vite development server with Hot Module Replacement (HMR) |
| `npm run server` | Starts JSON Server on port 3000 watching `db.json` |
| `npm run build` | Compiles and builds the production bundle into `/dist` |
| `npm run preview` | Locally previews the production build |
| `npm run lint` | Runs the Oxlint linter for lightning-fast static code analysis |

---

## 🧪 Testing API Connectivity

Verify that the local mock API is active:
```bash
curl http://localhost:3000/books
curl http://localhost:3000/users
```

<div align="center">

[![Back to Repository](https://img.shields.io/badge/%E2%86%A9%EF%B8%8E_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Nivedreddy6/LibraryManagement)
[![Live Demo](https://img.shields.io/badge/%E2%96%B2_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://library-management-six-silk.vercel.app)

# 🚀 Getting Started & Local Setup

</div>

---

## 📋 System Prerequisites

Ensure you have the following installed on your machine before getting started:

| Requirement | Minimum Version | Recommended Version | Verification Command |
| :--- | :--- | :--- | :--- |
| **Node.js** | `v18.0.0` | `v20.x` or `v22.x` (LTS) | `node -v` |
| **npm** | `v9.0.0` | `v10.x` | `npm -v` |
| **Git** | `v2.30.0` | Latest | `git --version` |

---

## 📥 Step-by-Step Installation

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Nivedreddy6/LibraryManagement.git
cd LibraryManagement
```

### 2️⃣ Install Dependencies
```bash
npm install
```

> [!NOTE]
> This command installs all required frontend and development packages: React 19, Vite, Redux Toolkit, React Router DOM v7, Axios, Lucide React, and JSON Server.

---

## 🏃‍♂️ Running the Local Development Environment

The system relies on two processes running simultaneously:

```
┌─────────────────────────────────────────────────────────────┐
│                    Terminal 1: JSON Server                  │
│   $ npm run server ──► http://127.0.0.1:3000                │
└─────────────────────────────────────────────────────────────┘
                               ▲
                               │ REST API Requests
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                    Terminal 2: Vite Dev Server              │
│   $ npm run dev    ──► http://localhost:5173                │
└─────────────────────────────────────────────────────────────┘
```

### Step 1: Start Mock API Server (Terminal 1)
```bash
npm run server
```
- **Local Endpoint**: `http://127.0.0.1:3000`
- **Database File**: `db.json` (auto-watched for updates)

### Step 2: Start Vite Frontend Server (Terminal 2)
```bash
npm run dev
```
- **Local Application URL**: `http://localhost:5173`

---

## ⚙️ Environment Configuration

| Variable | Default Value | Description |
| :--- | :--- | :--- |
| `VITE_API_BASE_URL` | `http://localhost:3000` | Target REST API Base URL |

To customize, create a `.env` file at the root:
```env
VITE_API_BASE_URL=http://localhost:3000
```

---

## 🛠️ NPM Script Reference

| Command | Action | Description |
| :--- | :--- | :--- |
| `npm run dev` | Dev Server | Runs Vite with Hot Module Replacement (HMR) |
| `npm run server` | Mock API | Starts JSON Server watching `db.json` on port 3000 |
| `npm run build` | Production Build | Compiles optimized production bundle into `/dist` |
| `npm run preview` | Preview Build | Locally tests the production `/dist` bundle |
| `npm run lint` | Code Quality | Executes Oxlint Rust-based linter for syntax checks |

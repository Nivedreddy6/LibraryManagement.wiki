<div align="center">

<img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/banner-getting-started.svg" width="100%" alt="Getting Started Banner" />

<br/>

<a href="https://github.com/Nivedreddy6/LibraryManagement">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=650&height=40&lines=1.+Check+Node.js+and+npm+Prerequisites;2.+Clone+Repository+%26+Run+npm+install;3.+Start+Mock+API+on+port+3000;4.+Launch+Vite+Dev+Server+at+localhost%3A5173" alt="Typing Animation" />
</a>

<br/>

[![Back to Repository](https://img.shields.io/badge/%E2%86%A9%EF%B8%8E_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Nivedreddy6/LibraryManagement)
[![Live Demo](https://img.shields.io/badge/%E2%96%B2_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://library-management-six-silk.vercel.app)

</div>

---

## 📋 System Prerequisites

<table>
  <thead>
    <tr>
      <th>Tool</th>
      <th>Minimum</th>
      <th>Recommended</th>
      <th>Check Command</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Node.js</b></td>
      <td><code>&gt;= 18.0.0</code></td>
      <td><code>v20.x</code> / <code>v22.x</code> (LTS)</td>
      <td><code>node -v</code></td>
      <td><img src="https://img.shields.io/badge/Required-✓-059669?style=flat-square" /></td>
    </tr>
    <tr>
      <td><b>npm</b></td>
      <td><code>&gt;= 9.0.0</code></td>
      <td><code>v10.x</code>+</td>
      <td><code>npm -v</code></td>
      <td><img src="https://img.shields.io/badge/Required-✓-059669?style=flat-square" /></td>
    </tr>
    <tr>
      <td><b>Git</b></td>
      <td><code>&gt;= 2.30.0</code></td>
      <td>Latest Release</td>
      <td><code>git --version</code></td>
      <td><img src="https://img.shields.io/badge/Required-✓-059669?style=flat-square" /></td>
    </tr>
  </tbody>
</table>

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
> All core libraries (`react@19`, `vite@8`, `@reduxjs/toolkit`, `react-router-dom@7`, `axios`, `lucide-react`, `json-server`) will be automatically installed and linked.

---

## 🏃‍♂️ Running the Local Development Environment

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

### Step 1: Start Mock REST API Server (Terminal 1)
```bash
npm run server
```
- **Port**: `http://127.0.0.1:3000`
- **Database**: Watches `db.json` with live updates and persistence.

### Step 2: Start Vite Dev Server (Terminal 2)
```bash
npm run dev
```
- **Local Application URL**: `http://localhost:5173`

---

## ⚙️ Environment Configuration

| Variable | Default Value | Purpose |
| :--- | :--- | :--- |
| `VITE_API_BASE_URL` | `http://localhost:3000` | Target REST API Base URL |

To customize, create a `.env` file at the root:
```env
VITE_API_BASE_URL=http://localhost:3000
```

---

## 🛠️ Available NPM Scripts

<table>
  <thead>
    <tr>
      <th>Command</th>
      <th>Target</th>
      <th>Badge</th>
      <th>Action Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>npm run dev</code></td>
      <td>Frontend</td>
      <td><img src="https://img.shields.io/badge/Vite-Dev_Server-646CFF?style=flat-square&logo=vite&logoColor=white" /></td>
      <td>Starts development server with sub-millisecond Hot Module Replacement (HMR)</td>
    </tr>
    <tr>
      <td><code>npm run server</code></td>
      <td>Backend</td>
      <td><img src="https://img.shields.io/badge/JSON_Server-Mock_API-080808?style=flat-square&logo=json&logoColor=white" /></td>
      <td>Runs local mock REST API server watching <code>db.json</code> on port 3000</td>
    </tr>
    <tr>
      <td><code>npm run build</code></td>
      <td>Production</td>
      <td><img src="https://img.shields.io/badge/Build-Optimized_Dist-059669?style=flat-square" /></td>
      <td>Compiles and minifies production bundle into <code>/dist</code></td>
    </tr>
    <tr>
      <td><code>npm run preview</code></td>
      <td>Testing</td>
      <td><img src="https://img.shields.io/badge/Preview-Local_Test-7c3aed?style=flat-square" /></td>
      <td>Locally serves and previews the production build</td>
    </tr>
    <tr>
      <td><code>npm run lint</code></td>
      <td>Quality</td>
      <td><img src="https://img.shields.io/badge/Oxlint-Code_Check-F38020?style=flat-square&logo=rust&logoColor=white" /></td>
      <td>Runs Rust-powered Oxlint linter for code health</td>
    </tr>
  </tbody>
</table>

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
  <tr>
    <td width="33%" align="center" bgcolor="#0d1117">
      <br/>
      <img src="https://img.shields.io/badge/NODE.JS-v20+_LTS-339933?style=for-the-badge&logo=node.js&logoColor=white" />
      <h4>🟢 JavaScript Runtime</h4>
      <p align="center"><code>node -v</code> (v18.0+ required)</p>
      <img src="https://img.shields.io/badge/Status-Verified_✓-059669?style=flat-square" />
      <br/><br/>
    </td>
    <td width="33%" align="center" bgcolor="#0d1117">
      <br/>
      <img src="https://img.shields.io/badge/NPM-v9+_CLI-CB3837?style=for-the-badge&logo=npm&logoColor=white" />
      <h4>🔴 Package Manager</h4>
      <p align="center"><code>npm -v</code> (v9.0+ required)</p>
      <img src="https://img.shields.io/badge/Status-Verified_✓-059669?style=flat-square" />
      <br/><br/>
    </td>
    <td width="33%" align="center" bgcolor="#0d1117">
      <br/>
      <img src="https://img.shields.io/badge/GIT-VCS_CLI-F05032?style=for-the-badge&logo=git&logoColor=white" />
      <h4>🟠 Version Control</h4>
      <p align="center"><code>git --version</code> (v2.30+ required)</p>
      <img src="https://img.shields.io/badge/Status-Verified_✓-059669?style=flat-square" />
      <br/><br/>
    </td>
  </tr>
</table>

---

## 📥 Step-by-Step Installation

<img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/step1-clone.svg" width="100%" alt="Step 1" />

```bash
git clone https://github.com/Nivedreddy6/LibraryManagement.git
cd LibraryManagement
```

<br/>

<img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/step2-install.svg" width="100%" alt="Step 2" />

```bash
npm install
```

<p align="center">
  <img src="https://img.shields.io/badge/React-19.2-20232A?style=flat-square&logo=react" />
  <img src="https://img.shields.io/badge/Vite-8.1-646CFF?style=flat-square&logo=vite" />
  <img src="https://img.shields.io/badge/Redux_Toolkit-2.12-764ABC?style=flat-square&logo=redux" />
  <img src="https://img.shields.io/badge/React_Router-v7-CA4245?style=flat-square&logo=react-router" />
  <img src="https://img.shields.io/badge/Axios-1.18-5A29E4?style=flat-square&logo=axios" />
  <img src="https://img.shields.io/badge/JSON_Server-0.17-080808?style=flat-square&logo=json" />
</p>

---

## 🏃‍♂️ Running the Local Development Environment

<img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/step3-server.svg" width="100%" alt="Step 3" />

```bash
# Terminal 1: Launch JSON Server REST API
npm run server
```

> [!TIP]
> **Mock API Status**: Runs locally on `http://127.0.0.1:3000`. Watching `db.json` with immediate live updates and persistent write capability.

<br/>

<img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/step4-frontend.svg" width="100%" alt="Step 4" />

```bash
# Terminal 2: Launch Vite Development Server
npm run dev
```

> [!IMPORTANT]
> **Web App Status**: Open your browser at [**http://localhost:5173**](http://localhost:5173) to interact with the full client UI.

---

## 🔄 Dual-Service Execution Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#1e293b', 'primaryTextColor': '#38bdf8', 'primaryBorderColor': '#38bdf8', 'lineColor': '#a855f7', 'secondaryColor': '#064e3b', 'tertiaryColor': '#4c0519'}}}%%
flowchart LR
    T1[💻 Terminal 1: npm run server] -->|Hosts REST API| API[(🗄️ JSON Server @ :3000)]
    T2[💻 Terminal 2: npm run dev] -->|Hosts React Frontend| Vite[⚡ Vite Dev @ :5173]
    Vite <-->|Live HTTP Requests| API
    User([👤 Developer]) -->|Opens Browser| Vite
```

---

## 🛠️ NPM Script Reference & CLI Commands

<table>
  <tr>
    <td width="50%" align="center" bgcolor="#0d1117">
      <br/>
      <img src="https://img.shields.io/badge/DEV_SERVER-Vite_8-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
      <br/><br/>
      <h4>⚡ <code>npm run dev</code></h4>
      <p align="left">Launches Vite development server with instant Hot Module Replacement (HMR) at <code>http://localhost:5173</code>.</p>
      <img src="https://img.shields.io/badge/Target-Frontend-646CFF?style=flat-square" />
      <br/><br/>
    </td>
    <td width="50%" align="center" bgcolor="#0d1117">
      <br/>
      <img src="https://img.shields.io/badge/MOCK_API-JSON_Server-059669?style=for-the-badge&logo=json&logoColor=white" />
      <br/><br/>
      <h4>🗄️ <code>npm run server</code></h4>
      <p align="left">Spins up local mock REST API server watching <code>db.json</code> on <code>http://127.0.0.1:3000</code> with full CRUD persistence.</p>
      <img src="https://img.shields.io/badge/Target-Backend_REST-059669?style=flat-square" />
      <br/><br/>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" bgcolor="#0d1117">
      <br/>
      <img src="https://img.shields.io/badge/PRODUCTION-Build_Dist-7c3aed?style=for-the-badge&logo=esbuild&logoColor=white" />
      <br/><br/>
      <h4>📦 <code>npm run build</code></h4>
      <p align="left">Compiles, tree-shakes, and generates minified static production assets into the <code>/dist</code> folder.</p>
      <img src="https://img.shields.io/badge/Target-Production_Bundle-7c3aed?style=flat-square" />
      <br/><br/>
    </td>
    <td width="50%" align="center" bgcolor="#0d1117">
      <br/>
      <img src="https://img.shields.io/badge/TESTING-Preview_Build-0284c7?style=for-the-badge&logo=vercel&logoColor=white" />
      <br/><br/>
      <h4>🔍 <code>npm run preview</code></h4>
      <p align="left">Runs a local static server to test and inspect the compiled production build prior to cloud deployment.</p>
      <img src="https://img.shields.io/badge/Target-Local_Staging-0284c7?style=flat-square" />
      <br/><br/>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center" bgcolor="#0d1117">
      <br/>
      <img src="https://img.shields.io/badge/CODE_QUALITY-Oxlint_Rust-ea580c?style=for-the-badge&logo=rust&logoColor=white" />
      <br/><br/>
      <h4>🦀 <code>npm run lint</code></h4>
      <p align="center">Executes the ultra-fast Rust-powered Oxlint static analyzer to ensure zero syntax errors and optimal performance.</p>
      <img src="https://img.shields.io/badge/Target-Quality_&_Linter-ea580c?style=flat-square" />
      <br/><br/>
    </td>
  </tr>
</table>

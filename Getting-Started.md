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

## 🛠️ NPM Script Reference

<table>
  <thead>
    <tr>
      <th>Command</th>
      <th>Role</th>
      <th>Service Badge</th>
      <th>Description</th>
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
      <td>Runs Rust-powered Oxlint linter for zero syntax defects</td>
    </tr>
  </tbody>
</table>

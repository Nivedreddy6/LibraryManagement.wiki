<div align="center">

[![Back to Repository](https://img.shields.io/badge/%E2%86%A9%EF%B8%8E_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Nivedreddy6/LibraryManagement)
[![Live Demo](https://img.shields.io/badge/%E2%96%B2_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://library-management-six-silk.vercel.app)

# 🚀 Deployment & Continuous Delivery

</div>

---

## 🌐 Production Architecture

```
  ┌───────────────────────────────────────────────────────────┐
  │                 Vercel Global Edge Network                │
  │   - Automated Git Deployments on push to 'main'           │
  │   - SPA Rewrites via vercel.json                          │
  │   - SSL / HTTPS by default                                │
  └─────────────────────────────┬─────────────────────────────┘
                                │
                                ▼
  ┌───────────────────────────────────────────────────────────┐
  │                 My JSON Server (REST API)                 │
  │   - Synced with db.json in GitHub repo                    │
  │   - Full mock REST API endpoints                          │
  └───────────────────────────────────────────────────────────┘
```

---

## ⚡ Vercel SPA Routing Configuration

To enable client-side navigation with React Router without 404 errors on page reload, `vercel.json` rewrites all incoming routes to `index.html`:

```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

---

## 📦 Production Build Pipeline

```bash
# Compile and optimize production assets
npm run build

# Preview build locally before pushing
npm run preview
```

<div align="center">

<img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/banner-deployment.svg" width="100%" alt="Deployment Banner" />

<br/>

<a href="https://github.com/Nivedreddy6/LibraryManagement">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=3000&pause=1000&color=FFFFFF&center=true&vCenter=true&width=650&height=40&lines=Automated+Vercel+Git+CI%2FCD+Pipeline;Client-Side+SPA+Routing+with+vercel.json;Live+My+JSON+Server+REST+API+Sync;Optimized+Vite+Production+Asset+Bundling" alt="Typing Animation" />
</a>

<br/>

[![Back to Repository](https://img.shields.io/badge/%E2%86%A9%EF%B8%8E_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Nivedreddy6/LibraryManagement)
[![Live Demo](https://img.shields.io/badge/%E2%96%B2_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://library-management-six-silk.vercel.app)

</div>

---

## 🌐 Production Cloud Architecture

<img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/card-deployment-flow.svg" width="100%" alt="Production Deployment Flow" />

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
# 1. Compile and optimize production assets into /dist
npm run build

# 2. Preview build locally before pushing
npm run preview
```

> [!TIP]
> **Zero Downtime**: Pushing commits to GitHub's `main` branch automatically triggers Vercel edge deployment builds and synchronizes mock REST data via My JSON Server.

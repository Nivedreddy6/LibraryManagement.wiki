# 🚀 Deployment & CI/CD Guide

This guide details how the **Library Management System** is built, configured, and deployed for production.

---

## 🌐 Production Architecture

- **Frontend Hosting**: [Vercel](https://vercel.com/)
- **Live Mock API**: [My JSON Server](https://my-json-server.typicode.com/)
- **Repository Source**: [GitHub - Nivedreddy6/LibraryManagement](https://github.com/Nivedreddy6/LibraryManagement)

---

## ⚡ Vercel Deployment Configuration

Because this application is a Single Page Application (SPA) using client-side routing via React Router DOM, URL rewrites are required so direct sub-route visits (e.g. `/books`, `/favorites`) resolve to `index.html`.

### `vercel.json` Configuration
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

## 📦 Building for Production

To create an optimized production bundle locally:

```bash
# Generate production bundle in /dist
npm run build

# Preview production build locally
npm run preview
```

The output artifacts in `dist/` are minified, tree-shaken, and ready for deployment on any static CDN or hosting provider.

---

## 🔄 My JSON Server Integration

The production frontend automatically points to My JSON Server when built for production:
- Source data is directly synchronized from the `db.json` file in the GitHub repository's main branch.
- Any updates pushed to `db.json` on GitHub are instantly reflected in the live mock API.

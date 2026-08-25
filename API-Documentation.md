<div align="center">

<img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/banner-api.svg" width="100%" alt="API Reference Banner" />

<br/>

<a href="https://github.com/Nivedreddy6/LibraryManagement">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=3000&pause=1000&color=F43F5E&center=true&vCenter=true&width=650&height=40&lines=GET+%2Fbooks+-+Full+Book+Catalog+Collection;POST+%2Fbooks+-+Create+New+Library+Record;PUT+%2Fbooks%2F%3Aid+-+Update+Book+Metadata;GET+%2Fusers+-+Simulated+Auth+Database" alt="Typing Animation" />
</a>

<br/>

[![Back to Repository](https://img.shields.io/badge/%E2%86%A9%EF%B8%8E_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Nivedreddy6/LibraryManagement)
[![Live Demo](https://img.shields.io/badge/%E2%96%B2_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://library-management-six-silk.vercel.app)

</div>

---

## 🌐 Endpoints Summary & Authentication Matrix

<img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/card-api-endpoints.svg" width="100%" alt="API Endpoints Matrix" />

---

## 📚 Book Object Schema (`/books`)

```json
{
  "id": "1",
  "title": "Clean Code",
  "author": "Robert C. Martin",
  "category": "Computer Science",
  "shelf": "A-12",
  "loanDuration": "14 Days",
  "rating": 4.8,
  "budget": "High",
  "coverImage": "https://images.unsplash.com/photo-1532012164546-f432f2e37273?auto=format&fit=crop&q=80&w=600",
  "highlights": "A handbook of agile software craftsmanship focusing on writing readable and maintainable code."
}
```

---

## ⚡ Axios Client Service Pattern

```javascript
// src/services/api.js
import axios from "axios";

const API_BASE_URL =
  import.meta.env.VITE_API_BASE_URL ||
  (import.meta.env.DEV
    ? "http://localhost:3000"
    : "https://my-json-server.typicode.com/Nivedreddy6/LibraryManagement");

const api = axios.create({ baseURL: API_BASE_URL });
export default api;
```

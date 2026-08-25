<div align="center">

[![Back to Repository](https://img.shields.io/badge/%E2%86%A9%EF%B8%8E_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Nivedreddy6/LibraryManagement)
[![Live Demo](https://img.shields.io/badge/%E2%96%B2_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://library-management-six-silk.vercel.app)

# 📡 REST API & Schema Reference

</div>

---

## 🌐 Endpoints Summary

| Method | Route | Description | Auth Guarded |
| :--- | :--- | :--- | :---: |
| `GET` | `/books` | Retrieve list of all library books | ❌ |
| `GET` | `/books/:id` | Retrieve single book details by ID | ❌ |
| `POST` | `/books` | Create a new book record | ✅ |
| `PUT` | `/books/:id` | Update an existing book record | ✅ |
| `DELETE` | `/books/:id` | Remove a book record by ID | ✅ |
| `GET` | `/users` | Retrieve registered users list | ❌ |
| `POST` | `/users` | Register a new user | ❌ |

---

## 📚 Book Object Model (`/books`)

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

## 👤 User Model (`/users`)

```json
{
  "id": "1",
  "name": "Jane Doe",
  "email": "jane@example.com",
  "password": "user_password"
}
```

---

## ⚡ Frontend API Client (`src/services/api.js`)

```javascript
import axios from "axios";

const API_BASE_URL =
  import.meta.env.VITE_API_BASE_URL ||
  (import.meta.env.DEV
    ? "http://localhost:3000"
    : "https://my-json-server.typicode.com/Nivedreddy6/LibraryManagement");

const api = axios.create({
  baseURL: API_BASE_URL
});

export default api;
```

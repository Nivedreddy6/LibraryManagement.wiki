[![Back to Repository](https://img.shields.io/badge/%E2%86%A9%EF%B8%8E_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Nivedreddy6/LibraryManagement) [![Live App](https://img.shields.io/badge/%E2%96%B2_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://library-management-six-silk.vercel.app)

# 📡 API Documentation & Schema

The **Library Management System** communicates with a RESTful API powered by `json-server` in development and **My JSON Server** in production.

---

## 🌐 Endpoints Overview

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `GET` | `/books` | Retrieve array of all books | No |
| `GET` | `/books/:id` | Retrieve single book by ID | No |
| `POST` | `/books` | Create a new book entry | Yes |
| `PUT` / `PATCH` | `/books/:id` | Update existing book entry | Yes |
| `DELETE` | `/books/:id` | Delete book entry | Yes |
| `GET` | `/users` | List registered users | No |
| `POST` | `/users` | Register a new user | No |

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

### Field Descriptions

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `id` | `string` / `number` | Auto | Unique identifier for the book |
| `title` | `string` | Yes | Title of the book |
| `author` | `string` | Yes | Author or primary contributor |
| `category` | `string` | Yes | Genre / field (e.g., Computer Science, Sci-Fi) |
| `shelf` | `string` | No | Physical location in the library |
| `loanDuration` | `string` | No | Allowable loan period (e.g., "14 Days") |
| `rating` | `number` | No | Reader rating score (1.0 to 5.0) |
| `budget` | `string` | No | Cost/value tier (`Low`, `Medium`, `High`) |
| `coverImage` | `string` (URL) | No | Cover image URL |
| `highlights` | `string` | No | Short synopsis or key summary points |

---

## 👤 User Object Schema (`/users`)

```json
{
  "id": "1",
  "name": "Jane Doe",
  "email": "jane@example.com",
  "password": "hashed_or_plain_password"
}
```

---

## 💻 Axios Client Integration

All frontend requests use the configured Axios singleton in `src/services/api.js`:

```javascript
import api from "../services/api";

// Example: Fetch all books
export const fetchBooks = async () => {
  const response = await api.get("/books");
  return response.data;
};

// Example: Create a new book
export const createBook = async (bookData) => {
  const response = await api.post("/books", bookData);
  return response.data;
};
```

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

<table>
  <thead>
    <tr>
      <th>HTTP Method</th>
      <th>Endpoint Route</th>
      <th>Resource Description</th>
      <th>Auth Guard Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="https://img.shields.io/badge/HTTP_GET-0284c7?style=for-the-badge" /></td>
      <td><code>/books</code></td>
      <td>Retrieve list of all library books in catalog</td>
      <td><img src="https://img.shields.io/badge/Access-Public_✓-059669?style=flat-square" /></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/HTTP_GET-0284c7?style=for-the-badge" /></td>
      <td><code>/books/:id</code></td>
      <td>Retrieve single book details and synopsis by ID</td>
      <td><img src="https://img.shields.io/badge/Access-Public_✓-059669?style=flat-square" /></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/HTTP_POST-059669?style=for-the-badge" /></td>
      <td><code>/books</code></td>
      <td>Create and persist a new book entry record</td>
      <td><img src="https://img.shields.io/badge/Access-Auth_Required-dc2626?style=flat-square" /></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/HTTP_PUT-d97706?style=for-the-badge" /></td>
      <td><code>/books/:id</code></td>
      <td>Update and overwrite an existing book record</td>
      <td><img src="https://img.shields.io/badge/Access-Auth_Required-dc2626?style=flat-square" /></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/HTTP_DELETE-dc2626?style=for-the-badge" /></td>
      <td><code>/books/:id</code></td>
      <td>Permanently remove a book record by ID</td>
      <td><img src="https://img.shields.io/badge/Access-Auth_Required-dc2626?style=flat-square" /></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/HTTP_GET-0284c7?style=for-the-badge" /></td>
      <td><code>/users</code></td>
      <td>Retrieve list of registered users</td>
      <td><img src="https://img.shields.io/badge/Access-Public_✓-059669?style=flat-square" /></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/HTTP_POST-059669?style=for-the-badge" /></td>
      <td><code>/users</code></td>
      <td>Register a new user account</td>
      <td><img src="https://img.shields.io/badge/Access-Public_✓-059669?style=flat-square" /></td>
    </tr>
  </tbody>
</table>

---

## 📚 Book Object Schema (`/books`)

<table>
  <tr>
    <td width="50%" bgcolor="#0d1117" style="padding: 16px; border-radius: 8px;">
      <img src="https://img.shields.io/badge/MODEL-Book_JSON_Schema-0284c7?style=for-the-badge&logo=json&logoColor=white" />
      <br/><br/>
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
  "coverImage": "https://images.unsplash.com/...",
  "highlights": "Handbook of craftsmanship..."
}
```
    </td>
    <td width="50%" bgcolor="#0d1117" style="padding: 16px; border-radius: 8px;">
      <img src="https://img.shields.io/badge/SCHEMA-Field_Descriptors-7c3aed?style=for-the-badge&logo=graphql&logoColor=white" />
      <br/><br/>
      <table>
        <tr>
          <td bgcolor="#161b22"><code>title</code></td>
          <td bgcolor="#161b22"><code>string</code> (Required) Book title</td>
        </tr>
        <tr>
          <td bgcolor="#161b22"><code>author</code></td>
          <td bgcolor="#161b22"><code>string</code> (Required) Primary author</td>
        </tr>
        <tr>
          <td bgcolor="#161b22"><code>category</code></td>
          <td bgcolor="#161b22"><code>string</code> (Required) Genre topic</td>
        </tr>
        <tr>
          <td bgcolor="#161b22"><code>shelf</code></td>
          <td bgcolor="#161b22"><code>string</code> Physical shelf coordinates</td>
        </tr>
        <tr>
          <td bgcolor="#161b22"><code>rating</code></td>
          <td bgcolor="#161b22"><code>number</code> Reader star score (1.0 - 5.0)</td>
        </tr>
      </table>
    </td>
  </tr>
</table>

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

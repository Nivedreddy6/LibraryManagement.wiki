<div align="center">

<img src="https://raw.githubusercontent.com/wiki/Nivedreddy6/LibraryManagement/images/banner-features.svg" width="100%" alt="Features Guide Banner" />

<br/>

<a href="https://github.com/Nivedreddy6/LibraryManagement">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=3000&pause=1000&color=34D399&center=true&vCenter=true&width=650&height=40&lines=Dynamic+Live+Search+%26+Multi-Genre+Filters;One-Click+Redux+Bookmarking+with+Persistence;Full+CRUD+Lifecycle+for+Library+Books;Protected+Auth+Guards+for+Admin+Actions" alt="Typing Animation" />
</a>

<br/>

[![Back to Repository](https://img.shields.io/badge/%E2%86%A9%EF%B8%8E_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Nivedreddy6/LibraryManagement)
[![Live Demo](https://img.shields.io/badge/%E2%96%B2_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://library-management-six-silk.vercel.app)

</div>

---

## 📖 1. Interactive Book Catalog & Detail View

<table>
  <tr>
    <td width="50%" bgcolor="#0d1117" style="padding: 16px; border-radius: 8px;">
      <img src="https://img.shields.io/badge/VIEW-Catalog_Grid-0284c7?style=for-the-badge&logo=react" />
      <br/><br/>
      <h4>🎴 Book Cards &amp; Grid View</h4>
      <p>
        <img src="https://img.shields.io/badge/Meta-Cover_Artwork-0284c7?style=flat-square" />
        <img src="https://img.shields.io/badge/Meta-Genre_Category-7c3aed?style=flat-square" />
        <img src="https://img.shields.io/badge/Meta-Shelf_Location-059669?style=flat-square" />
        <img src="https://img.shields.io/badge/Meta-Star_Rating-eab308?style=flat-square" />
      </p>
      <p>Displays all library books in an ultra-responsive CSS grid with instant visual cards, rating stars, and one-click bookmarking.</p>
    </td>
    <td width="50%" bgcolor="#0d1117" style="padding: 16px; border-radius: 8px;">
      <img src="https://img.shields.io/badge/VIEW-Deep_Details-7c3aed?style=for-the-badge&logo=readme" />
      <br/><br/>
      <h4>🔍 Detailed Book View (<code>/books/:id</code>)</h4>
      <p>
        <img src="https://img.shields.io/badge/Details-Loan_Duration-0284c7?style=flat-square" />
        <img src="https://img.shields.io/badge/Details-Full_Synopsis-7c3aed?style=flat-square" />
        <img src="https://img.shields.io/badge/Details-Author_Bio-059669?style=flat-square" />
      </p>
      <p>Comprehensive overview displaying extended book synopsis, borrower loan duration, and full metadata details.</p>
    </td>
  </tr>
</table>

---

## 🔍 2. Real-Time Search & Multi-Filter Engine

<table>
  <tr>
    <td colspan="2" bgcolor="#0d1117" style="padding: 16px; border-radius: 8px;">
      <img src="https://img.shields.io/badge/ENGINE-Multi_Filter_Engine-059669?style=for-the-badge&logo=speedtest&logoColor=white" />
      <br/><br/>
      <table>
        <tr>
          <td width="25%" bgcolor="#161b22"><b>Live Title Search</b></td>
          <td bgcolor="#161b22"><img src="https://img.shields.io/badge/Query-Real_Time_Search-0284c7?style=flat-square" /> Case-insensitive instant title substring matching</td>
        </tr>
        <tr>
          <td bgcolor="#161b22"><b>Genre Filter</b></td>
          <td bgcolor="#161b22">
            <img src="https://img.shields.io/badge/Genre-Computer_Science-646CFF?style=flat-square" />
            <img src="https://img.shields.io/badge/Genre-Software_Eng-7c3aed?style=flat-square" />
            <img src="https://img.shields.io/badge/Genre-Sci_Fi-059669?style=flat-square" />
            <img src="https://img.shields.io/badge/Genre-Self_Help-eab308?style=flat-square" />
          </td>
        </tr>
        <tr>
          <td bgcolor="#161b22"><b>Budget / Tier</b></td>
          <td bgcolor="#161b22">
            <img src="https://img.shields.io/badge/Tier-Low-059669?style=flat-square" />
            <img src="https://img.shields.io/badge/Tier-Medium-eab308?style=flat-square" />
            <img src="https://img.shields.io/badge/Tier-High-dc2626?style=flat-square" />
          </td>
        </tr>
        <tr>
          <td bgcolor="#161b22"><b>Rating Sorter</b></td>
          <td bgcolor="#161b22"><img src="https://img.shields.io/badge/Sort-Highest_First-0284c7?style=flat-square" /> <img src="https://img.shields.io/badge/Sort-Lowest_First-7c3aed?style=flat-square" /> Instant rating sorting</td>
        </tr>
      </table>
    </td>
  </tr>
</table>

---

## ❤️ 3. Redux Favorites System & Persistence

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#1e293b', 'primaryTextColor': '#f472b6', 'primaryBorderColor': '#db2777', 'lineColor': '#f472b6', 'secondaryColor': '#064e3b', 'tertiaryColor': '#4c0519'}}}%%
sequenceDiagram
    participant U as 👤 User
    participant C as 🎴 BookCard
    participant R as 📦 Redux Store (favoriteSlice)
    participant LS as 💾 LocalStorage

    U->>C: Click Favorite Heart (❤️)
    C->>R: dispatch(addToFavorites(book))
    R->>R: Update State array
    R->>LS: localStorage.setItem("favorites", JSON.stringify(items))
    R-->>C: UI Heart Icon Glows Active
```

---

## ➕ 4. Full CRUD Book Management

<table>
  <thead>
    <tr>
      <th>Action</th>
      <th>Method Badge</th>
      <th>Endpoint Route</th>
      <th>Operation Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>View Catalog</b></td>
      <td><img src="https://img.shields.io/badge/HTTP_GET-0284c7?style=for-the-badge" /></td>
      <td><code>/books</code></td>
      <td>Loads book listings with pagination and filter support</td>
    </tr>
    <tr>
      <td><b>Inspect Details</b></td>
      <td><img src="https://img.shields.io/badge/HTTP_GET-0284c7?style=for-the-badge" /></td>
      <td><code>/books/:id</code></td>
      <td>Loads comprehensive single book entity</td>
    </tr>
    <tr>
      <td><b>Add New Book</b></td>
      <td><img src="https://img.shields.io/badge/HTTP_POST-059669?style=for-the-badge" /></td>
      <td><code>/books</code></td>
      <td>Protected form with category tags and image URL support</td>
    </tr>
    <tr>
      <td><b>Edit Book</b></td>
      <td><img src="https://img.shields.io/badge/HTTP_PUT-d97706?style=for-the-badge" /></td>
      <td><code>/books/:id</code></td>
      <td>Modifies existing metadata and shelf coordinates</td>
    </tr>
    <tr>
      <td><b>Delete Book</b></td>
      <td><img src="https://img.shields.io/badge/HTTP_DELETE-dc2626?style=for-the-badge" /></td>
      <td><code>/books/:id</code></td>
      <td>Removes records with immediate UI synchronization</td>
    </tr>
  </tbody>
</table>

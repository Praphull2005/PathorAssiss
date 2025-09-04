# 🛒 Mini Dashboard Web Application

A **responsive mini dashboard** built with **Next.js, React.js, ShadCN/UI, and TailwindCSS**.  
It integrates with [Fake Store API](https://fakestoreapi.com/) (or [MockAPI.io](https://mockapi.io/)) to simulate a production-ready task involving **clean UI, state management, and async logic**.

---

## ✨ Features

### 📄 Pages & Routes
- `/` – Home page with a short introduction and a button to go to the dashboard.
- `/dashboard` – Main dashboard that:
  - Fetches and displays products.
  - Product cards (using **ShadCN/UI**) show:
    - **Title**
    - **Image**
    - **Price**
    - **Category**
- `/product/[id]` – Product details page:
  - Title, image, price, description, category.
- `/cart` – Cart page:
  - Shows selected products with remove option.

---

### ⚡ Functionality
- ✅ Pagination or infinite scroll (**10+ items per page**).
- ✅ Filter by category (dropdown with **ShadCN/UI**).
- ✅ Search bar to filter products by title.
- ✅ Basic **cart logic**:
  - Add/Remove products.
  - Cart badge with **total items + price**.

---

### 🎨 UI & UX
- Fully responsive (mobile + desktop).
- **ShadCN/UI** used for:
  - Cards
  - Dropdowns
  - Inputs
  - Buttons
  - Modals
- Styled with **TailwindCSS**.

---

### 🎁 Bonus (Optional)
- ➕ Form to **add a new product** (mocked, no real API write).
- 🧩 Global state with **Context API** or **Zustand** (instead of prop drilling).
- ⏳ Loading & error states for API.

---

## 🛠️ Tech Stack
- [Next.js (App Router)](https://nextjs.org/)
- [React.js (Hooks)](https://react.dev/)
- [TailwindCSS](https://tailwindcss.com/)
- [ShadCN/UI](https://ui.shadcn.com/)
- [Fake Store API](https://fakestoreapi.com/) or [MockAPI.io](https://mockapi.io/)
- Fetch / Axios for API calls  
- **No backend required**

---

## 📦 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/mini-dashboard.git
   cd mini-dashboard

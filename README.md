# ShopDrop — Mini E-Commerce 🛍️

A fully client-side mini e-commerce web app built with **pure HTML, CSS, and JavaScript** — no frameworks, no build tools, no server required. Just open the file in a browser and start shopping.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🛒 **Shopping Cart** | Add/remove products, adjust quantities with +/− buttons |
| ❤️ **Wishlist** | Save products for later with a heart button |
| 🔍 **Live Search** | Instant search across product names and descriptions |
| 🗂️ **Category Filter** | Filter by Electronics, Fashion, Home, Kitchen, Sports, Books, Beauty, Stationery |
| 💰 **Sort Options** | Sort by Price (Low→High, High→Low), Top Rated, or Name A–Z |
| ✕ **Clear Filters** | Reset all filters in one click |
| 🔎 **Product Detail Modal** | Click any product for a full-screen detail popup |
| 🔐 **Google OAuth Simulation** | Sign in with a simulated Google account picker |
| 👤 **User Avatar & Dropdown** | User menu with name, email, and sign-out option |
| 💾 **Persistent Storage** | Cart, wishlist, and login state saved in `localStorage` |
| 🛒 **Animated Cart Badge** | Badge bumps/scales on every item add |
| 📱 **Responsive Design** | Works on mobile, tablet, and desktop |
| 🖼️ **AI Product Images** | Product images generated via Pollinations AI |
| ✨ **Skeleton Loader** | Shimmer animation while product images load |

---

## 📸 Pages

- **Shop** — Browse all 20 products across 8 categories with search, filter & sort
- **Wishlist** — View all heart-saved products in one place
- **Cart** — Manage quantities, see order summary, and proceed to checkout
- **Account** — Sign in via simulated Google OAuth popup

---

## 🚀 Getting Started

No installation, no server, no Node.js needed.

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/shopdrop.git
   ```

2. **Open the file in any browser**
   ```
   Double-click shopdrop-v3.html
   ```

Done! ✅ The app loads instantly with 20 pre-loaded products.

---

## 🗂️ Project Structure

```
shopdrop/
├── shopdrop-v3.html   # The entire app — HTML + CSS + JS in one file
├── README.md          # This file
└── .gitignore         # Git ignore rules
```

Everything is in one self-contained file:
- **CSS** — inside `<style>` with CSS variables, Grid, Flexbox, and animations
- **HTML** — semantic markup for 4 pages (Shop, Wishlist, Cart, Account)
- **JavaScript** — all logic in `<script>` (filtering, cart, wishlist, modal, auth)

---

## 🛠️ Built With

- **HTML5** — semantic page structure
- **CSS3** — CSS variables, Grid, Flexbox, keyframe animations, skeleton loaders
- **Vanilla JavaScript** — zero dependencies, zero frameworks
- **localStorage API** — persists cart, wishlist, and user session
- **Pollinations AI** — generates real product images from text prompts
- **Google Fonts** — [Cormorant Garamond](https://fonts.google.com/specimen/Cormorant+Garamond) + [DM Sans](https://fonts.google.com/specimen/DM+Sans)

---

## 📦 Product Catalogue

20 products across 8 categories, each with a name, price, rating, description, and AI-generated image:

| Category | Products |
|---|---|
| 🔌 Electronics | Headphones, Keyboard, Speaker, Smartwatch, Charger |
| 👔 Fashion | Polo Shirt, Hoodie, Leather Wallet |
| 🏠 Home | Desk Lamp, Throw Blanket, Scented Candles |
| 🍳 Kitchen | Cutting Board Set, French Press, Fry Pan |
| 🏃 Sports | Yoga Mat, Running Shoes |
| 📚 Books | JavaScript: The Good Parts, Clean Code |
| 💄 Beauty | Vitamin C Face Serum |
| ✏️ Stationery | Hardcover Notebook A5 |

---

## 🎨 Design Highlights

- **Color palette** — warm cream background (`#faf9f6`) with deep navy ink (`#111118`) and bold crimson accent (`#c0392b`)
- **Typography** — editorial `Cormorant Garamond` for headings, clean `DM Sans` for UI
- **Animations** — staggered `fadeUp` card entrance, cart badge scale bump, hover lift on cards
- **Modal** — smooth scale+fade product detail popup with image, description, and actions
- **Image loading** — shimmer skeleton placeholder while AI images load

---

## 🔐 Authentication (Simulated)

The Google Sign-In is a UI simulation only — no real OAuth is connected. Clicking "Continue with Google" opens a mock account picker with three demo accounts. Login state is saved to `localStorage`.

> This is a frontend-only project. No data is sent to any server.

---

## 🔮 Possible Future Enhancements

- [ ] Real backend with Node.js + Express + MongoDB
- [ ] Actual Google OAuth / Firebase Authentication
- [ ] Order history page
- [ ] Product reviews and ratings
- [ ] Checkout flow with address and payment form
- [ ] Admin dashboard to manage products
- [ ] Dark mode toggle

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

> Made with ❤️ — ShopDrop brings a premium shopping experience to a single HTML file.

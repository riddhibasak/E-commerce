# 🛒 RedStore — Full-Stack E-Commerce Application

A complete, production-ready e-commerce web application built with **Express.js** (backend) and **Vanilla HTML/CSS/JS** (frontend).

---

## 📁 Project Structure

```
redstore/
├── backend/
│   ├── server.js        ← Express REST API (all routes)
│   ├── db.json          ← Auto-generated file-based database
│   └── package.json
├── frontend/
│   ├── index.html       ← Homepage (hero, products, testimonials)
│   ├── products.html    ← All products (filter, sort, search, paginate)
│   ├── products-details.html ← Single product (gallery, sizes, reviews)
│   ├── cart.html        ← Cart + coupon + checkout + order placement
│   ├── account.html     ← Login / Register / Dashboard / Orders / Wishlist
│   ├── contact.html     ← Contact team + message form
│   ├── about.html       ← About page with animated stats
│   ├── style.css        ← Full design system (CSS variables, responsive)
│   └── app.js           ← Shared JS: API client, cart, auth, navbar
└── README.md
```

---

## 🚀 Getting Started

### 1. Install Dependencies
```bash
cd backend
npm install
```

### 2. Start the Backend Server
```bash
npm start
# OR for auto-reload during development:
npm run dev
```
Server runs at: **http://localhost:5000**

### 3. Open the Frontend
Open `frontend/index.html` in your browser — OR visit **http://localhost:5000** (the server also serves the frontend).

> **Tip:** For the best experience, serve via the backend (`http://localhost:5000`) so all API calls work without CORS issues.

---

## 🔌 API Endpoints

### Products
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/products` | List products (filter, sort, search, paginate) |
| GET | `/api/products/featured` | Featured & bestseller products |
| GET | `/api/products/categories` | Category list with counts |
| GET | `/api/products/:id` | Single product + related + reviews |

**Query params for `/api/products`:**
- `category` — filter by category (tshirts, shoes, pants, watches, accessories)
- `search` — text search in product name
- `sort` — `price_asc`, `price_desc`, `rating`, `popularity`
- `minPrice`, `maxPrice` — price range filter
- `page`, `limit` — pagination

### Authentication
| Method | Route | Description |
|--------|-------|-------------|
| POST | `/api/users/register` | Create new account |
| POST | `/api/users/login` | Login and get JWT token |
| GET | `/api/users/profile` | Get profile + orders (🔒 auth required) |
| PUT | `/api/users/profile` | Update username/password (🔒) |

### Cart & Orders
| Method | Route | Description |
|--------|-------|-------------|
| POST | `/api/cart/validate` | Validate cart items, get totals |
| POST | `/api/cart/coupon` | Apply coupon code |
| POST | `/api/orders` | Place order (🔒) |
| GET | `/api/orders` | Get user's orders (🔒) |
| GET | `/api/orders/:id` | Single order details (🔒) |

### Wishlist
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/users/wishlist` | Get wishlist items (🔒) |
| POST | `/api/users/wishlist/:productId` | Toggle product in wishlist (🔒) |

### Other
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/search?q=` | Live product search suggestions |
| POST | `/api/products/:id/review` | Submit a review (🔒) |
| GET | `/api/contacts` | Store contacts |
| POST | `/api/contact/message` | Send contact message |
| GET | `/api/stats` | Store statistics |

> 🔒 = Requires `Authorization: Bearer <token>` header

---

## 🎁 Coupon Codes (Built-in)
| Code | Discount |
|------|----------|
| `REDSTORE10` | 10% off |
| `SAVE20` | $20 off |
| `WELCOME15` | 15% off |

---

## ✨ Features

### Frontend
- ✅ Responsive design (mobile-first)
- ✅ Live product search with dropdown suggestions
- ✅ Skeleton loading screens
- ✅ Category filtering & price range filter
- ✅ Sort by price / rating / popularity
- ✅ Pagination
- ✅ Product gallery with thumbnail switcher
- ✅ Size & color variant selection
- ✅ Cart persisted in `localStorage`
- ✅ Cart badge with item count
- ✅ Coupon code validation
- ✅ Full checkout form with address
- ✅ Payment method selection (COD, Card, UPI, Netbanking)
- ✅ Order placement with confirmation
- ✅ Login / Register with JWT
- ✅ User dashboard with Orders, Wishlist, Profile tabs
- ✅ Password change
- ✅ Product reviews with star picker
- ✅ Toast notifications
- ✅ Animated number counters (About page)

### Backend
- ✅ RESTful Express API
- ✅ JWT authentication
- ✅ Bcrypt password hashing
- ✅ File-based JSON storage (zero config — no MongoDB needed)
- ✅ Input validation on all routes
- ✅ CORS enabled for frontend
- ✅ Serves frontend as static files
- ✅ Product dataset with 12 items
- ✅ Coupon system
- ✅ Order management with status tracking
- ✅ Wishlist toggle (add/remove)
- ✅ Review system per product

---

## 🔧 Upgrading to MongoDB (Optional)

Replace the `loadDB()` / `saveDB()` calls in `server.js` with Mongoose:

```js
// 1. npm install mongoose
// 2. mongoose.connect(process.env.MONGO_URI)
// 3. Create User, Order, Review schemas
// 4. Replace db.users.find() → User.find() etc.
```

Everything else stays the same — the API contract doesn't change.

---

## 💳 Adding Real Payments (Stripe)

```js
// 1. npm install stripe
// 2. In server.js, add:
const stripe = require('stripe')(process.env.STRIPE_SECRET_KEY);

// 3. Add /api/create-payment-intent endpoint
// 4. On frontend, load Stripe.js and confirm the payment
```

---

## 🌐 Deployment

**Backend (e.g. Render / Railway):**
```bash
# Set environment variables:
PORT=5000
JWT_SECRET=your_super_secret_key

# Start command:
node backend/server.js
```

**Frontend:** Can be deployed separately to Netlify/Vercel, just update `API_BASE` in `app.js`.

---

## 📦 Tech Stack
- **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+)
- **Backend:** Node.js, Express.js
- **Auth:** JWT + Bcrypt
- **Storage:** JSON file (upgradeable to MongoDB/PostgreSQL)
- **Fonts:** Poppins + Playfair Display (Google Fonts)
- **Icons:** Font Awesome 6

---

*Built with ❤️ for RedStore — 2026*

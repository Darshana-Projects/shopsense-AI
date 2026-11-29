# ShopSense AI 🛍️✨

### Smarter shopping, guided by AI.

**ShopSense AI** is a mobile-friendly e-commerce storefront prototype designed to make product discovery simpler through search, category browsing, wishlist and cart interactions, and an AI shopping assistant demo.

> **Project status:** Frontend prototype / demonstration. This repository does not yet contain a production backend, real AI integration, user accounts, orders, or payment processing.

## 👩‍💻 Created by

**Darshana**

## 🔗 Live Demo

[Open the ShopSense AI demo]
https://darshana-projects.github.io/shopsense-AI/

The demo link above points to the Claude Artifact preview. A GitHub Pages deployment can be added here after it is enabled for this repository.

## ✨ Features

- **Responsive storefront:** Layout adapts to mobile, tablet, and desktop screens.
- **Product search:** Search the sample product catalogue by product name or category.
- **Category browsing:** Browse eight sample categories:
  - Mobiles
  - Fashion
  - Home
  - Fitness
  - Audio
  - Watches
  - Beauty
  - Gaming
- **Product cards:** View sample product names, categories, prices, previous prices, ratings, review counts, and discount labels.
- **Wishlist interaction:** Add or remove products from the wishlist using the heart control.
- **Cart interaction:** Add products to the cart and see the cart item count.
- **AI shopping assistant demo:** Open the assistant and try suggested prompts. The current assistant response is a scripted preview, not a live AI service.
- **Mobile navigation:** Use the responsive navigation menu on smaller screens.

## 🧰 Technologies Used

- HTML5
- React 18
- JavaScript (JSX, transpiled in the browser with Babel Standalone)
- HTM-style React component approach is not used in this version; components are written in JSX.
- Tailwind CSS 3.4.17 (loaded from CDN)
- React DOM 18
- CDN-hosted libraries

## 📁 Project Structure

```text
shopsense-ai/
├── index.html      # Complete single-page React storefront prototype
└── README.md       # Project overview, features, setup, and documentation
```

### Inside `index.html`

The single HTML file contains the page layout, sample data, React components, and application state.

```text
index.html
├── HTML document and CDN dependencies
├── Inline icon definitions
├── Sample category and product data
├── Reusable UI components
│   ├── Icon
│   ├── IconButton
│   ├── Logo
│   └── SearchBar
├── Storefront components
│   ├── Navbar
│   ├── Hero
│   ├── CategoryGrid
│   └── FeaturedProducts
├── ProductCard
├── AssistantPanel
├── Footer
└── ShopSenseAI (main application)
```

## 🚀 How to Run

1. Download or clone this repository.
2. Open the `index.html` file in a modern web browser.
3. Keep an internet connection available because React, React DOM, Babel, and Tailwind CSS are loaded from CDNs.

No build command or package installation is required for this prototype.

## 🧪 Current Prototype Scope

The current version uses sample product data stored directly in the HTML file. Search, category filtering, wishlist, cart count, and the assistant preview run in the browser.

The following are **not implemented yet**:

- Real AI model/API connection
- Backend server and database
- Customer registration and login
- Seller registration and seller dashboard
- Admin dashboard and seller verification
- Persistent cart and wishlist storage
- Real product catalogue and inventory
- Checkout, payment gateway, and order management
- Shipping, delivery tracking, returns, and refunds

The cart and wishlist are temporary browser-session state and are not saved to a database.

## 🛣️ Future Development Roadmap

Planned improvements for future versions:

- Build backend APIs and database integration.
- Add secure customer and seller authentication.
- Create seller and admin dashboards.
- Connect a real AI shopping assistant.
- Add AI-powered product comparison and recommendation features.
- Implement persistent cart, wishlist, and order history.
- Integrate payment and shipping services in a properly tested environment.
- Add product images, verified reviews, and inventory management.
- Deploy the application as a complete web marketplace.

## 🤝 Contributions

Suggestions and feedback are welcome. Please open an issue to discuss a bug or feature idea before proposing major changes.

## 📌 Note

ShopSense AI is an independent learning and portfolio project prototype. Product names, prices, ratings, and review counts shown in the interface are sample/demo content and should not be treated as live offers or verified product information.

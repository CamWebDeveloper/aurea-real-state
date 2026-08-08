# AUREA Real Estate

A premium, fully responsive real estate website built with **vanilla HTML, CSS, and JavaScript** — no frameworks, no build step. Designed as a professional portfolio piece for a fictional luxury real estate agency based in Monterrey, Mexico.

**Slogan:** *"Conectando Personas con el Lugar Perfecto"* (Connecting People with the Perfect Place)

---

## ✨ Features

- **Property catalog** with advanced filters (city, type, price, bedrooms, bathrooms, surface, status), sorting, grid/list view toggle, and pagination
- **Individual property pages** with photo gallery, video embed, amenities, technical specs, embedded map, similar listings, and a **live mortgage calculator**
- **Landing pages** for Buy, Rent, and Invest, each with tailored content and filtered property listings
- **Blog** with category filtering and dynamic article pages
- **Favorites system** (localStorage-based, works across the whole site)
- **Simulated client account area** — registration, login, editable profile, saved favorites, request tracking, and custom property alerts (localStorage-based auth)
- **Simulated agent admin panel** — property management, client list, inquiry inbox, blog publishing, and simple stats dashboard (localStorage-based)
- **Fully validated forms** (contact, seller lead form, visit scheduling, newsletter) with inline error/success states
- **SEO-ready**: semantic HTML, Open Graph tags, JSON-LD schema (Organization, FAQPage), sitemap.xml, robots.txt
- **Accessibility**: skip links, visible focus states, aria-labels, reduced-motion support, semantic heading structure
- **Scroll-reveal animations**, lazy-loaded images, and smooth micro-interactions throughout

---

## 🗂 Project Structure

```
aurea-real-estate/
├── index.html, catalogo.html, propiedad.html, comprar.html, ...
├── css/
│   ├── variables.css      # design tokens (colors, type, spacing)
│   ├── base.css           # reset + global typography
│   ├── components.css     # buttons, cards, forms, badges...
│   ├── layout.css         # header, footer, hero, grids
│   └── pages.css          # page-specific styles
├── js/
│   ├── main.js             # header scroll, mobile nav, back-to-top
│   ├── data/
│   │   ├── propiedades.js  # mock property dataset
│   │   └── blog.js         # mock blog post dataset
│   └── modules/
│       ├── favoritos.js, filtros.js, calculadora.js
│       ├── validaciones.js, animaciones.js, landing.js
│       ├── blog.js, blog-post.js, propiedad-detalle.js
│       ├── auth.js, cuenta.js       # client account simulation
│       └── admin.js                 # admin panel simulation
├── assets/img/, assets/icons/, assets/video/
├── sitemap.xml
└── robots.txt
```

---

## 🚀 Getting Started

This is a static site — no build tools or dependencies required.

**Option 1 — Open directly:**
Double-click `index.html`. Most pages work out of the box.

**Option 2 — Local server (recommended):**
```bash
# Python
python3 -m http.server 8000

# Node
npx serve
```
Then open `http://localhost:8000`.

> A local server is recommended for the smoothest experience with relative paths and browser security policies around `localStorage`.

---

## ⚠️ Important Notes

- **This is a front-end-only demo.** The client login, registration, and admin panel are simulated entirely with `localStorage` — there is no real backend, database, or authentication security. **Do not reuse this auth pattern in production.**
- **Admin panel demo credentials:** `admin@aurea.com` / `admin123` (accessible via the "Acceso agentes" link in the footer)
- All properties, blog posts, team members, and testimonials are **mock/placeholder content**.
- Forms do not send real emails; submissions only show a simulated success state.

---

## 🛣 Not Included (Out of Scope for v1)

These were intentionally left out of this static build since they require a real backend:
- Multi-language / multi-currency support
- AI-based property recommendations
- Real CRM / email service integration
- Real authentication, sessions, and database-backed admin panel

---

## 🎨 Tech

HTML5 · CSS3 (custom properties, Grid, Flexbox) · Vanilla JavaScript (ES6+) · Google Fonts (Cormorant Garamond + Inter) · No frameworks, no build tools.

---

## 📄 License

This project is a portfolio/demo piece. Feel free to fork and adapt it for your own learning or portfolio use.

---
sync:
  type: doc
  layer: Website — Restaurant & Cafe
build:
  status: todo
  phase: 1
  priority: P0
  depends_on: []
  started_at: null
  completed_at: null
---

# Phase 1: Build Restaurant & Cafe Website

**Goal:** A complete, deployed restaurant website with all sections — hero banner, menu, about/story, photo gallery, reviews, reservations, contact & location. Mobile-first, semantic HTML, performance-optimised.

**PRD Reference:** `docs/01-planning/product-requirements/website-restaurant-prd.md`

---

## Build Path Detection

Detect your environment:

- **IDE Path** (Claude Code, Cursor, Codex) — you have filesystem access, can create files, run dev servers
- **Conversational Path** (Claude Desktop, Host Direct) — you have MCP tools, build in conversation, deploy via `host_app_upload`

Both paths produce the same output — a deployed website. Follow the instructions for your environment below.

---

## IDE Path

### 1. Project Setup

Create a single-page website project:

```
website-restaurant/
├── index.html          # Main page with all sections
├── styles.css          # All styles (mobile-first)
├── script.js           # Minimal JS (smooth scroll, mobile menu toggle, lightbox for gallery)
└── assets/             # Images and icons
    ├── hero.jpg            # Hero banner image (restaurant interior or signature dish)
    ├── gallery/            # Photo gallery images (optimised WebP/JPG)
    ├── favicon.svg         # Restaurant icon or monogram
    └── og-image.jpg        # Social sharing image (1200x630)
```

### 2. HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="[Restaurant Name] — [cuisine type] in [location]. Fresh, handcrafted dishes served with warmth.">
  <title>[Restaurant Name] — [Cuisine] in [City]</title>
  <link rel="icon" href="assets/favicon.svg" type="image/svg+xml">
  <meta property="og:title" content="[Restaurant Name] — [Cuisine] in [City]">
  <meta property="og:description" content="[One-line description of the restaurant]">
  <meta property="og:image" content="assets/og-image.jpg">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=DM+Sans:wght@400;500;600&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css">

  <!-- Structured Data: Restaurant + LocalBusiness -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Restaurant",
    "name": "[Restaurant Name]",
    "image": "[hero image URL]",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "[Street Address]",
      "addressLocality": "[City]",
      "addressRegion": "[State]",
      "postalCode": "[Postcode]",
      "addressCountry": "[Country Code]"
    },
    "telephone": "[Phone Number]",
    "url": "[Website URL]",
    "servesCuisine": "[Cuisine Type]",
    "priceRange": "[$$]",
    "openingHoursSpecification": [
      {
        "@type": "OpeningHoursSpecification",
        "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
        "opens": "11:00",
        "closes": "22:00"
      },
      {
        "@type": "OpeningHoursSpecification",
        "dayOfWeek": ["Saturday", "Sunday"],
        "opens": "09:00",
        "closes": "23:00"
      }
    ],
    "acceptsReservations": "True",
    "aggregateRating": {
      "@type": "AggregateRating",
      "ratingValue": "[4.8]",
      "reviewCount": "[120]"
    }
  }
  </script>
</head>
<body>
  <nav id="navbar"><!-- Sticky nav with logo + links + Reserve a Table CTA --></nav>
  <main>
    <section id="hero"><!-- Full-width hero banner with restaurant name, tagline, and CTA --></section>
    <section id="menu"><!-- Menu organised by category with prices and dietary indicators --></section>
    <section id="about"><!-- Restaurant story, chef, philosophy --></section>
    <section id="gallery"><!-- Photo gallery grid with lightbox --></section>
    <section id="reviews"><!-- Customer reviews and ratings --></section>
    <section id="reservations"><!-- Booking form or external booking link --></section>
    <section id="contact"><!-- Address, phone, hours, map, social links --></section>
  </main>
  <footer><!-- Copyright, quick links, social --></footer>

  <!-- Lightbox overlay (hidden by default) -->
  <div id="lightbox" class="lightbox" role="dialog" aria-label="Photo viewer" hidden>
    <button class="lightbox-close" aria-label="Close">&times;</button>
    <img class="lightbox-img" src="" alt="">
    <button class="lightbox-prev" aria-label="Previous">&lsaquo;</button>
    <button class="lightbox-next" aria-label="Next">&rsaquo;</button>
  </div>

  <script src="script.js"></script>
</body>
</html>
```

### 3. Build Sections

#### 3.1 Navigation

Sticky top nav bar. Starts transparent over the hero image, gains a solid background colour on scroll.

```html
<nav id="navbar" class="navbar">
  <div class="nav-inner container">
    <a href="#hero" class="nav-logo">[Restaurant Name]</a>
    <button class="nav-toggle" aria-label="Toggle menu" aria-expanded="false">
      <span class="hamburger"></span>
    </button>
    <ul class="nav-links">
      <li><a href="#menu">Menu</a></li>
      <li><a href="#about">Our Story</a></li>
      <li><a href="#gallery">Gallery</a></li>
      <li><a href="#reviews">Reviews</a></li>
      <li><a href="#contact">Visit</a></li>
      <li><a href="#reservations" class="nav-cta">Reserve a Table</a></li>
    </ul>
  </div>
</nav>
```

- On mobile, `nav-toggle` opens a slide-down or full-screen overlay with links.
- The CTA button ("Reserve a Table") uses the accent colour and stands out from other links.
- Nav logo uses the heading font at a display weight.

#### 3.2 Hero Banner (`#hero`)

Full viewport height with a background image — the restaurant interior, a signature dish, or an atmospheric shot.

```html
<section id="hero" class="hero">
  <div class="hero-overlay"></div>
  <div class="container hero-content">
    <p class="hero-eyebrow">[Cuisine Type] Restaurant</p>
    <h1 class="hero-title">[Restaurant Name]</h1>
    <p class="hero-subtitle">[Tagline — e.g., "Handcrafted Italian dishes in the heart of Melbourne"]</p>
    <div class="hero-actions">
      <a href="#menu" class="btn btn-primary">View Menu</a>
      <a href="#reservations" class="btn btn-secondary">Reserve a Table</a>
    </div>
  </div>
</section>
```

- Background image with a dark overlay (semi-transparent black) to ensure text readability.
- Large serif heading (Playfair Display) for elegance.
- Two CTA buttons: primary (View Menu) and secondary (Reserve a Table).
- On mobile, stack the buttons vertically.

#### 3.3 Menu (`#menu`)

The heart of a restaurant site. Organised by category with clear prices and dietary indicators.

```html
<section id="menu" class="menu">
  <div class="container">
    <h2 class="section-title">Our Menu</h2>
    <p class="section-subtitle">Fresh, seasonal ingredients prepared with care.</p>

    <!-- Menu Category Tabs -->
    <div class="menu-tabs" role="tablist" aria-label="Menu categories">
      <button class="menu-tab active" role="tab" data-category="starters" aria-selected="true">Starters</button>
      <button class="menu-tab" role="tab" data-category="mains">Mains</button>
      <button class="menu-tab" role="tab" data-category="desserts">Desserts</button>
      <button class="menu-tab" role="tab" data-category="drinks">Drinks</button>
    </div>

    <!-- Menu Items by Category -->
    <div class="menu-category" data-category="starters">
      <div class="menu-item">
        <div class="menu-item-header">
          <h3 class="menu-item-name">[Dish Name]</h3>
          <span class="menu-item-price">$[Price]</span>
        </div>
        <p class="menu-item-description">[Brief description of the dish, ingredients, preparation]</p>
        <div class="menu-item-tags">
          <span class="dietary-tag tag-veg">V</span>
          <span class="dietary-tag tag-gf">GF</span>
        </div>
      </div>
      <!-- Repeat for each item -->
    </div>
    <!-- Repeat for each category -->

    <!-- Dietary Legend -->
    <div class="dietary-legend">
      <span><span class="dietary-tag tag-veg">V</span> Vegetarian</span>
      <span><span class="dietary-tag tag-vegan">VG</span> Vegan</span>
      <span><span class="dietary-tag tag-gf">GF</span> Gluten Free</span>
      <span><span class="dietary-tag tag-df">DF</span> Dairy Free</span>
    </div>
  </div>
</section>
```

- **Tab navigation**: JS shows/hides categories based on active tab. On mobile, tabs scroll horizontally.
- **Menu item layout**: Name left-aligned, price right-aligned, connected by a dotted line or whitespace. Description below in muted text.
- **Dietary tags**: Small coloured badges (V = green, VG = darker green, GF = amber, DF = blue).
- **No images in the menu** — keep it clean and fast-loading. The gallery handles photos.

#### 3.4 About / Our Story (`#about`)

Two-column layout (image + text) on desktop, stacked on mobile.

```html
<section id="about" class="about">
  <div class="container about-grid">
    <div class="about-image">
      <img src="assets/chef.jpg" alt="[Chef Name] in the kitchen" loading="lazy">
    </div>
    <div class="about-content">
      <h2 class="section-title">Our Story</h2>
      <p class="about-text">[2-3 paragraphs about the restaurant — founding story, philosophy, the chef, what makes the food special, sourcing and ingredients]</p>
      <div class="about-signature">
        <p class="chef-name">[Chef Name]</p>
        <p class="chef-title">Head Chef & Founder</p>
      </div>
    </div>
  </div>
</section>
```

- Image should be warm and inviting — the chef at work, the team, or the restaurant interior.
- Text should feel personal and authentic. Use the serif heading font for warmth.
- Chef signature adds a personal touch.

#### 3.5 Photo Gallery (`#gallery`)

A grid of 8-12 photos showcasing the food, atmosphere, and team. Lightbox on click.

```html
<section id="gallery" class="gallery">
  <div class="container">
    <h2 class="section-title">Gallery</h2>
    <p class="section-subtitle">A taste of the experience.</p>

    <div class="gallery-grid">
      <div class="gallery-item" data-index="0">
        <img src="assets/gallery/photo-1.jpg" alt="[Descriptive alt text — e.g., Wood-fired margherita pizza on a rustic board]" loading="lazy">
      </div>
      <div class="gallery-item" data-index="1">
        <img src="assets/gallery/photo-2.jpg" alt="[Alt text]" loading="lazy">
      </div>
      <!-- Repeat for each photo (8-12 images) -->
    </div>
  </div>
</section>
```

- **Grid layout**: CSS Grid with varying sizes for visual interest. On mobile, 2 columns. On desktop, 3-4 columns with some items spanning 2 rows or 2 columns.
- **Lightbox**: Clicking any image opens it full-screen with prev/next navigation. Close on Escape, close button, or backdrop click.
- **Lazy loading**: All gallery images use `loading="lazy"`.
- **Alt text**: Every image must have descriptive alt text (not just "photo 1").

#### 3.6 Reviews (`#reviews`)

Display 3-6 customer reviews with star ratings.

```html
<section id="reviews" class="reviews">
  <div class="container">
    <h2 class="section-title">What Our Guests Say</h2>

    <div class="reviews-overall">
      <div class="overall-rating">
        <span class="rating-number">[4.8]</span>
        <div class="stars" aria-label="4.8 out of 5 stars">
          <!-- 5 star SVG icons, filled/empty based on rating -->
        </div>
        <span class="review-count">[120]+ reviews on Google</span>
      </div>
    </div>

    <div class="reviews-grid">
      <blockquote class="review-card">
        <div class="review-stars" aria-label="5 out of 5 stars"><!-- Star icons --></div>
        <p class="review-text">"[Review text — 1-3 sentences]"</p>
        <footer class="review-author">
          <cite>[Reviewer Name]</cite>
          <span class="review-source">Google Reviews</span>
        </footer>
      </blockquote>
      <!-- Repeat for 3-6 reviews -->
    </div>
  </div>
</section>
```

- Star ratings as inline SVG icons (filled gold, empty grey).
- Review cards in a horizontal scroll on mobile, grid on desktop.
- Show the overall Google rating prominently at the top.

#### 3.7 Reservations (`#reservations`)

A reservation form or a prominent link to the restaurant's booking system.

```html
<section id="reservations" class="reservations">
  <div class="container reservations-content">
    <h2 class="section-title">Reserve a Table</h2>
    <p class="section-subtitle">Book your experience. Walk-ins also welcome.</p>

    <!-- Option A: Simple form -->
    <form class="reservation-form" action="#" method="POST">
      <div class="form-row">
        <div class="form-group">
          <label for="res-name">Name</label>
          <input type="text" id="res-name" name="name" required>
        </div>
        <div class="form-group">
          <label for="res-phone">Phone</label>
          <input type="tel" id="res-phone" name="phone" required>
        </div>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label for="res-date">Date</label>
          <input type="date" id="res-date" name="date" required>
        </div>
        <div class="form-group">
          <label for="res-time">Time</label>
          <select id="res-time" name="time" required>
            <option value="">Select time</option>
            <option value="11:00">11:00 AM</option>
            <option value="11:30">11:30 AM</option>
            <!-- Every 30 minutes through service hours -->
            <option value="21:00">9:00 PM</option>
          </select>
        </div>
        <div class="form-group">
          <label for="res-guests">Guests</label>
          <select id="res-guests" name="guests" required>
            <option value="">Guests</option>
            <option value="1">1 Guest</option>
            <option value="2">2 Guests</option>
            <option value="3">3 Guests</option>
            <option value="4">4 Guests</option>
            <option value="5">5 Guests</option>
            <option value="6">6 Guests</option>
            <option value="7">7+ (Call us)</option>
          </select>
        </div>
      </div>
      <div class="form-group">
        <label for="res-notes">Special requests (optional)</label>
        <textarea id="res-notes" name="notes" rows="3"></textarea>
      </div>
      <button type="submit" class="btn btn-primary btn-lg">Request Reservation</button>
      <p class="form-note">We'll confirm your booking via phone within 2 hours.</p>
    </form>

    <!-- Option B: External booking link (OpenTable, Quandoo, Resy) -->
    <!-- <a href="[booking-url]" class="btn btn-primary btn-lg" target="_blank" rel="noopener">Book on OpenTable</a> -->
  </div>
</section>
```

- Provide both options in the code, with Option B commented out. The conversational path should ask which the user prefers.
- Form fields: Name, Phone, Date (date picker), Time (dropdown), Guests (dropdown), Special requests (textarea).
- On submit, the form does not actually send data (static site). Add a `TODO` comment noting this needs a backend or form service (e.g., Formspree, Netlify Forms).

#### 3.8 Contact & Location (`#contact`)

Address, phone, hours, and an embedded Google Map.

```html
<section id="contact" class="contact">
  <div class="container contact-grid">
    <div class="contact-info">
      <h2 class="section-title">Visit Us</h2>

      <div class="contact-detail">
        <h3>Address</h3>
        <address>
          <p>[Street Address]</p>
          <p>[City, State Postcode]</p>
        </address>
        <a href="https://maps.google.com/?q=[encoded address]" class="directions-link" target="_blank" rel="noopener">Get Directions</a>
      </div>

      <div class="contact-detail">
        <h3>Phone</h3>
        <a href="tel:[phone number]" class="phone-link">[Formatted Phone Number]</a>
      </div>

      <div class="contact-detail">
        <h3>Hours</h3>
        <table class="hours-table">
          <tr><td>Monday - Friday</td><td>11:00 AM - 10:00 PM</td></tr>
          <tr><td>Saturday</td><td>9:00 AM - 11:00 PM</td></tr>
          <tr><td>Sunday</td><td>9:00 AM - 9:00 PM</td></tr>
        </table>
      </div>

      <div class="contact-social">
        <a href="[instagram-url]" target="_blank" rel="noopener" aria-label="Instagram"><!-- Instagram SVG icon --></a>
        <a href="[facebook-url]" target="_blank" rel="noopener" aria-label="Facebook"><!-- Facebook SVG icon --></a>
        <a href="[tripadvisor-url]" target="_blank" rel="noopener" aria-label="TripAdvisor"><!-- TripAdvisor SVG icon --></a>
      </div>
    </div>

    <div class="contact-map">
      <!-- Google Maps embed -->
      <iframe
        src="https://www.google.com/maps/embed?pb=[embed-code]"
        width="100%"
        height="400"
        style="border:0;"
        allowfullscreen=""
        loading="lazy"
        referrerpolicy="no-referrer-when-downgrade"
        title="[Restaurant Name] location map">
      </iframe>
    </div>
  </div>
</section>
```

- Two-column layout on desktop: contact info on the left, map on the right. Stacked on mobile with map below.
- Phone number as a `tel:` link for mobile click-to-call.
- Address wrapped in `<address>` tag for semantics.
- Google Maps embed with lazy loading. Replace `[embed-code]` with the actual embed parameter.
- Social icons as inline SVGs. Instagram and Facebook are most common for restaurants.

#### 3.9 Footer

```html
<footer class="footer">
  <div class="container footer-inner">
    <div class="footer-brand">
      <p class="footer-name">[Restaurant Name]</p>
      <p class="footer-tagline">[Cuisine] in [City]</p>
    </div>
    <div class="footer-links">
      <a href="#menu">Menu</a>
      <a href="#reservations">Reservations</a>
      <a href="#contact">Contact</a>
    </div>
    <div class="footer-legal">
      <p>&copy; [Year] [Restaurant Name]. All rights reserved.</p>
    </div>
  </div>
</footer>
```

### 4. CSS Architecture

Mobile-first with breakpoints at 768px and 1024px.

```css
/* ============================================
   Design Tokens
   ============================================ */
:root {
  /* Colours — Warm & Inviting */
  --color-primary: #2d1f0e;         /* Deep brown */
  --color-background: #faf8f5;      /* Warm cream */
  --color-surface: #f0ede8;         /* Slightly darker cream */
  --color-text: #2d1f0e;            /* Dark brown */
  --color-text-muted: #6b5c4c;      /* Warm grey */
  --color-accent: #b8860b;          /* Gold / copper */
  --color-accent-hover: #9a7209;
  --color-hero-overlay: rgba(0, 0, 0, 0.5);
  --color-border: #e0dbd4;
  --color-white: #ffffff;

  /* Alternative: Deep burgundy primary */
  /* --color-accent: #722f37; */
  /* Alternative: Forest green primary */
  /* --color-accent: #2d5016; */

  /* Typography */
  --font-heading: 'Playfair Display', Georgia, serif;
  --font-body: 'DM Sans', 'Inter', sans-serif;

  /* Spacing */
  --space-xs: 0.5rem;
  --space-sm: 1rem;
  --space-md: 2rem;
  --space-lg: 4rem;
  --space-xl: 6rem;
  --space-section: 8rem;

  /* Sizing */
  --container-max: 1200px;
  --nav-height: 64px;
  --border-radius: 8px;
  --border-radius-lg: 16px;

  /* Transitions */
  --transition-fast: 150ms ease;
  --transition-base: 300ms ease;
}

/* ============================================
   Reset & Base
   ============================================ */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; scroll-padding-top: var(--nav-height); }
body {
  font-family: var(--font-body);
  color: var(--color-text);
  background: var(--color-background);
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
}
img { max-width: 100%; height: auto; display: block; }
a { color: inherit; text-decoration: none; }
ul { list-style: none; }

.container {
  max-width: var(--container-max);
  margin: 0 auto;
  padding: 0 var(--space-sm);
}

@media (min-width: 768px) {
  .container { padding: 0 var(--space-md); }
}

/* ============================================
   Key Patterns
   ============================================ */

/* Section spacing */
section { padding: var(--space-xl) 0; }
@media (min-width: 768px) { section { padding: var(--space-section) 0; } }

.section-title {
  font-family: var(--font-heading);
  font-size: clamp(2rem, 4vw, 3rem);
  font-weight: 700;
  margin-bottom: var(--space-xs);
  text-align: center;
}

.section-subtitle {
  text-align: center;
  color: var(--color-text-muted);
  margin-bottom: var(--space-lg);
  font-size: 1.1rem;
}

/* Hero */
.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  color: var(--color-white);
  background: url('assets/hero.jpg') center/cover no-repeat;
}
.hero-overlay {
  position: absolute; inset: 0;
  background: var(--color-hero-overlay);
}
.hero-content { position: relative; z-index: 1; }
.hero-title {
  font-family: var(--font-heading);
  font-size: clamp(3rem, 6vw, 5rem);
  font-weight: 700;
  margin-bottom: var(--space-xs);
}

/* Menu items */
.menu-item {
  padding: var(--space-sm) 0;
  border-bottom: 1px solid var(--color-border);
}
.menu-item-header {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  gap: var(--space-sm);
}
.menu-item-name {
  font-family: var(--font-heading);
  font-size: 1.2rem;
  font-weight: 600;
}
.menu-item-price {
  font-weight: 600;
  white-space: nowrap;
  color: var(--color-accent);
}
.menu-item-description {
  color: var(--color-text-muted);
  font-size: 0.9rem;
  margin-top: 0.25rem;
}

/* Menu tabs */
.menu-tabs {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-xs);
  justify-content: center;
  margin-bottom: var(--space-md);
}
.menu-tab {
  padding: var(--space-xs) var(--space-sm);
  border: 1px solid var(--color-border);
  border-radius: 999px;
  background: transparent;
  font-family: var(--font-body);
  cursor: pointer;
  transition: all var(--transition-fast);
}
.menu-tab.active,
.menu-tab:hover {
  background: var(--color-accent);
  color: var(--color-white);
  border-color: var(--color-accent);
}

/* Dietary tags */
.dietary-tag {
  display: inline-block;
  font-size: 0.7rem;
  font-weight: 600;
  padding: 0.15rem 0.4rem;
  border-radius: 4px;
  margin-right: 0.25rem;
}
.tag-veg { background: #dcfce7; color: #166534; }
.tag-vegan { background: #d1fae5; color: #065f46; }
.tag-gf { background: #fef3c7; color: #92400e; }
.tag-df { background: #dbeafe; color: #1e40af; }

/* Gallery grid */
.gallery-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: var(--space-xs);
}
@media (min-width: 768px) {
  .gallery-grid {
    grid-template-columns: repeat(3, 1fr);
    gap: var(--space-sm);
  }
}
@media (min-width: 1024px) {
  .gallery-grid { grid-template-columns: repeat(4, 1fr); }
  /* Make some items span 2 cols or 2 rows for visual interest */
  .gallery-item:nth-child(1) { grid-column: span 2; grid-row: span 2; }
  .gallery-item:nth-child(5) { grid-column: span 2; }
}
.gallery-item {
  overflow: hidden;
  border-radius: var(--border-radius);
  cursor: pointer;
}
.gallery-item img {
  width: 100%; height: 100%;
  object-fit: cover;
  transition: transform var(--transition-base);
}
.gallery-item:hover img { transform: scale(1.05); }

/* Lightbox */
.lightbox {
  position: fixed; inset: 0; z-index: 1000;
  background: rgba(0, 0, 0, 0.95);
  display: flex; align-items: center; justify-content: center;
}
.lightbox[hidden] { display: none; }
.lightbox-img { max-width: 90vw; max-height: 85vh; object-fit: contain; }
.lightbox-close, .lightbox-prev, .lightbox-next {
  position: absolute; background: none; border: none;
  color: #fff; font-size: 2rem; cursor: pointer;
}
.lightbox-close { top: 1rem; right: 1rem; }
.lightbox-prev { left: 1rem; top: 50%; transform: translateY(-50%); }
.lightbox-next { right: 1rem; top: 50%; transform: translateY(-50%); }

/* Reviews */
.reviews-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--space-md);
}
@media (min-width: 768px) {
  .reviews-grid { grid-template-columns: repeat(2, 1fr); }
}
@media (min-width: 1024px) {
  .reviews-grid { grid-template-columns: repeat(3, 1fr); }
}
.review-card {
  background: var(--color-surface);
  padding: var(--space-md);
  border-radius: var(--border-radius-lg);
}

/* Reservation form */
.reservation-form { max-width: 600px; margin: 0 auto; }
.form-row {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--space-sm);
  margin-bottom: var(--space-sm);
}
@media (min-width: 768px) {
  .form-row { grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); }
}
.form-group label {
  display: block;
  font-weight: 500;
  margin-bottom: 0.25rem;
  font-size: 0.9rem;
}
.form-group input,
.form-group select,
.form-group textarea {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid var(--color-border);
  border-radius: var(--border-radius);
  font-family: var(--font-body);
  font-size: 1rem;
  background: var(--color-white);
}

/* Contact grid */
.contact-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--space-lg);
}
@media (min-width: 768px) {
  .contact-grid { grid-template-columns: 1fr 1fr; }
}

/* Phone link — large and tappable */
.phone-link {
  font-size: 1.3rem;
  font-weight: 600;
  color: var(--color-accent);
}

/* Hours table */
.hours-table { width: 100%; }
.hours-table td { padding: 0.25rem 0; }
.hours-table td:first-child { font-weight: 500; padding-right: var(--space-sm); }

/* Button styles */
.btn {
  display: inline-block;
  padding: 0.875rem 2rem;
  border-radius: var(--border-radius);
  font-family: var(--font-body);
  font-weight: 600;
  font-size: 1rem;
  cursor: pointer;
  transition: all var(--transition-fast);
  text-align: center;
  border: none;
}
.btn-primary {
  background: var(--color-accent);
  color: var(--color-white);
}
.btn-primary:hover { background: var(--color-accent-hover); }
.btn-secondary {
  background: transparent;
  color: var(--color-white);
  border: 2px solid var(--color-white);
}
.btn-secondary:hover { background: var(--color-white); color: var(--color-text); }
.btn-lg { padding: 1rem 2.5rem; font-size: 1.1rem; }
```

### 5. JavaScript (script.js)

Implement the following in vanilla JS (no frameworks):

1. **Smooth scroll** — handled by CSS `scroll-behavior: smooth`, but add JS fallback for anchor clicks with offset for the sticky nav.
2. **Mobile menu toggle** — toggle `nav-open` class on body, update `aria-expanded`.
3. **Navbar scroll effect** — add `scrolled` class to `#navbar` when `scrollY > 50`, changing background from transparent to solid.
4. **Menu category tabs** — on tab click, show the corresponding `menu-category` div and hide others. Update `aria-selected` on tabs. Animate with CSS transitions.
5. **Gallery lightbox** — on gallery item click, show `#lightbox` with the corresponding image. Prev/next cycle through gallery images. Close on Escape, close button, or clicking backdrop. Trap focus inside lightbox when open.
6. **Scroll reveal** — use `IntersectionObserver` to add `.revealed` class to sections as they enter the viewport. CSS handles the animation (fade-up).
7. **Reservation form validation** — basic client-side validation (required fields, valid date not in the past, valid phone format). Show inline error messages.

### 6. Deploy

```bash
# Via Waymaker CLI
cd website-restaurant
waymaker push

# Or via MCP tool
# Use host_app_upload with all files
```

---

## Conversational Path

### Step 1: Gather Business Details

Ask the user these questions in order (skip any they've already answered):

**Essential (ask first):**

1. What is the name of your restaurant or cafe?
2. What cuisine do you serve? (e.g., Italian, Japanese, Modern Australian, cafe/brunch)
3. What is your address? (street, city, state/region, postcode)

**Content (ask next):**

4. Share your menu items organised by category (starters, mains, desserts, drinks). For each item I need: name, brief description, price, and any dietary tags (V, VG, GF, DF).
5. Tell me your story — how the restaurant started, who the chef is, your food philosophy. 2-3 paragraphs.
6. Do you have photos to share? I need: one hero image (the restaurant or a signature dish), a chef/team photo, and 8-12 gallery photos of food and atmosphere.
7. Share 3-6 of your best customer reviews — the quote, the reviewer's name, and their star rating.
8. How do customers book a table? (a) A form on the website, (b) A link to your booking platform (OpenTable, Quandoo, Resy — provide URL), or (c) Phone call only.

**Optional (ask last):**

9. What are your opening hours? (by day of the week)
10. What is your phone number?
11. What are your social media profiles? (Instagram, Facebook, TripAdvisor)
12. What is your overall Google Reviews rating and number of reviews? (e.g., 4.8 stars, 120 reviews)
13. Do you have a preferred colour scheme? The default is warm cream with gold/copper accents, but I can adjust for your brand.

### Step 2: Build the Website

Using the information gathered, build the complete website:

1. **Create `index.html`** with all 7 sections populated with the user's content. Fill in the Restaurant structured data (JSON-LD) with real address, phone, hours, cuisine, and rating.
2. **Create `styles.css`** with the complete design token system and responsive layout from the IDE path above. Adjust colours if the user has a brand palette.
3. **Create `script.js`** with all interactive features — mobile menu, menu tabs, gallery lightbox, scroll effects, form validation.
4. Use placeholder text for any content the user hasn't provided yet (mark with `<!-- TODO: Replace with actual content -->` comments).
5. If the user provided image URLs, reference them directly. If they provided files, include them in the upload.
6. For the Google Maps embed, generate the embed URL from their address.

### Step 3: Deploy

```
Use MCP tool: host_app_upload
Files: index.html, styles.css, script.js, plus any asset files
App name: "[restaurant-slug]" or custom name
```

Confirm the live URL with the user. Walk through each section:
- Does the hero image and tagline look right?
- Is the menu complete and accurate (check prices, dietary tags)?
- Does the story section capture their voice?
- Are all reviews attributed correctly?
- Does the booking method work (form or link)?
- Is the address, phone, and hours correct?
- Does the map show the right location?

---

## Design Tokens

| Token | Value |
|-------|-------|
| Primary | `#2d1f0e` (deep brown) |
| Background | `#faf8f5` (warm cream) |
| Surface | `#f0ede8` (slightly darker cream) |
| Accent/CTA | `#b8860b` (gold / copper) |
| Text | `#2d1f0e` (dark brown) |
| Text Muted | `#6b5c4c` (warm grey) |
| Font Headings | Playfair Display (serif) — alt: Cormorant Garamond |
| Font Body | DM Sans (sans-serif) — alt: Inter |

**Alternative palettes** (ask the user):
- Deep burgundy: `--color-accent: #722f37`
- Forest green: `--color-accent: #2d5016`
- Mediterranean blue: `--color-accent: #1e3a5f`

## Technical Requirements

- Semantic HTML5 (`nav`, `main`, `section`, `footer`, `address`, `blockquote`)
- Mobile-first CSS (375px base, 768px tablet, 1024px desktop)
- Compressed images, lazy loading for gallery and below-the-fold images
- `tel:` links for phone numbers — large and tappable on mobile
- Proper heading hierarchy (one `h1` in hero, logical `h2`-`h4` throughout)
- Alt text on all images with descriptive content (not generic filenames)
- Restaurant + LocalBusiness structured data (JSON-LD) for SEO
- Smooth scroll navigation with offset for sticky nav
- Google Maps embed with lazy loading
- Dietary indicator system (V, VG, GF, DF badges)
- Reservation form with client-side validation (or external booking link)
- No dependencies — vanilla HTML, CSS, JS only
- No render-blocking resources — fonts loaded with `display=swap`

## Acceptance Criteria

- [ ] All 7 sections present and populated (hero, menu, about, gallery, reviews, reservations, contact)
- [ ] Mobile responsive (375px through 1024px+)
- [ ] Menu organised by category with tab navigation, prices right-aligned, dietary tags displayed
- [ ] Gallery lightbox opens, navigates between photos, closes on Escape
- [ ] Reviews display with star ratings and attribution
- [ ] Reservation form validates inputs (or external booking link works)
- [ ] Phone number is a clickable `tel:` link
- [ ] Google Maps embed shows correct location
- [ ] Sticky nav with "Reserve a Table" CTA
- [ ] Page loads < 3 seconds
- [ ] Semantic HTML with proper heading hierarchy
- [ ] Restaurant structured data is valid (test at https://validator.schema.org/)
- [ ] Deploy succeeds to Waymaker Host

## Complexity Advisory

Both build paths work well for website blueprints. Websites are single-phase builds with straightforward HTML/CSS — conversational and IDE paths produce equivalent results.

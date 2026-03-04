# Restaurant & Cafe Website — Product Requirements

**Status:** Approved
**Author:** Waymaker
**Date:** 2026-03-03

## Problem Statement

Every restaurant needs an online presence. Customers look up menus, hours, and reviews before deciding where to eat. A 2024 study found that over 80% of diners check a restaurant's website or online menu before visiting, and a significant portion will skip a restaurant entirely if they can't find basic information online. The first impression a restaurant makes is increasingly digital, not physical.

Most small restaurants either have no website at all, rely on a Facebook page that is hard to navigate and buries critical information behind a login wall, or have an outdated site built years ago that now hurts more than it helps. Broken links, missing menus, and non-mobile-friendly layouts actively drive customers to competitors. Meanwhile, third-party platforms like UberEats and DoorDash own the customer relationship and charge steep commissions.

A well-built restaurant website directly drives reservations and foot traffic. It puts the menu, location, hours, and booking options front and centre. It tells the story of the food and the people behind it. It ranks in local search results when someone searches "best Thai near me" or "Italian restaurant [suburb]." For a restaurant, a website is not a nice-to-have — it is a revenue channel.

## Goals

1. **Drive reservations and foot traffic** — Make it effortless for a hungry customer to see the menu, check hours, and book a table in under 60 seconds.
2. **Showcase the food and atmosphere** — Use photography and storytelling to convey the dining experience before the customer walks in the door.
3. **Rank in local search** — Appear in Google results for "[cuisine] restaurant [location]" and Google Maps searches.
4. **Reduce dependency on third-party platforms** — Own the customer relationship instead of ceding it to aggregator apps.
5. **Build trust with social proof** — Surface reviews, ratings, and testimonials to overcome the "should we try this place?" hesitation.

## Non-Goals

- **This is not an e-commerce store.** The site does not process online orders or payments. Online ordering is a separate integration (e.g. Square, Toast, UberEats direct).
- **This is not a full booking system.** The site integrates with existing reservation platforms (OpenTable, Resy, ResDiary) or provides a simple enquiry form — it does not replace dedicated reservation software.
- **This is not a blog or content marketing platform.** There is no blog section. The site is a single-page, information-first experience.
- **This is not a multi-location management tool.** The blueprint is designed for a single restaurant location.

## Sections

### Hero Banner

**Purpose:** First impression — a full-width image of the restaurant or signature dish with the name, tagline, and a CTA to view the menu or make a reservation. This section must immediately communicate the cuisine type, atmosphere, and quality of the restaurant.

**Content Questions:**
- What is the restaurant name?
- Do you have a tagline or slogan? (e.g. "Wood-fired. Handmade. Always fresh.")
- What type of cuisine do you serve?
- Do you have a high-quality hero photo? (Ideally the dining room, a signature dish, or the exterior at golden hour.)

**Design Notes:** Full-width hero image with a dark overlay for text legibility. Restaurant name displayed in a serif or display font. Two CTA buttons: "View Menu" and "Reserve a Table." The hero should feel cinematic — the user should almost be able to smell the food. Minimum image height of 80vh on desktop.

---

### Menu

**Purpose:** The core of any restaurant site. Display food and drink offerings organised by category with prices. This is the single most visited section — if someone clicks through to a restaurant website, they are looking at the menu.

**Content Questions:**
- What are your menu items, organised by category? (e.g. Starters, Mains, Desserts, Sides)
- What are the prices for each item?
- Do you have dietary indicators? (e.g. vegetarian, vegan, gluten-free, nut-free, dairy-free)
- Do you have a separate drinks/cocktail menu?
- Does the menu change seasonally?

**Design Notes:** Clean, scannable layout. Category headers with items listed below. Price aligned to the right. Dietary icons or text labels next to relevant items. If there are multiple menus (food, drinks, dessert, kids), use tab navigation to switch between them. Avoid PDF menus — the content must be native HTML for SEO and accessibility. Menu items should not have individual photos (too cluttered) — let the Gallery section handle food photography.

---

### About / Story

**Purpose:** Tell the story behind the restaurant — the people, the philosophy, the ingredients, the journey. People don't just eat food, they buy into stories. A family-run Italian restaurant has a different story than a modern fusion bar, and the site should reflect that.

**Content Questions:**
- What is the story behind the restaurant? How did it start?
- Who is the head chef or owner? What is their background?
- What makes your restaurant unique? (e.g. farm-to-table, family recipes, specific sourcing)
- Do you have a photo of the chef, owner, or team?

**Design Notes:** Split layout — text on one side, photo on the other. Warm tone throughout. Use a pull quote to highlight a key line from the story (e.g. "Three generations of recipes, one kitchen."). The photo should feel candid and human — the chef in the kitchen, the family at the table, not a stock corporate headshot.

---

### Photo Gallery

**Purpose:** Showcase the food, atmosphere, and space through high-quality photography. Photos sell restaurants. A well-curated gallery can be the deciding factor between "maybe" and "let's go tonight."

**Content Questions:**
- Do you have high-quality photos of your dishes?
- Do you have photos of the interior and exterior?
- Do you have photos of the team or kitchen in action?
- How many photos would you like to display? (Recommended: 6-12)

**Design Notes:** Masonry or grid layout. Clicking a photo opens a lightbox with larger view and navigation arrows. All images lazy-loaded for performance. Photos should be a mix of food close-ups, interior ambience shots, and candid team moments. Avoid phone-quality photos — this section lives or dies on image quality.

---

### Reviews & Social Proof

**Purpose:** Build trust with real testimonials from real customers. Reviews are the number one driver of restaurant choice after the menu. This section surfaces the best feedback and platform ratings to remove doubt.

**Content Questions:**
- Do you have customer reviews or testimonials you'd like to feature?
- What are your ratings on Google, TripAdvisor, or Zomato?
- Do you have any press mentions or awards?

**Design Notes:** Card carousel or grid layout. Each review card shows the review text, star rating (if applicable), and customer first name. If the restaurant has a strong Google or TripAdvisor rating, display the aggregate score prominently (e.g. "4.8 on Google from 320 reviews"). Press mentions or awards can appear as logos below the reviews.

---

### Reservations

**Purpose:** Make it easy to book a table. This is the primary conversion action for most restaurant websites. Every barrier between "I want to eat there" and "I have a table booked" costs the restaurant money.

**Content Questions:**
- Do you use a booking system? (e.g. OpenTable, Resy, ResDiary, Quandoo)
- If no booking system, what information do you need for a reservation? (Name, date, time, party size, phone, special requests)
- Do you accept walk-ins only?

**Design Notes:** Prominent CTA that stands out from the rest of the page. Warm background colour (e.g. the primary burgundy or green) to visually separate this section. If using an external booking system, embed the widget or link directly to the booking page. If using a simple form, keep fields minimal: name, date, time, party size, phone number, and an optional special requests field. On mobile, the "Reserve a Table" button should be sticky or easily accessible.

---

### Contact & Location

**Purpose:** Provide the essential practical information — address, opening hours, phone number, and an embedded map. This is often the second most visited section after the menu.

**Content Questions:**
- What is the restaurant's full address?
- What are the opening hours? (Include any variations for lunch/dinner, weekdays/weekends)
- What is the phone number?
- What is the email address?
- What are the social media accounts? (Instagram, Facebook, TikTok)

**Design Notes:** Two-column layout — contact details and opening hours on one side, embedded Google Maps iframe on the other. Opening hours displayed in a clean table format. Phone number as a clickable `tel:` link for mobile users. Social media icons linking to profiles. The map should be interactive (not a static image) and centred on the restaurant's location with a pin.

---

## Design Specification

| Token | Value |
|-------|-------|
| Colour Palette | Warm and inviting — deep burgundy or forest green as primary, cream or warm white as background, gold or copper accents. Avoid cold blues. |
| Typography | Serif or display font for headings (e.g. Playfair Display, Cormorant). Clean sans-serif for body (e.g. Inter, DM Sans). Menu items in a readable size. |
| Mood | Warm, inviting, appetising. The site should feel like stepping into the restaurant. |
| Layout | Full-width sections with generous whitespace. Alternating image/text layouts. Sticky navigation with reservation CTA. |

## Content Requirements

What the user must provide:

- Restaurant name, tagline, and cuisine type
- High-quality hero photo (dining room, signature dish, or exterior)
- Full menu with categories, item names, descriptions, prices, and dietary indicators
- Story / about text — founding story, chef background, philosophy
- 6-12 high-quality photos of food, interior, exterior, and team
- 3-5 customer reviews or testimonials with names and ratings
- Aggregate ratings from Google, TripAdvisor, or similar platforms
- Booking system details (platform name and embed code) or reservation form requirements
- Full address, opening hours (with day-by-day breakdown), phone number, email
- Social media profile URLs (Instagram, Facebook, TikTok)
- Google Maps embed URL or address for map generation

## Technical Requirements

- Single-page layout with smooth scroll navigation
- Semantic HTML: `nav`, `main`, `section`, `footer`
- Mobile-first responsive design (375px → 768px → 1024px+)
- Performance: compressed images, lazy loading, minimal JS
- Accessibility: proper heading hierarchy, alt text, colour contrast (WCAG AA)
- SEO: meta title + description, Open Graph tags, semantic markup
- Embedded Google Maps iframe for the location section
- `tel:` links on all phone numbers for one-tap mobile calling
- Menu layout with category grouping, right-aligned prices, and dietary indicator icons/labels
- Booking system integration: embed widget (OpenTable, Resy, ResDiary) or render a simple HTML form
- `Restaurant` and `LocalBusiness` structured data (JSON-LD) for rich search results
- Tab navigation for multiple menus (food, drinks, dessert) without page reload
- Lightbox component for the photo gallery with keyboard navigation
- Lazy loading on all gallery and food images
- Sticky "Reserve a Table" CTA on mobile (fixed bottom bar or floating button)

## Success Criteria

| Metric | Target |
|--------|--------|
| Mobile responsive | Works on 375px+ screens |
| Page load | < 3 seconds on 3G |
| Accessibility | WCAG AA compliant |
| SEO ready | Meta tags, semantic HTML, Restaurant structured data |
| Build time (with AI) | < 30 minutes |
| Menu scannable | All items, prices, and dietary info visible without horizontal scroll |
| Reservation accessible | CTA visible within 1 scroll on mobile |
| Map functional | Interactive Google Maps embed loads and displays correct pin |

# Restaurant & Cafe

A complete restaurant website with menu, reservations, gallery, and location info.

## Build Method

This blueprint supports two build paths:

| Path | Tool | How |
|------|------|-----|
| **IDE** | Claude Code, Cursor, Codex | Clone the template, follow the build prompt, deploy via `waymaker push` or Host |
| **Conversational** | Claude Desktop, Host Direct | Describe your business, AI builds + deploys via MCP `host_app_upload` |

Both paths produce the same output. The build prompt detects your environment and guides you accordingly.

## Documentation

| Folder | Contents |
|--------|----------|
| `docs/01-planning/product-requirements/` | PRD — sections, design spec, content requirements |
| `docs/02-working/prompts/active/` | Build prompt with YAML front matter |
| `docs/02-working/sessions/` | Session briefs as you build |
| `docs/03-knowledge/` | Patterns discovered during the build |

## Build Phases

| Phase | Prompt | Status |
|-------|--------|--------|
| 1 — Build Website | `docs/02-working/prompts/active/phase-1-build-website.md` | todo |

## Sections Quick Reference

| ID | Name | Purpose |
|----|------|---------|
| hero | Hero Banner | Full-width image with restaurant name, tagline, and CTA |
| menu | Menu | Food and drink offerings organised by category with prices |
| about | About/Story | The chef, origins, and philosophy behind the restaurant |
| gallery | Photo Gallery | Showcase dishes, atmosphere, and interior |
| reviews | Reviews & Social Proof | Customer testimonials and platform ratings |
| reservations | Reservations | Book a table via form or booking platform link |
| contact | Contact & Location | Address, opening hours, phone, map |

## Design Tokens

| Token | Value |
|-------|-------|
| Primary | Deep burgundy or forest green |
| Background | Cream / warm white |
| Accent | Gold or copper |
| Headings | Playfair Display / Cormorant |
| Body | Inter / DM Sans |
| Mood | Warm, inviting, appetising |

## Critical Rules

- Mobile-first responsive design
- Semantic HTML (`nav`, `main`, `section`, `footer`)
- Performance: compress images, lazy load, minimal JS
- Accessibility: proper heading hierarchy, alt text, colour contrast
- SEO: meta tags, structured data, semantic markup
- Single-page layout with smooth scroll navigation
- Reservation CTA visible on every screen (sticky nav or floating button)
- Menu must be scannable with categories, prices, and dietary indicators

## How to Build

1. Read the PRD: `docs/01-planning/product-requirements/website-restaurant-prd.md`
2. Open the build prompt: `docs/02-working/prompts/active/phase-1-build-website.md`
3. Follow the instructions for your build path (IDE or Conversational)
4. Update the YAML `status` field as you go: `todo` -> `in-progress` -> `review` -> `done`

## Quick Reference

| What | How |
|------|-----|
| Dev server | Open `index.html` in browser (IDE path) |
| Deploy | `waymaker push` or MCP `host_app_upload` |
| Design spec | See PRD — Design Specification section |
| Content needed | See PRD — Content Requirements section |

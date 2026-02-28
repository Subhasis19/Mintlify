# Mintlify Homepage Clone

A desktop-first recreation of [mintlify.com](https://mintlify.com) using only **HTML & CSS** — no JavaScript, no frameworks.

---

## Sections Recreated

| # | Section |
|---|---------|
| 1 | **Top Navigation Bar** — logo, nav links, Contact sales, Start for free CTA |
| 2 | **Hero** — painterly sky background (`bg-dark.svg`), headline, email + CTA pill |
| 3 | **Documentation Preview** — `hero-image-dark.svg` mockup of the docs UI |
| 4 | **Trusted By** — Anthropic logo + partner name strip |
| 5 | **Built for the Intelligence Age** — 3-column AI feature card grid |
| 6 | **Enterprise Features** — two-column layout with feature cards |
| 7 | **Case Study (Anthropic)** — dark banner with stats |
| 8 | **Customer Stories** — 6-card grid (Perplexity, X, Replit, Vercel, Lovable, Laravel) |
| 9 | **Final CTA** — "Make documentation your winning advantage" with buttons |
| 10 | **Footer** — 5-column links + status indicator |

---

## Font

| Font | Usage |
|------|-------|
| **Inter** (Google Fonts) | All text — headings, body, buttons |

---

## Colors

| Name | Hex | Used for |
|------|-----|----------|
| Mintlify Green | `#18E299` | Badges, tags, links, CTA button, status dot |
| Dark Green | `#0C8C5E` | Green hover states |
| Near Black | `#111827` | Headings, "Start for free" button (light mode) |
| Slate 700 | `#374151` | Body text, nav links |
| Slate 400 | `#6B7280` | Muted / descriptions |
| Light Gray | `#F9FAFB` | Section backgrounds |
| White | `#FFFFFF` | Navbar, cards |
| Dark Navy | `#111827` | Footer, case study banner |

---

## Dark Mode

A **CSS-only** dark mode toggle (no JavaScript) using the checkbox hack:

- Click the ☀️/🌙 button in the top-right of the navbar
- Uses `#dark-toggle:checked ~ *` sibling selectors to retheme every section

### Dark Mode Colors

| Element | Hex |
|---------|-----|
| Navbar / sections | `#0F172A` |
| Cards | `#1E293B` |
| Deep backgrounds | `#020617` |
| Body text | `#F1F5F9` |
| Muted text | `#64748B` |

---

## Assets Used

| File | Purpose |
|------|---------|
| `Logo (2).svg` | Full Mintlify wordmark — navbar (light mode) |
| `Mintlify_idjQU-FEBd_0.svg` | Green leaf icon — footer |
| `bg-dark.svg` | Painterly sky hero background |
| `hero-image-dark.svg` | Docs UI preview mockup |
| `anthropic.svg` | Anthropic brand logo |

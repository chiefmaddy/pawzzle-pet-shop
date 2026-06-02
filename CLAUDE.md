# CLAUDE.md — Pawzzle Pet Shop & Spa

**File:** `d:\Vs code\html\index.html` — single-file app (HTML + CSS + JS, no build tools, no frameworks)  
**Open:** `Start-Process "d:\Vs code\html\index.html"` (opens in default browser)

---

## Design System

| Token | Value | Use |
|---|---|---|
| `--bg` | `#FFF8F0` | Page background |
| `--text` | `#2C1A0E` | Primary text / dark buttons |
| `--accent` | `#E8845A` | CTAs, highlights, prices |
| `--green` | `#7DBE8E` | Hover states, "Book Now" buttons, success |
| `--card-bg` | `#FFFFFF` | Cards |
| `--border` | `#E8D9CC` | Dividers, input borders |
| `--muted` | `#9a8880` | Secondary text |
| `--bar-bg` | `#2C1A0E` | Announcement bar |
| `--nav-h` | `64px` (58px mobile) | Navbar height |

**Fonts:** `Playfair Display` (headings, prices, serif display) · `Nunito` (body, nav, labels)  
**Nav/label style:** `font-size: 11px; font-weight: 800; letter-spacing: 0.16–0.22em; text-transform: uppercase`  
**Images:** `https://placedog.net/WxH?r=seed` for dogs · `https://placekitten.com/W/H` for cats  
Unsplash product shots: `https://images.unsplash.com/photo-{ID}?w=400&h=400&fit=crop&auto=format`

---

## Page Sections (top → bottom)

1. **Announcement Bar** `#announcement-bar` — `background: var(--bar-bg)`, dismissable (sets height/opacity to 0). Dismiss button `#dismiss-bar`.
2. **Navbar** `#navbar` — sticky; `.scrolled` class adds `backdrop-filter: blur(16px)` on scroll. Logo: `PAWZZLE™` (Playfair Display 22px 900). Nav links: SHOP · SERVICES · GROOMING · ABOUT · CONTACT. Icons: search, wishlist, cart (`#cart-badge` hidden by default, shown when items > 0). Mobile: hamburger `#mob-toggle` opens `#mobile-drawer`.
3. **Mega Menu** `.mega-menu` — `position: fixed` dropdown per nav item on hover. 3 content cols + 1 image col (`grid-template-columns: 1fr 1fr 1fr 240px`). Reveal: `opacity/visibility/transform` transition on `.nav-item:hover`.
4. **Hero Slider** `#hero` — 3 slides, auto-plays every 4s, fade transition (`opacity 0.9s`). Arrows, dot nav, slide counter. Two CTA buttons: `data-shop="dogs"` / `data-shop="cats"` open the shop drawer.
5. **Stats Strip** `#stats-strip` — dark (`#1C1009`) bar with 4 numbers (Playfair Display, `--accent` color). Dividers between items.
6. **Editorial Banner** `#editorial` — 50/50 grid: dark left panel (text + `btn-cta`) + right image with `scale(1.04)` on hover. Title: "GROOMING COLLECTION SS26".
7. **Category Strip** `#categories` — horizontal scroll row of 6 tiles (`flex: 0 0 210px`). Each tile `data-cat` attribute opens the category drawer. Hover: image scales, footer border turns accent, arrow shifts right.
8. **Services Grid** `#services` — 2×2 grid (`grid-template-columns: 1fr 1fr`, `gap: 2px`). Each `svc-tile` has overlay text + button. Clicking a tile expands `svc-expand` panel below the row (accordion; `max-height` transition). Close via `×` button (`data-close` attr).
9. **Marquee Strip** `#marquee` — orange bg, infinite `translateX(-50%)` animation at 22s, duplicated content for seamless loop.
10. **Quiz Banner** `#quiz-banner` — dark bg, triggers `#quiz-modal` via `#quiz-open-btn`.
11. **Testimonials** `#testimonials` — 3-column review cards + trust badges row below.
12. **Groomers** `#groomers` — 3-column groomer cards (avatar placeholder with paw emoji, name/title/bio/skill pills) + dark CTA bar.
13. **Location** `#location` — dark bg; left: address/buttons/perks; right: Google Maps iframe with overlay card (rating + "Get Directions").
14. **Newsletter** — email input + submit, dark section.
15. **Footer** `#footer` — `background: #1A0F07`; 5-col grid (brand col + Help/Services/Legal/Follow Us); bottom bar with copyright + links.

---

## Drawers & Overlays

All drawers use the same pattern: overlay `opacity/visibility` + drawer `translateX(100%)→0` with `cubic-bezier(0.4, 0, 0.2, 1)`. Body scroll locked via `document.body.style.overflow = 'hidden'`. Close: × button, overlay click, or `Escape` key.

### Shop Drawer `#shop-drawer` / `#shop-overlay`
- Width: `min(520px, 100vw)`
- Two tabs: **Dogs** / **Cats** (`data-panel` attr). Opened by hero `data-shop` buttons or tab clicks.
- Each tab is a `.shop-panel` with `id="shop-panel-{dogs|cats}"`.
- Products inside: `.shop-grid` (2-col), `.shop-card` with `.shop-card-img`, `.shop-card-body`, `.shop-card-add`.

### Category Drawer `#cat-drawer` / `#cat-overlay`
- Width: `min(560px, 100vw)`
- 6 panels: `cat-panel-{dog-food|cat-food|grooming|toys|accessories|spa}`
- Triggered by `.cat-tile[data-cat]` clicks. Title updates to `LABELS[cat]` on open.
- Uses same `.shop-panel`, `.shop-grid`, `.shop-card` CSS as shop drawer.
- Spa panel cards use `class="shop-card-add book"` → green background + "Book Now" text.

### Search Overlay `#search-overlay`
- Full-screen `rgba(255,248,240,0.97)` overlay. Playfair Display 40px input. Popular search chips.

### Mobile Drawer `#mobile-drawer`
- Left-side slide-in (`translateX(-100%)→0`). Contains logo + nav links + footer address.

---

## Cart & Wishlist (JS IIFE)

**State:** `cartItems = { pid: { name, price, qty } }` — keyed by `pid-{index}` (injected at page load).

**Button injection:** JS iterates all `.shop-card` elements, injects `.shop-card-actions` wrapper, creates `.btn-wishlist` button, prepends cart SVG icon to existing `.shop-card-add` button. Price parsed from `priceEl.firstChild.textContent` (excludes strikethrough span).

**Wishlist:** `wishlist[pid]` boolean toggle. `.is-wishlisted` class fills heart SVG pink.

**Cart bar** `#cart-total-bar` — `position: fixed; bottom: 0`. Hidden (`display: none`) until items added, then `.visible` triggers `display: flex` + `cartBarUp` slide-up animation. Shows count + `₹{total}` (formatted with `toLocaleString('en-IN')`). "View Cart →" button shows `alert()` with line-item summary.

**Nav badge** `#cart-badge` — starts `display:none`, shown as flex circle when count > 0.

**Spa "Book Now" detection:** `isBook = addBtn.classList.contains('book')` → uses "Book Now"/"Booked!" instead of "Add to Cart"/"Added!".

---

## Service Expand Panels (JS IIFE)

Two expand zones: `#svc-expand-1` (row 1: Spa & Grooming + Boarding) and `#svc-expand-2` (row 2: Vet + Accessories). Each `svc-tile` button has `data-expand` (zone id) + `data-detail` (which `.svc-detail` to show). Clicking: closes other zone, shows target detail, sets `max-height` on expand div. Active button gets `.is-active`. Close via `data-close` button.

---

## Pet Advisor Quiz (JS IIFE)

5-step modal quiz: Q1 Pet (dog/cat) → Q2 Age (puppy/adult/senior) → Q3 Size (skip for cats) → Q4 Special needs (multi-select) → Q5 Budget. Slide transitions: `qSlideIn` (from right) / `qSlideOut` (to left) at 52px.

`recommend()` maps answers to `PRODUCTS` object (10 entries: puppySmall/Large, adultWeight/Sens/Dog, seniorDog, kitten, catSens, seniorCat, adultCat). Loading screen (1.6s paw bounce animation) before result. Result renders product card + why bullets + Add to Cart / See Similar buttons + Retake.

---

## WhatsApp Button (JS IIFE — injected)

Fixed `bottom: 24px; right: 24px; z-index: 9999`. Green circle `#25D366` with pulse animation. Opens popup on click. Badge `#1` visible until first click (stored in `localStorage: 'pw_wa_clicked'`). Tooltip auto-shows at 1.2s, hides at 5.2s. `WA_NUMBER = '919876543210'` — change this to real number.

---

## CSS Patterns

```
.reveal — scroll-reveal: opacity 0 + translateY(28px), IntersectionObserver adds .visible
.sec-header — section title bar with .sec-label (left) + .sec-link (right, arrow animates gap)
.btn-hero-solid / .btn-hero-ghost — hero CTA buttons (solid accent / ghost white)
.btn-cta — editorial CTA (solid accent, gap animates on hover)
.btn-svc-book — service booking button (accent bg)
.shop-card-add.added — green flash on add (900ms timeout resets)
.shop-card-add.book — green bg for spa booking buttons
.svc-expand.open — max-height: 560px (1400px on mobile)
.mega-menu — revealed via opacity/visibility/transform on .nav-item:hover
```

---

## Responsive Breakpoints

| Breakpoint | Changes |
|---|---|
| `≤ 1280px` | Footer: 4-col, brand spans full row |
| `≤ 1024px` | Mega menu padding reduces; editorial stacks vertically; footer 2-col |
| `≤ 768px` | Nav links hidden, hamburger shown; services grid 1-col; hero arrows hidden; stats strip 2×2 grid |
| `≤ 600px` | Quiz cols reduce to 1×1 or 1×2; result card stacks |
| `≤ 480px` | Shop grid 1-col; drawer full-width; footer 1-col; cart bar padding reduced |

---

## Key IDs & Selectors Reference

| ID / Selector | Purpose |
|---|---|
| `#announcement-bar` / `#dismiss-bar` | Promo bar + dismiss |
| `#navbar` / `.scrolled` | Sticky nav + scroll class |
| `#hero` / `.hero-slide.active` | Slider container / active slide |
| `[data-shop]` | Hero buttons that open shop drawer |
| `#shop-overlay` / `#shop-drawer` | Shop drawer overlay + panel |
| `#shop-panel-{dogs\|cats}` | Dog/cat product panels |
| `#cat-overlay` / `#cat-drawer` | Category drawer |
| `#cat-panel-{category}` | 6 category product panels |
| `.cat-tile[data-cat]` | Category strip tiles (clickable) |
| `.shop-card` | Every product card (JS injects buttons) |
| `.shop-card-add.book` | Spa service cards ("Book Now") |
| `#cart-badge` | Nav cart counter badge |
| `#cart-total-bar` / `.visible` | Bottom cart bar |
| `#cart-bar-count` / `#cart-bar-total` | Cart item count / total amount |
| `#search-overlay` | Full-screen search |
| `#mobile-drawer` | Mobile nav |
| `#quiz-modal` / `#quiz-open-btn` | Pet advisor quiz |
| `.svc-expand` / `.svc-detail` | Service accordion panels |
| `#wa-wrap` (injected) | WhatsApp floating button |

---

## Store Info

- **Name:** Pawzzle Pet Shop & Spa
- **Location:** Ambattur, Chennai, Tamil Nadu 600053
- **WhatsApp:** `919876543210` (placeholder — update in WhatsApp IIFE `WA_NUMBER`)
- **Taglines:** "Everything Your Pet Deserves™" · "Chennai's Favourite Pet Destination"

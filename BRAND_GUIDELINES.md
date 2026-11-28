# ApnaSite Studio — Brand Guidelines & Asset Kit

**Website:** https://apnasite.studio/  
**Contact:** `hello@apnasite.studio`  
**Service Area:** Serving businesses across India  
**Positioning:** Fast, mobile-first websites, landing pages, e-commerce storefronts, and SEO/Google setup built for Indian small businesses (restaurants, salons, clinics, gyms, real estate, local shops) with WhatsApp integration and Google Maps/Business setup.

---

## 1. Color Palette

Derived directly from the existing `ApnaSite` wordmark (`#023010`, `#9FA2A5`, `#F4F2E3`) and storefront app icon (`#083315` + `#F4F2E3`).

> [!IMPORTANT]
> There are **two green contexts** — Brand Identity (icons, wordmark, print) and Web Interactive (apnasite.studio site). Use the right palette for each context.

### 1a. Brand Identity Greens
_For: app icon, wordmark, printed/social assets, branded dark sections_

| Swatch | Token | Hex | Role |
| :--- | :--- | :--- | :--- |
| Forest Ink | `--color-brand-950` | `#023010` | Primary wordmark ink, display headings, highest-contrast dark ink |
| Apna Forest | `--color-brand-900` | `#083315` | Primary brand surface, app icon background, primary CTA |
| Deep Canopy | `--color-brand-800` | `#0D421E` | Elevated cards on dark brand sections |
| Canopy Green | `--color-brand-700` | `#125427` | Primary button hover, secondary headings |
| Emerald Craft | `--color-brand-600` | `#1B7338` | Interactive text links & active states on light surfaces |
| Studio Green | `--color-brand-500` | `#28914B` | Positive UI indicators, feature icons |
| Mint Sprout | `--color-brand-400` | `#4CAF6E` | Focus rings, highlights & links on dark `#083315` backgrounds |
| Soft Mint | `--color-brand-200` | `#B8DEC5` | Borders on tinted badges/cards |
| Sage Wash | `--color-brand-100` | `#E4EFE7` | Subtle feature card backgrounds, pill badges |

### 1b. Web Interactive Greens
_For: apnasite.studio website buttons, links, focus rings, hover states_
_This is the **preferred palette** for the live site — lighter and more vibrant than the brand identity greens_

| Swatch | Token | Hex | Role |
| :--- | :--- | :--- | :--- |
| Emerald CTA | `--color-web-primary` | `#047857` | **Primary CTA buttons, links** (Tailwind emerald-700) |
| Emerald Hover | `--color-web-hover` | `#065f46` | Button hover / pressed state (emerald-800) |
| Emerald Deep | `--color-web-deep` | `#064e3b` | Hero accents, sidebar primary (emerald-900) |
| Emerald Soft | `--color-web-soft` | `#d1fae5` | Soft tint backgrounds (emerald-100) |
| Emerald Faint | `--color-web-faint` | `#ecfdf5` | Very subtle section wash (emerald-50) |
| Emerald Pale | `--color-web-pale` | `#a7f3d0` | Text selection highlight, decorative borders (emerald-200) |

### Warm Ivory & Neutrals
| Swatch | Token | Hex | Role |
| :--- | :--- | :--- | :--- |
| Warm Ivory | `--color-ivory-50` | `#F4F2E3` | Brand identity canvas, reversed logo & storefront icon ink |
| Warm White | `--color-web-bg` | `#fdfcfa` | apnasite.studio page background (warmer than #fff, lighter than ivory) |
| Soft Parchment | `--color-ivory-100` | `#EAE7D3` | Secondary light surface, alternating sections |
| Sand Border | `--color-ivory-200` | `#DDD8BE` | Subtle hairlines & card borders on ivory |
| Pure White | `--color-white` | `#FFFFFF` | Elevated cards, forms, pricing tables |
| Cool Slate | `--color-slate-400` | `#9FA2A5` | Secondary wordmark accent, muted icons |
| Muted Text | `--color-slate-500` | `#6F7579` | Captions, metadata, helper text |
| Graphite | `--color-slate-700` | `#3E4448` | Body copy on light backgrounds |
| Charcoal | `--color-slate-900` | `#161B18` | High-contrast neutral copy |

### Accents & Semantic Status
| Swatch | Token | Hex | Role |
| :--- | :--- | :--- | :--- |
| Marigold Amber | `--color-accent-amber` | `#D97706` | Warmth, hospitality callouts, "Fast Launch" / "Popular" badges |
| Deep Marigold | `--color-accent-amber-dark` | `#B45309` | Accessible amber text on `#FEF3C7` |
| Amber Tint | `--color-accent-amber-soft` | `#FEF3C7` | Highlight badge background |
| Terracotta Clay | `--color-accent-terra` | `#C2410C` | Seasonal / regional promo highlights |
| Success | `--color-success` | `#16A34A` | WhatsApp & live status indicators (`#DCFCE7` soft) |
| Warning | `--color-warning` | `#D97706` | Caution states (`#FEF3C7` soft) |
| Error | `--color-error` | `#DC2626` | Form validation errors (`#FEE2E2` soft) |
| Info | `--color-info` | `#0284C7` | Informational banners (`#E0F2FE` soft) |

---

## 2. Typography

- **Display / Headings:** `Schibsted Grotesk` (weights `400`–`800`, tight tracking `-0.02em` to `-0.03em`)
- **Body / UI:** `Geist` (weights `400`, `500`, `600`, `line-height: 1.6`)
- **Code / Kickers / Subdomain Previews:** `Geist Mono` & `Space Mono` (e.g., `yourshop.apnasite.studio`)
- **Regional Script Fallbacks:** `Noto Sans Kannada`, `Noto Sans Telugu`, `Noto Sans Devanagari` for multi-lingual client demos.

---

## 3. Logo & Icon Usage

- **Primary Wordmark (`Assets/logo.svg`):** Pure-vector wordmark + storefront mark for `#fdfcfa` (Warm White), `#F4F2E3` (Warm Ivory), or `#FFFFFF` light backgrounds.
- **Reversed Wordmark (`Assets/logo-reversed.svg`):** Pure-vector reversed wordmark + storefront mark for `#064e3b` (Emerald Deep), `#083315` (Apna Forest), or `#023010` dark backgrounds.
- **Pure-Vector Storefront Icons (`Assets/icon.svg`, `Assets/icon-reversed.svg`, `Assets/favicon.svg`):** Infinite-scale vector versions of the rounded storefront mark (without embedded raster PNGs).
- **Clear Space:** Maintain at least `0.25×` the icon width of clear space around all logo lockups.

---

## 4. Web & Social Integration Snippet

```html
<!-- Favicons & PWA -->
<link rel="icon" href="/brand/favicon.ico" sizes="any">
<link rel="icon" href="/brand/favicon.svg" type="image/svg+xml">
<link rel="icon" type="image/png" sizes="32x32" href="/brand/favicon-32x32.png">
<link rel="icon" type="image/png" sizes="16x16" href="/brand/favicon-16x16.png">
<link rel="apple-touch-icon" sizes="180x180" href="/brand/apple-touch-icon.png">
<meta name="theme-color" content="#083315">

<!-- Open Graph / Social -->
<meta property="og:title" content="ApnaSite Studio — Fast Websites for Indian Businesses">
<meta property="og:description" content="Custom business websites, landing pages, WhatsApp & Google Maps integration built in days.">
<meta property="og:image" content="https://apnasite.studio/brand/og-image.png">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta name="twitter:card" content="summary_large_image">
```

---

## 5. Asset Inventory

- `tokens.css` & `tokens.json` — CSS custom properties & JSON design tokens
- `brand-kit.html` — Interactive visual brand sheet (open in any browser)
- `Assets/icon.svg` & `Assets/icon-reversed.svg` — Pure-vector 512×512 storefront icons
- `Assets/favicon.svg`, `Assets/favicon.ico`, `Assets/favicon-16x16.png`, `Assets/favicon-32x32.png`
- `Assets/apple-touch-icon.png` (180×180)
- `Assets/avatar-1024.png` (1024×1024 for WhatsApp Business, Instagram, LinkedIn, Google Business)
- `Assets/og-image.png` (1200×630 Open Graph share card)
- `Assets/social-banner.png` (1500×500 X / LinkedIn cover banner)
- `Assets/palette-card.png` (1600×900 shareable color palette sheet — shows brand identity palette; web interactive palette uses `#047857` as primary)


# ApnaSite Studio — Brand Guidelines & Asset Kit

**Website:** https://apnasite.studio/  
**Contact:** `hello@apnasite.studio`  
**Service Area:** Serving businesses across India  
**Positioning:** Fast, mobile-first websites, landing pages, e-commerce storefronts, and SEO/Google setup built for Indian small businesses (restaurants, salons, clinics, gyms, real estate, local shops) with WhatsApp integration and Google Maps/Business setup.

---

## 1. Color Palette

All products (`apnasite.studio`, `Leads-Dashboard`, `client-dashboard`, and vector brand assets) share one unified **Emerald & Warm Stone** palette.

### Emerald Greens
| Swatch | Token | Hex | Role |
| :--- | :--- | :--- | :--- |
| Emerald 950 | `--color-brand-950` | `#022c22` | Dark-mode canvas, deepest wordmark ink |
| Emerald Deep | `--color-brand-900` | `#064e3b` | Sticky banner, footer, sidebar, app icon background |
| Emerald Dark | `--color-brand-800` | `#065f46` | Button hover / pressed state |
| Emerald Primary | `--color-brand-700` | `#047857` | **Primary CTA buttons, links, focus rings** |
| Emerald 600 | `--color-brand-600` | `#059669` | Secondary interactive green |
| Emerald 500 | `--color-brand-500` | `#10b981` | Positive status indicators |
| Emerald 400 | `--color-brand-400` | `#34d399` | Dark-mode primary accent |
| Emerald Pale | `--color-brand-200` | `#a7f3d0` | Selection highlight, decorative borders |
| Emerald Soft | `--color-brand-100` | `#d1fae5` | Soft tint backgrounds & pill badges |
| Emerald Faint | `--color-brand-50` | `#ecfdf5` | Very subtle section wash |

### Warm Stone Neutrals
| Swatch | Token | Hex | Role |
| :--- | :--- | :--- | :--- |
| Warm White | `--color-web-bg` | `#fdfcfa` | Page background, reversed mark ink |
| Pure White | `--color-white` | `#ffffff` | Elevated cards, forms, pricing tables |
| Parchment | `--color-web-parchment` | `#f5f5f4` | Secondary light surface, alternating sections |
| Stone Border | `--color-web-border` | `#e7e5e4` | Subtle hairlines & card borders |
| Strong Border | `--color-web-border-strong` | `#d6d3d1` | Secondary button borders |
| Stone 500 | `--color-web-ink-mute` | `#78716c` | Captions, metadata, helper text |
| Stone 600 | `--color-web-ink-soft` | `#57534e` | Body copy on light backgrounds |
| Stone 700 | `--color-web-ink-strong` | `#44403c` | Strong body copy |
| Stone 900 | `--color-web-ink` | `#1c1917` | High-contrast headings & primary text |
| Cool Slate | `--color-slate-400` | `#9fa2a5` | Secondary wordmark accent |

### Accents & Semantic Status
| Swatch | Token | Hex | Role |
| :--- | :--- | :--- | :--- |
| Marigold Amber | `--color-accent-amber` | `#d97706` | Warmth, "Most Popular" / highlight badges |
| Deep Marigold | `--color-accent-amber-dark` | `#b45309` | Accessible amber text on `#fef3c7` |
| Amber Tint | `--color-accent-amber-soft` | `#fef3c7` | Highlight badge background |
| Terracotta Clay | `--color-accent-terra` | `#c2410c` | Seasonal / regional promo highlights |
| Success | `--color-success` | `#047857` | WhatsApp & live status indicators (`#d1fae5` soft) |
| Warning | `--color-warning` | `#d97706` | Caution states (`#fef3c7` soft) |
| Error | `--color-error` | `#dc2626` | Form validation errors (`#fee2e2` soft) |
| Info | `--color-info` | `#0284c7` | Informational banners (`#e0f2fe` soft) |

---

## 2. Typography

- **Display / Headings:** `Schibsted Grotesk` (weights `400`–`800`, tight tracking `-0.02em` to `-0.03em`)
- **Body / UI:** `Geist` (weights `400`, `500`, `600`, `line-height: 1.6`)
- **Code / Kickers / Subdomain Previews:** `Geist Mono` & `Space Mono` (e.g., `yourshop.apnasite.studio`)
- **Regional Script Fallbacks:** `Noto Sans Kannada`, `Noto Sans Telugu`, `Noto Sans Devanagari` for multi-lingual client demos.

---

## 3. Logo & Icon Usage

- **Primary Wordmark (`Assets/logo.svg`):** Pure-vector wordmark + storefront mark for `#fdfcfa` (Warm White) or `#ffffff` light backgrounds.
- **Reversed Wordmark (`Assets/logo-reversed.svg`):** Pure-vector reversed wordmark + storefront mark for `#064e3b` (Emerald Deep) or `#022c22` (Emerald 950) dark backgrounds.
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
<meta name="theme-color" content="#064e3b">

<!-- Open Graph / Social -->
<meta property="og:title" content="ApnaSite Studio — Fast Websites for Indian Businesses">
<meta property="og:description" content="Custom business websites, landing pages, WhatsApp & Google Maps integration built in days.">
<meta property="og:image" content="https://apnasite.studio/brand/og-image.png">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta name="twitter:card" content="summary_large_image">
```

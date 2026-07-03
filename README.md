# UpWest Salon — Service Menu

A single-page, print-friendly service menu built to match the UpWest Salon logo (deep bronze/olive background, warm gold serif type).

## Deploy to Vercel

**Option A — Vercel dashboard (no CLI needed)**
1. Go to vercel.com → Add New → Project → "Deploy without Git" / drag-and-drop.
2. Drag this whole folder in.
3. Deploy. That's it — no build step required, it's static HTML.

**Option B — CLI**
```
npm i -g vercel
cd upwest-salon-menu
vercel
```

## Editing prices or services

Everything lives in `index.html`. Each service is a block that looks like:

```html
<li class="item">
  <span class="item-name-wrap">
    <span class="item-name">Women's Haircut</span>
    <span class="item-desc">Consultation, shampoo & blow-dry finish</span>
  </span>
  <span class="leader"></span>
  <span class="price">$65</span>
</li>
```

- `item-name` — service name
- `item-desc` — optional subtext (delete the whole `<span class="item-desc">` line if you don't want one)
- `price` — price or "From $X" / "By Quote"

To add a new category, copy an entire `<section class="category">...</section>" block and change the `cat-title` and items inside.

**Placeholder content to update before launch:**
- All prices are samples — replace with your real pricing.
- Hours in the footer are placeholders.
- Phone number is already live: `904-654-2418` (tel link included).

## About the logo

The logo is embedded directly in `index.html` as an inline SVG (vector), traced from your original artwork with the background removed. It scales cleanly to any size/resolution and recolors via the `--gold` CSS variable — no separate image file needed for the site to work. `logo.svg` and `logo.png` are included in this folder as standalone copies if you want the mark for business cards, signage, etc.


## Print

The page includes a dedicated print stylesheet — it flips to a cream/ink palette so it prints cleanly (no dark background wasting toner) and keeps categories from splitting across pages. Just use your browser's Print / Save as PDF.

## Later: converting to React

This is plain HTML/CSS on purpose so it's zero-dependency today. When you're ready to move it into a React app, the CSS is already token-based (see the `:root` custom properties at the top of the `<style>` block) — those map cleanly onto a theme file, and each `<section class="category">` maps to a `<MenuCategory>` component with an array of `{ name, desc, price }` items.

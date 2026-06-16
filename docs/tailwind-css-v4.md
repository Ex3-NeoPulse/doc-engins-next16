# Tailwind CSS v4 — CSS-First Styling

> Last updated: May 24, 2026

## Major Changes from v3 → v4

Tailwind CSS v4 is a complete rewrite using CSS as the source of truth instead of JavaScript configuration.

| Feature | Tailwind CSS v3 | Tailwind CSS v4 | Status |
|---|---|---|---|
| **Config file** | `tailwind.config.js` | ❌ None — use CSS | ✅ Breaking change |
| **CSS import** | `@tailwind base; @tailwind components; @tailwind utilities;` | `@import "tailwindcss";` | ✅ Simplified |
| **Theme config** | JavaScript `theme: { extend: {...} }` | CSS `@theme { ... }` block | ✅ Cleaner |
| **Custom utilities** | `plugin()` function | CSS `@utility { ... }` block | ✅ More intuitive |
| **Custom variants** | `addVariant()` function | CSS `@variant { ... }` block | ✅ CSS-native |
| **Bundler integration** | `postcss-loader` | `@tailwindcss/postcss` or `@tailwindcss/webpack` | ✅ Automatic |

## Getting Started with v4

### CSS Import
In `app/globals.css`, replace the old v3 imports:

```css
/* ❌ Old (v3) */
@tailwind base;
@tailwind components;
@tailwind utilities;

/* ✅ New (v4) */
@import "tailwindcss";
```

That's it! Everything is included in one import.

### Default CSS Variables
v4 comes with built-in CSS variables for colors, spacing, and more. You can override them:

```css
@import "tailwindcss";

:root {
  --primary: #3b82f6;
  --secondary: #8b5cf6;
  --background: #ffffff;
  --foreground: #000000;
  --radius: 4px;
}

@media (prefers-color-scheme: dark) {
  :root {
    --background: #1a1a1a;
    --foreground: #ffffff;
  }
}
```

## Using CSS Variables in v4

### In Tailwind Utilities
Reference CSS variables directly in Tailwind classes:

```html
<div class="bg-[color:var(--primary)] text-[color:var(--foreground)]">
  Content with theme colors
</div>
```

### In Inline Styles (Preferred)
For dynamic, theme-aware styling:

```typescript
export default function Button() {
  return (
    <button style={{
      backgroundColor: 'var(--primary)',
      color: 'var(--foreground)',
      borderRadius: 'var(--radius)'
    }}>
      Click me
    </button>
  )
}
```

### Define Custom Utilities with `@utility`
Create reusable utility classes in CSS:

```css
@import "tailwindcss";

@utility my-button {
  @apply px-4 py-2 rounded text-white;
  background-color: var(--primary);
  transition: opacity 200ms;
  
  &:hover {
    opacity: 0.9;
  }
}
```

Then use in HTML:
```html
<button class="my-button">Click me</button>
```

## Custom Themes in v4

### Define Theme Colors in CSS
Instead of `tailwind.config.js`, add a `@theme` block:

```css
@import "tailwindcss";

@theme {
  --color-primary: #3b82f6;
  --color-secondary: #8b5cf6;
  --color-success: #10b981;
  --color-error: #ef4444;
  
  --spacing-gutter: 2rem;
  --spacing-header: 4rem;
  
  --rounded-button: 8px;
  --rounded-card: 12px;
}
```

Use in Tailwind classes:
```html
<div class="bg-primary text-white rounded-[var(--rounded-card)]">
  Themed card
</div>
```

### Multiple Themes with CSS Classes
Define different theme CSS files for different contexts:

```css
/* app/globals.css */
@import "tailwindcss";

/* Load theme-specific files */
@import "url(/styles/themes/cyberpunk.css");
```

```css
/* styles/themes/cyberpunk.css */
:root {
  --primary: #00d9ff;
  --secondary: #ff006e;
  --background: #0a0e27;
  --foreground: #ffffff;
}

html.theme-cyberpunk {
  --primary: #00d9ff;
  --secondary: #ff006e;
  --background: #0a0e27;
  --foreground: #ffffff;
}
```

```css
/* styles/themes/minimal.css */
html.theme-minimal {
  --primary: #111827;
  --secondary: #6b7280;
  --background: #ffffff;
  --foreground: #111827;
}
```

Then switch themes by adding a class to `<html>`:

```typescript
// app/(shop)/layout.tsx
export default function ShopLayout({ children }) {
  const theme = 'theme-cyberpunk' // or 'theme-minimal'
  
  return (
    <html className={theme}>
      <body>{children}</body>
    </html>
  )
}
```

## v4.2 Features (Latest — May 2026)

### Webpack Loader (Performance)
If you want faster builds:

```bash
pnpm add --save-dev @tailwindcss/webpack
```

Update `postcss.config.mjs`:
```javascript
export default {
  plugins: {
    '@tailwindcss/webpack': {},
  },
}
```

The `@tailwindcss/webpack` loader is **2x faster** than `@tailwindcss/postcss` for large projects.

### New Color Palettes
v4.2 adds new color palettes: `mauve`, `olive`, `mist`, `taupe`

```css
@utility my-muted-bg {
  @apply bg-mauve-100 text-mauve-900;
}
```

### Logical Property Utilities
For RTL language support:

```html
<!-- Margin block start / end -->
<div class="mbs-4 mbe-2">RTL-safe margins</div>

<!-- Padding inline start / end -->
<div class="pis-8 pie-4">RTL-safe padding</div>

<!-- Inset inline start / end (for positioning) -->
<div class="inset-s-0 inset-e-0">RTL-safe absolute positioning</div>
```

### Font Features Utility
Control OpenType features:

```html
<div class="font-features-[c2sc,smcp]">
  Small caps text
</div>
```

## v4.3 Features (Latest — May 2026)

### Scrollbar Styling
Style scrollbars without custom CSS:

```html
<!-- Thin scrollbar -->
<div class="scrollbar-thin overflow-y-auto">
  Long content here
</div>

<!-- Custom scrollbar colors -->
<div class="scrollbar-thin scrollbar-thumb-blue-500 scrollbar-track-gray-100">
  Long content here
</div>
```

Available utilities:
- `scrollbar-thin` — Thinner scrollbar
- `scrollbar-none` — Hide scrollbar
- `scrollbar-auto` — Default scrollbar
- `scrollbar-thumb-*` — Thumb color
- `scrollbar-track-*` — Track color
- `scrollbar-gutter-stable` — Prevent layout shift

### Zoom Utility
CSS zoom support:

```html
<div class="zoom-150">Zoomed 1.5x</div>
<img src="image.jpg" class="zoom-75" />
```

### Tab Utility
Control tab character width:

```html
<pre class="tab-8 font-mono">
  Code with 8-space tabs
</pre>
```

### Container Queries (Enhanced)
Use `@container-size` for height-based container queries:

```css
@container (min-height: 500px) {
  .card {
    @apply grid grid-cols-2;
  }
}
```

## Quick Reference: Common Use Cases

### Dark Mode
```css
@import "tailwindcss";

:root {
  --foreground: #000;
  --background: #fff;
}

@media (prefers-color-scheme: dark) {
  :root {
    --foreground: #fff;
    --background: #1a1a1a;
  }
}
```

```typescript
export default function Component() {
  return (
    <div style={{
      backgroundColor: 'var(--background)',
      color: 'var(--foreground)'
    }}>
      Content respects dark mode
    </div>
  )
}
```

### Responsive Utilities
```html
<!-- Mobile: 1 column, Tablet: 2 columns, Desktop: 3 columns -->
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
</div>
```

### Hover & Focus States
```html
<!-- Use group for parent-child interactions -->
<div class="group cursor-pointer">
  <div class="group-hover:text-blue-500">
    Text changes on parent hover
  </div>
</div>
```

### Custom Animations
```css
@import "tailwindcss";

@utility animate-pulse-slow {
  animation: pulse 3s cubic-bezier(0.4, 0, 0.6, 1) infinite;
}
```

```html
<div class="animate-pulse-slow">Slowly pulsing element</div>
```

## Migration Checklist

If migrating from Tailwind v3:

- [ ] Delete `tailwind.config.js`
- [ ] Update CSS imports in `globals.css`: `@import "tailwindcss"`
- [ ] Move theme config from JS to CSS (or remove if using defaults)
- [ ] Test all colors, spacing, and custom utilities
- [ ] Use `var(--color)` syntax instead of hardcoded Tailwind colors
- [ ] Update `postcss.config.mjs` if using custom plugins
- [ ] Run `pnpm build` and check for errors

## Troubleshooting

### Colors not working
- Check CSS variable syntax: `--color-primary` not `colorPrimary`
- Use in classes: `class="bg-[color:var(--color-primary)]"`
- Or use inline styles: `style={{ backgroundColor: 'var(--color-primary)' }}`

### Custom utilities not recognized
- Ensure `@utility` block is inside a `@media` or at root level
- Check syntax: `@utility my-name { ... }`
- Rebuild: `pnpm build`

### Scrollbar not visible
- Ensure content overflows: `overflow-y-auto` or `overflow-x-auto`
- Use `scrollbar-thin` on the scrolling container, not parent

## Resources

- **Official Tailwind CSS v4 Docs:** https://tailwindcss.com
- **Upgrade Guide:** https://tailwindcss.com/docs/v4-upgrade-guide
- **Migration Tool:** Run `npm install -D @tailwindcss/cli && npx tailwindcss init` for help

---

**Next:** Read [Proxy.ts Guide](proxy-ts.md) for request handling.
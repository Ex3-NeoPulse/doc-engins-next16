# Next.js 16.2.6 Project Overview

> Last updated: May 24, 2026

## Stack Summary

This is a **full-stack e-commerce platform** built with cutting-edge Next.js technologies:

| Technology | Version | Purpose |
|---|---|---|
| **Next.js** | 16.2.6 | Framework (App Router) |
| **React** | 19.2.4 | UI library |
| **TypeScript** | 5 | Type safety |
| **Tailwind CSS** | v4 | Styling (CSS-first) |
| **Supabase** | Latest | PostgreSQL + RLS |
| **NextAuth.js** | v4 | Authentication |
| **Zustand** | v5 | State management |
| **Stripe** | Latest | Payment processing |
| **pnpm** | Latest | Package manager |

## Project Structure

```
app/
├── layout.tsx                    # Root layout (bare — <Providers> only)
├── globals.css                   # Global styles + CSS variables
├── providers.tsx                 # NextAuth, CartSync, other providers
├── (auth)/                       # Route group: login/register
│   ├── login/page.tsx
│   └── register/page.tsx
├── (shop)/                       # Route group: customer-facing shop
│   ├── layout.tsx               # Header, footer, theme engine
│   ├── page.tsx                 # Homepage
│   ├── products/
│   ├── cart/
│   ├── checkout/
│   └── [other pages]
└── admin/                        # Admin routes
    ├── layout.tsx               # Sidebar, session guard
    └── dashboard/
components/
├── shop/                        # Shop-specific components only
│   ├── layout/                  # SiteHeader, SiteFooter
│   ├── modules/                 # ProductCard, UI components
│   └── theme/                   # ThemePreviewManager
└── admin/                       # Admin-specific components
lib/
├── supabaseClient.ts           # Shared DB client
├── auth.ts                      # Auth utilities
├── siteConfig.ts               # Theme & site config
├── stripe.ts                    # Stripe helpers
└── [other utilities]
store/
└── useCartStore.ts             # Zustand cart store
proxy.ts                         # Request handling (next-gen middleware)
```

## ⚠️ Critical Warnings

### Version Compatibility
- **This is Next.js 16.2.6**, not older versions from your training data
- APIs may differ significantly from Next.js 13–15
- Always check `node_modules/next/dist/docs/` for official guides

### Breaking Changes (v16.0.0)
| Old | New | Status |
|---|---|---|
| `middleware.ts` | `proxy.ts` | ❌ Deprecated |
| `getServerSideProps` | Server Components | ❌ Deprecated |
| `getStaticProps` | `generateStaticParams` | ❌ Deprecated |
| `next/router` | `next/navigation` | ❌ Deprecated |

### Turbopack vs Webpack
- **Next.js 16:** Turbopack is the **default** bundler
- **This project:** Intentionally opts out via `--webpack` flag in `package.json`
  - To use Turbopack: Remove `--webpack` from scripts
  - Turbopack is faster but may have compatibility issues with some packages

## Environment Variables

Create `.env.local` with:

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://mculatbcnsowekoryzcy.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=sb_publishable_QHNa-oKfUvYgmBaYm0zUqA_nS71jA-n

# NextAuth (optional — check if NEXTAUTH_SECRET is actually required)
# NEXTAUTH_SECRET=your-secret-here (not used in this project)

# Stripe (set in production)
# NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
# STRIPE_SECRET_KEY=sk_test_... (server-only, in .env.local)
```

## Running the Project

### Development
```bash
pnpm dev      # Runs with Webpack (project-specific opt-out)
              # Starts on http://localhost:3000
```

### Production
```bash
pnpm build    # Creates optimized build
pnpm start    # Starts production server
```

### Code Quality
```bash
pnpm lint     # ESLint check
pnpm lint:fix # Fix linting issues
```

## Key Concepts

### App Router (vs Pages Router)
- All routes live in `app/` directory
- File-based routing: `app/products/[id]/page.tsx` → `/products/:id`
- Route groups: `(auth)`, `(shop)` — for organizing routes without affecting URLs
- Layouts: `layout.tsx` files provide shared UI for a route segment and its children

### Server Components vs Client Components
- **Default:** Server Components (faster, secure data fetching)
- **Use `"use client"`** only when needed: event handlers, hooks, browser APIs

### CSS Variables (Theming)
- Defined in `app/globals.css`: `--primary`, `--secondary`, `--background`, `--foreground`, etc.
- Apply theme classes to `<html>`: `<html className="theme-cyberpunk">`
- Custom theme CSS in `styles/themes/cyberpunk.css`, etc.

### Zustand Store
```typescript
import { useCartStore } from '@/store/useCartStore'

// In a component:
const { cart, addItem } = useCartStore()
```

### Authentication (NextAuth v4)
```typescript
// Client component
import { useSession } from 'next-auth/react'
const { data: session } = useSession()

// Server component
import { getServerSession } from 'next-auth'
const session = await getServerSession()
```

## Database Layer

### Supabase
- PostgreSQL with Row Level Security (RLS)
- Tables: `users`, `products`, `orders`, `order_items`, `license_keys`, `site_config`, `live_streams`
- Import shared client: `import { supabaseClient } from "@/lib/supabaseClient"`

### Fallback Data
- If Supabase is unavailable, the app loads fallback data from `lib/products.ts`
- Ensures uptime during DB maintenance

## Styling

### Tailwind CSS v4 (CSS-First)
- No `tailwind.config.js` — uses CSS instead
- Import in `globals.css`: `@import "tailwindcss"`
- Define custom utilities with `@utility`, themes with `@theme`
- New features in v4.2–v4.3: scrollbar utilities, logical properties, container queries

### Theme Engine
- Site config stored in Supabase `site_config` table
- Fetched in `app/(shop)/layout.tsx`
- Client-side fallback in `localStorage`
- Admin layout uses hardcoded slate colors (NOT affected by shop themes)

## Payment Processing

### Stripe Integration
- Publishable key (client): `pk_test_...`
- Secret key (server-only): `sk_test_...`
- Prefer Restricted API Keys (RAKs) for security
- Use **Stripe Checkout** or **Payment Element** for payment UI
- Never hardcode `payment_method_types` — let Stripe decide dynamically

## Performance Considerations

### Next.js 16 Optimizations
- **Image optimization:** Always use `next/image`
- **Link prefetching:** Use `next/link` for instant navigation
- **Code splitting:** Automatic per-route

### Turbopack Impact
- Faster dev builds (if enabled)
- May have compatibility issues — use Webpack by default
- Switch with: Remove `--webpack` from `package.json` scripts

## Common Tasks

### Creating a New Route
```bash
# Create: app/(shop)/new-page/page.tsx
# URL: /new-page
```

### Adding a Server Component with Data
```typescript
// app/(shop)/products/page.tsx
import { supabaseClient } from '@/lib/supabaseClient'

export default async function ProductsPage() {
  const { data: products } = await supabaseClient
    .from('products')
    .select()
  
  return <div>{/* render products */}</div>
}
```

### Adding a Client Component with Interactivity
```typescript
'use client'

import { useState } from 'react'

export default function Counter() {
  const [count, setCount] = useState(0)
  return <button onClick={() => setCount(count + 1)}>{count}</button>
}
```

## Deployment

### Vercel (Recommended)
```bash
# Push to GitHub, connect repo on Vercel
# Environment variables: Set in Vercel dashboard
# Automatic deployments on push
```

### Docker / Self-Hosted
```bash
pnpm build
pnpm start
```

## Resources

- **Official Next.js 16 Docs:** https://nextjs.org
- **App Router Guide:** https://nextjs.org/docs/app
- **Deployment:** https://nextjs.org/docs/deployment

---

**Next:** Read [Architecture Rules](architecture.md) for detailed guidelines on routing, auth, and styling.
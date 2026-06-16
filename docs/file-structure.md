# File Structure & Component Organization

> Last updated: May 24, 2026

## Project File Layout

```
ecommerce-v1.2-kiro/
├── app/                          # App Router routes and layouts
│   ├── layout.tsx               # Root layout (providers only)
│   ├── globals.css              # Global styles + CSS variables
│   ├── providers.tsx            # NextAuth, CartSync, other providers
│   ├── (auth)/                  # Route group: authentication
│   │   ├── login/
│   │   │   └── page.tsx
│   │   ├── register/
│   │   │   └── page.tsx
│   │   └── layout.tsx
│   ├── (shop)/                  # Route group: shop pages
│   │   ├── layout.tsx           # Header, footer, theme engine
│   │   ├── page.tsx             # Homepage (/)
│   │   ├── products/
│   │   │   ├── page.tsx         # Product listing
│   │   │   └── [id]/
│   │   │       └── page.tsx     # Product detail
│   │   ├── cart/
│   │   │   └── page.tsx
│   │   ├── checkout/
│   │   │   └── page.tsx
│   │   ├── about/
│   │   │   └── page.tsx
│   │   ├── contact/
│   │   │   └── page.tsx
│   │   ├── faq/
│   │   │   └── page.tsx
│   │   └── shipping/
│   │       └── page.tsx
│   ├── admin/                   # Admin routes
│   │   ├── layout.tsx           # Admin sidebar layout
│   │   └── dashboard/
│   │       └── page.tsx
│   └── api/                     # API routes (Route Handlers)
│       ├── auth/
│       │   ├── [...nextauth]/
│       │   │   └── route.ts     # NextAuth configuration
│       │   └── register/
│       │       └── route.ts     # User registration
│       └── cart/
│           └── sync/
│               └── route.ts     # Cart sync endpoint
│
├── components/                   # Reusable components
│   ├── CartSync.tsx             # Cart sync client component (shared)
│   ├── shop/                    # Shop-specific components ONLY
│   │   ├── layout/
│   │   │   ├── SiteHeader.tsx
│   │   │   └── SiteFooter.tsx
│   │   ├── modules/             # Feature components
│   │   │   ├── ProductCard.tsx
│   │   │   └── [other components]
│   │   └── theme/
│   │       └── ThemePreviewManager.tsx
│   └── admin/                   # Admin-specific components (prepared)
│       ├── Sidebar.tsx
│       └── [other components]
│
├── hooks/                       # Custom React hooks
│   └── useCart.ts              # Cart hook
│
├── lib/                         # Server-side utilities & helpers
│   ├── supabaseClient.ts       # Shared Supabase client
│   ├── auth.ts                  # Auth utilities
│   ├── db.ts                    # Database helpers
│   ├── products.ts              # Products data & fallback
│   ├── orders.ts                # Order management
│   ├── siteConfig.ts            # Site config fetching
│   ├── stripe.ts                # Stripe helpers
│   ├── kshop.ts                 # Kshop integration
│   ├── liveCommerce.ts          # Live commerce features
│   ├── lnbits.ts                # LNbits integration
│   ├── maemanee.ts              # Maemanee integration
│   └── opennode.ts              # OpenNode integration
│
├── services/                    # Higher-level service layer
│   ├── auth-service.ts
│   └── product-service.ts
│
├── store/                       # Zustand state stores
│   ├── useCartStore.ts         # Cart state
│   └── cart-store.ts           # (alternative cart store)
│
├── styles/                      # Theme CSS files
│   └── themes/
│       ├── cyberpunk.css
│       ├── minimal.css
│       └── warm.css
│
├── public/                      # Static assets
│   └── images/
│
├── types/                       # TypeScript type definitions
│   └── [type files]
│
├── proxy.ts                     # Request handler (replaces middleware)
├── next.config.ts              # Next.js configuration
├── tsconfig.json               # TypeScript configuration
├── postcss.config.mjs          # PostCSS configuration
├── tailwind.config.mjs         # Tailwind config (if exists)
├── package.json
├── pnpm-lock.yaml
├── eslint.config.mjs           # ESLint configuration
│
└── [config files]
```

## Directory Purposes

### `app/` — Routes & Layouts
- **Top-level files:** Global setup
  - `layout.tsx` — Root layout (wraps all pages)
  - `globals.css` — Global styles, CSS variables, Tailwind import
  - `providers.tsx` — Client providers (NextAuth, Zustand, etc.)

- **Route groups:** Organize routes without affecting URLs
  - `(auth)/` → Login, register (no header/footer)
  - `(shop)/` → Customer-facing pages (with header/footer, theme)
  - `admin/` → Admin pages (protected, different layout)

- **API routes:** `api/` folder with `route.ts` files
  - `api/auth/[...nextauth]/route.ts` — Authentication
  - `api/cart/sync/route.ts` — Cart synchronization
  - Other API endpoints

### `components/` — Reusable UI Components

#### `shop/` — Shop-Specific Components
- **⚠️ IMPORTANT:** These components are shop-specific
- Imported ONLY in `app/(shop)/layout.tsx` and its child pages
- Never use shop components in admin pages

```typescript
// ✅ Correct — in app/(shop)/page.tsx
import { ProductCard } from '@/components/shop/modules/ProductCard'

// ❌ Wrong — in app/admin/dashboard/page.tsx
import { ProductCard } from '@/components/shop/modules/ProductCard'
```

**Subdirectories:**
- `layout/` — SiteHeader, SiteFooter (navigation)
- `modules/` — Feature components (ProductCard, etc.)
- `theme/` — ThemePreviewManager (theme switching)

#### `admin/` — Admin-Specific Components
- Prepared for future admin UI
- Imported ONLY in `app/admin/layout.tsx` and child pages

#### `CartSync.tsx` — Shared Component
- Used in `app/providers.tsx`
- Syncs cart state to Supabase on login
- Works in both shop and admin contexts

### `lib/` — Server-Side Utilities
These are **server-only** modules (imported in Server Components or Route Handlers).

| File | Purpose |
|---|---|
| `supabaseClient.ts` | Shared Supabase client (import everywhere) |
| `auth.ts` | Authentication helpers, JWT validation |
| `db.ts` | Database query helpers |
| `products.ts` | Product fetching + fallback data |
| `orders.ts` | Order management, creation, status |
| `siteConfig.ts` | Fetch dynamic site config from DB |
| `stripe.ts` | Stripe API wrappers, payment helpers |
| `kshop.ts` | K-shop integration |
| `liveCommerce.ts` | Live commerce features |
| `lnbits.ts` | LNbits wallet integration |
| `maemanee.ts` | Maemanee payment integration |
| `opennode.ts` | OpenNode payment integration |

### `services/` — Higher-Level Service Abstraction
- Wrap multiple `lib/` utilities
- Business logic layer
- Example: `auth-service.ts` might handle login flow, session creation, etc.

### `store/` — Zustand State Management
- `useCartStore.ts` — Cart state (add/remove items, total price, etc.)
- Single source of truth for client-side state
- Syncs to Supabase when needed

### `styles/` — Theme CSS Files
- `themes/cyberpunk.css` — Cyberpunk theme colors
- `themes/minimal.css` — Minimal theme colors
- `themes/warm.css` — Warm commerce theme colors

Each file sets CSS variables for a specific theme class:

```css
/* styles/themes/cyberpunk.css */
html.theme-cyberpunk {
  --primary: #00d9ff;
  --secondary: #ff006e;
  --background: #0a0e27;
  --foreground: #ffffff;
}
```

### `public/` — Static Assets
- Served at `/` root
- `public/images/` → `/images/`
- Use in `next/image`: `src="/images/logo.png"`

### `types/` — TypeScript Definitions
- Shared type definitions
- Example: `User`, `Product`, `Order`, etc.

## Key Files to Know

### Configuration Files

| File | Purpose |
|---|---|
| `next.config.ts` | Next.js config (webpack opt-out, redirects, etc.) |
| `tsconfig.json` | TypeScript compiler options, path aliases |
| `postcss.config.mjs` | PostCSS plugins (includes Tailwind) |
| `package.json` | Dependencies, scripts, project metadata |
| `pnpm-lock.yaml` | Lockfile (use `pnpm install` to restore) |

### Root Layout Files

| File | Purpose |
|---|---|
| `app/layout.tsx` | Root layout (bare, providers only) |
| `app/globals.css` | Global styles, CSS variables, Tailwind import |
| `app/providers.tsx` | Client-side providers (NextAuth, Zustand, etc.) |

### Shop Layout

| File | Purpose |
|---|---|
| `app/(shop)/layout.tsx` | Shop layout (header, footer, theme) |
| `app/(shop)/page.tsx` | Homepage (`/`) |
| `components/shop/layout/SiteHeader.tsx` | Navigation header |
| `components/shop/layout/SiteFooter.tsx` | Footer |

### Admin Layout

| File | Purpose |
|---|---|
| `app/admin/layout.tsx` | Admin layout (sidebar, session guard) |
| `app/admin/dashboard/page.tsx` | Admin dashboard |

### Authentication

| File | Purpose |
|---|---|
| `app/api/auth/[...nextauth]/route.ts` | NextAuth.js configuration |
| `app/api/auth/register/route.ts` | User registration endpoint |
| `lib/auth.ts` | Auth utilities (JWT, sessions, etc.) |

## Layout Nesting Rules

When a user visits `/products`, they see this hierarchy:

1. **Root Layout** (`app/layout.tsx`)
   - Contains: `<html>`, `<body>`, `<Providers>`
   - Wraps all pages

2. **Shop Layout** (`app/(shop)/layout.tsx`)
   - Contains: `<SiteHeader />`, navigation, theme engine
   - Wraps: `/products`, `/cart`, `/about`, etc.

3. **Page Component** (`app/(shop)/products/page.tsx`)
   - The actual page content

```
<html>                              {/* app/layout.tsx */}
  <body>
    <Providers>
      <SiteHeader />                {/* app/(shop)/layout.tsx */}
      <main>
        {/* Content from app/(shop)/products/page.tsx */}
      </main>
      <SiteFooter />
    </Providers>
  </body>
</html>
```

## Component Scoping

### ✅ Correct Component Imports

```typescript
// In app/(shop)/page.tsx
import { ProductCard } from '@/components/shop/modules/ProductCard'  // ✅ OK
import { SiteHeader } from '@/components/shop/layout/SiteHeader'     // ✅ OK

// In app/admin/dashboard/page.tsx
import { Sidebar } from '@/components/admin/Sidebar'                 // ✅ OK
import { ProductCard } from '@/components/shop/modules/ProductCard'  // ❌ NO!
```

### ❌ Wrong Component Imports

```typescript
// ❌ Wrong: Using shop components in admin
import { ProductCard } from '@/components/shop/modules/ProductCard'

// ❌ Wrong: Using admin components in shop
import { Sidebar } from '@/components/admin/Sidebar'
```

## Environment Variables

### File: `.env.local` (not committed to Git)

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://...
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=sb_publishable_...

# Stripe (server-only)
STRIPE_SECRET_KEY=sk_test_...
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...

# NextAuth (optional)
# NEXTAUTH_SECRET=... (not required in this project)

# Other integrations
# OPENNODE_API_KEY=...
# LNBITS_API_URL=...
```

### Variables Naming
- `NEXT_PUBLIC_*` — Exposed to browser (client-side)
- No prefix — Server-only (keep secret)

## Code Organization Tips

### Prefer Server Components
```typescript
// ✅ Default: Server Component
export default async function Page() {
  const data = await fetch(...)
  return <div>{data}</div>
}
```

### Use `"use client"` Sparingly
```typescript
'use client'

// ✅ Only when needed: event handlers, hooks, browser APIs
import { useState } from 'react'

export default function Counter() {
  const [count, setCount] = useState(0)
  return <button onClick={() => setCount(count + 1)}>{count}</button>
}
```

### Keep Styles in Globals or Tailwind
```css
/* ✅ In app/globals.css */
@import "tailwindcss";

:root {
  --primary: #3b82f6;
}

/* Or use Tailwind utilities in JSX */
<div className="bg-blue-500 text-white">
```

---

**Next:** Read [Architecture Rules](architecture.md) for patterns and best practices.
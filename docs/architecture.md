# Architecture Rules & Patterns

> Last updated: May 24, 2026

This document covers the key architectural patterns used in Next.js 16 projects.

## Routing & App Router

### Route Structure
- All routes live in the `app/` directory
- **Route groups** use parentheses: `(auth)`, `(shop)` — these don't appear in URLs
- **Dynamic segments** use brackets: `[id]`, `[[...slug]]` for catch-all routes
- **API routes** use `route.ts` files instead of `/api/` folder functions

### Route Organization

```
app/
├── (auth)/
│   ├── login/page.tsx           → /login
│   ├── register/page.tsx        → /register
│   └── layout.tsx               # No header/footer
├── (shop)/
│   ├── layout.tsx               # Header, footer, theme
│   ├── page.tsx                 → /
│   ├── products/page.tsx        → /products
│   ├── products/[id]/page.tsx   → /products/:id
│   ├── cart/page.tsx            → /cart
│   └── checkout/page.tsx        → /checkout
├── admin/
│   ├── layout.tsx               # Sidebar layout
│   └── dashboard/page.tsx       → /admin/dashboard
└── api/
    ├── auth/[...nextauth]/route.ts
    ├── cart/sync/route.ts
    └── [other routes]
```

### Layout Hierarchy (ซ้อน Nested)

| Layout | File | Contains | Header/Footer | Theme |
|---|---|---|---|---|
| **Root** | `app/layout.tsx` | Everything | ❌ | ❌ |
| **Shop** | `app/(shop)/layout.tsx` | Shop pages only | ✅ | ✅ |
| **Admin** | `app/admin/layout.tsx` | Admin pages only | Sidebar | ❌ |
| **(Auth)** | `app/(auth)/layout.tsx` | Login/Register | ❌ | ❌ |

**Important:** Layouts nest. A page in `app/(shop)/products/page.tsx` uses both `app/layout.tsx` AND `app/(shop)/layout.tsx`.

### Server vs Client Components

**Default to Server Components** for:
- Data fetching
- Secure backend access
- Direct database queries
- Keeping secrets (API keys)

```typescript
// ✅ Server Component (default)
export default async function ProductsPage() {
  const products = await fetchProducts()
  return <div>{/* render */}</div>
}
```

**Use `"use client"` only for:**
- Event handlers (`onClick`, `onChange`, etc.)
- React hooks (`useState`, `useEffect`, `useContext`, etc.)
- Browser APIs (`localStorage`, `window`, `navigator`, etc.)
- Real-time updates

```typescript
'use client'

import { useState } from 'react'

export default function Counter() {
  const [count, setCount] = useState(0)
  return <button onClick={() => setCount(count + 1)}>{count}</button>
}
```

## Authentication

### NextAuth.js v4
- Configuration: `app/api/auth/[...nextauth]/route.ts`
- Credentials-based login + Supabase provider (optional)
- Session storage: Database (Supabase)

### Session Access

**In Client Components:**
```typescript
'use client'

import { useSession } from 'next-auth/react'

export default function ClientComponent() {
  const { data: session, status } = useSession()
  
  if (status === 'loading') return <div>Loading...</div>
  if (status === 'unauthenticated') return <div>Not logged in</div>
  
  return <div>Welcome, {session.user.email}</div>
}
```

**In Server Components:**
```typescript
import { getServerSession } from 'next-auth'

export default async function ServerComponent() {
  const session = await getServerSession()
  
  if (!session) {
    redirect('/login')
  }
  
  return <div>Welcome, {session.user.email}</div>
}
```

### ⚠️ Authentication Rules
- ❌ **Do NOT** use `middleware.ts` for auth checks — use `proxy.ts` (see [Proxy.ts Guide](proxy-ts.md))
- ✅ **DO** check auth inside Server Components or Server Functions
- ✅ **DO** use `getServerSession()` for server-side auth
- ✅ **DO** use `useSession()` for client-side auth

## Styling

### Tailwind CSS v4 (CSS-First)

#### Configuration
- **NO** `tailwind.config.js` file
- Configuration lives in CSS
- Import statement in `app/globals.css`:

```css
@import "tailwindcss";

/* Custom theme variables */
:root {
  --primary: #3b82f6;
  --secondary: #8b5cf6;
  --background: #ffffff;
  --foreground: #000000;
  --radius: 4px;
}

/* Dark mode */
@media (prefers-color-scheme: dark) {
  :root {
    --background: #1a1a1a;
    --foreground: #ffffff;
  }
}
```

#### Using CSS Variables in Components
```typescript
export default function Button() {
  return (
    <button style={{ 
      backgroundColor: 'var(--primary)',
      borderRadius: 'var(--radius)'
    }}>
      Click me
    </button>
  )
}
```

#### ❌ Don't Use Tailwind Color Classes for Theme Colors
```typescript
// ❌ WRONG — hardcoded colors don't respect theme changes
<div className="bg-slate-900 text-white">

// ✅ CORRECT — uses CSS variables
<div style={{ 
  backgroundColor: 'var(--primary)',
  color: 'var(--foreground)'
}}>
```

### Theme System

#### Theme Classes (Applied to `<html>`)
```typescript
<html className="theme-cyberpunk">
  {/* All children inherit this theme */}
</html>
```

#### Available Themes
- `theme-cyberpunk` → `styles/themes/cyberpunk.css`
- `theme-minimal` → `styles/themes/minimal.css`
- `theme-warm` → `styles/themes/warm.css`

#### Theme CSS Files
```css
/* styles/themes/cyberpunk.css */
html.theme-cyberpunk {
  --primary: #00d9ff;
  --secondary: #ff006e;
  --background: #0a0e27;
  --foreground: #ffffff;
}
```

#### Where Themes are Imported
- **Shop layout ONLY:** `app/(shop)/layout.tsx`
- **Admin layout:** Uses hardcoded slate colors (NOT affected by shop themes)

### Custom Tailwind Utilities (v4)

Define custom utilities in CSS:

```css
@utility my-custom-button {
  @apply px-4 py-2 bg-blue-500 text-white rounded;
}
```

Then use in HTML/JSX:
```html
<button class="my-custom-button">Click me</button>
```

### Custom Tailwind Variants (v4)

```css
@variant hocus {
  &:hover,
  &:focus {
    @apply outline;
  }
}
```

## State Management

### Zustand Store (v5)
Location: `store/useCartStore.ts`

```typescript
import { create } from 'zustand'

interface CartStore {
  cart: CartItem[]
  addItem: (item: CartItem) => void
  removeItem: (id: string) => void
}

export const useCartStore = create<CartStore>((set) => ({
  cart: [],
  addItem: (item) => set((state) => ({ 
    cart: [...state.cart, item] 
  })),
  removeItem: (id) => set((state) => ({
    cart: state.cart.filter((item) => item.id !== id)
  })),
}))
```

### Using the Store

**In Client Components:**
```typescript
'use client'

import { useCartStore } from '@/store/useCartStore'

export default function CartPage() {
  const { cart, addItem } = useCartStore()
  
  return (
    <div>
      {cart.map((item) => (
        <div key={item.id}>{item.name}</div>
      ))}
    </div>
  )
}
```

### Cart Sync
- Cart state syncs to Supabase on login
- Route: `app/api/cart/sync/route.ts`
- Ensures cart persists across sessions

## Database Layer

### Supabase

#### Shared Client
Always import the shared client:

```typescript
import { supabaseClient } from '@/lib/supabaseClient'
```

#### Server Component Query
```typescript
import { supabaseClient } from '@/lib/supabaseClient'

export default async function ProductsPage() {
  const { data: products, error } = await supabaseClient
    .from('products')
    .select('*')
    .limit(10)
  
  if (error) throw error
  
  return <div>{/* render products */}</div>
}
```

#### Row Level Security (RLS)
All tables have RLS enabled. Policies control who can read/write data.

Example RLS policy:
```sql
-- Anyone can read products
CREATE POLICY "Products are readable by everyone"
ON products FOR SELECT
TO anon, authenticated
USING (true);

-- Only order owner can read their orders
CREATE POLICY "Users can read their own orders"
ON orders FOR SELECT
USING (auth.uid() = user_id);
```

#### Fallback Data
If Supabase is down, the app loads fallback products from `lib/products.ts`. This ensures uptime.

## Site Configuration & Theming

### Dynamic Site Config
- Stored in Supabase `site_config` table
- Fetched in `app/(shop)/layout.tsx` via `lib/siteConfig.ts`
- Includes: theme name, store name, colors, payment methods, social links

### Config Update Flow
1. Admin updates config in database
2. `app/(shop)/layout.tsx` refetches on each request
3. Client-side fallback stored in `localStorage` under `site_config_fallback`

### ⚠️ Theme Scope
- Shop pages: Use dynamic theming from `site_config`
- Admin pages: Always use hardcoded slate colors (no theme)

## API Routes (Route Handlers)

### Creating an API Route

File: `app/api/products/route.ts`

```typescript
import { NextRequest, NextResponse } from 'next/server'
import { supabaseClient } from '@/lib/supabaseClient'

export async function GET(request: NextRequest) {
  const { searchParams } = new URL(request.url)
  const limit = searchParams.get('limit') || '10'
  
  const { data, error } = await supabaseClient
    .from('products')
    .select('*')
    .limit(parseInt(limit))
  
  if (error) {
    return NextResponse.json({ error: error.message }, { status: 400 })
  }
  
  return NextResponse.json(data)
}

export async function POST(request: NextRequest) {
  const body = await request.json()
  
  const { data, error } = await supabaseClient
    .from('products')
    .insert([body])
  
  if (error) {
    return NextResponse.json({ error: error.message }, { status: 400 })
  }
  
  return NextResponse.json(data, { status: 201 })
}
```

### Session in API Routes
```typescript
import { getServerSession } from 'next-auth'

export async function POST(request: NextRequest) {
  const session = await getServerSession()
  
  if (!session) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
  }
  
  // User is authenticated, process request
}
```

## Summary of Key Rules

| Rule | Do ✅ | Don't ❌ |
|---|---|---|
| **Package Manager** | `pnpm` | `npm`, `yarn` |
| **Images** | `next/image` | HTML `<img>` |
| **Links** | `next/link` | HTML `<a>` |
| **Routing** | `useRouter()` from `next/navigation` | `useRouter()` from `next/router` |
| **Colors** | `var(--primary)` | `bg-slate-900` |
| **Auth** | Server Components + `getServerSession()` | `middleware.ts` |
| **Data Fetch** | Server Components | `getServerSideProps` |
| **Config** | CSS in `globals.css` | `tailwind.config.js` |

---

**Next:** Read [File Structure](file-structure.md) for detailed directory layout.
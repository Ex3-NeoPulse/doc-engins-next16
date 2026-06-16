# Best Practices & Do's / Don'ts

> Last updated: May 24, 2026

## Development Guidelines

### ✅ DO

#### Use Server Components by Default
```typescript
// ✅ Server Component (default)
export default async function Page() {
  const data = await fetch('...')
  return <div>{data}</div>
}
```

#### Use `"use client"` Only When Necessary
```typescript
// ✅ Use "use client" for interactivity
'use client'

import { useState } from 'react'

export default function Button() {
  const [count, setCount] = useState(0)
  return <button onClick={() => setCount(count + 1)}>{count}</button>
}
```

#### Import Images with `next/image`
```typescript
import Image from 'next/image'

export default function Logo() {
  return (
    <Image 
      src="/images/logo.png" 
      alt="Logo"
      width={200}
      height={100}
    />
  )
}
```

#### Use `next/link` for Navigation
```typescript
import Link from 'next/link'

export default function Menu() {
  return (
    <nav>
      <Link href="/">Home</Link>
      <Link href="/products">Products</Link>
      <Link href="/cart">Cart</Link>
    </nav>
  )
}
```

#### Use CSS Variables for Theme Colors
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

#### Use `pnpm` for Package Management
```bash
pnpm install
pnpm add lodash
pnpm remove unused-package
pnpm update
```

#### Use `getServerSession()` for Auth in Server Components
```typescript
import { getServerSession } from 'next-auth'

export default async function AdminPage() {
  const session = await getServerSession()
  
  if (!session) {
    redirect('/login')
  }
  
  return <div>Admin content</div>
}
```

#### Use `useSession()` for Auth in Client Components
```typescript
'use client'

import { useSession } from 'next-auth/react'

export default function Profile() {
  const { data: session } = useSession()
  
  if (!session) return <div>Not logged in</div>
  
  return <div>Welcome, {session.user.email}</div>
}
```

#### Organize Route Groups for Related Pages
```
app/
├── (auth)/
│   ├── login/
│   ├── register/
│   └── layout.tsx      # Shared layout for auth pages
├── (shop)/
│   ├── products/
│   ├── cart/
│   └── layout.tsx      # Shared layout with header/footer
└── admin/
    ├── dashboard/
    └── layout.tsx      # Admin-specific layout
```

#### Keep Components Modular and Reusable
```typescript
// components/shop/modules/ProductCard.tsx
interface ProductCardProps {
  id: string
  name: string
  price: number
  image: string
}

export function ProductCard({ id, name, price, image }: ProductCardProps) {
  return (
    <div>
      <img src={image} alt={name} />
      <h3>{name}</h3>
      <p>${price}</p>
    </div>
  )
}
```

#### Use Environment Variables for Configuration
```env
# .env.local (not committed)
NEXT_PUBLIC_SUPABASE_URL=https://...
NEXT_PUBLIC_STRIPE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
```

```typescript
const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL
const stripeKey = process.env.NEXT_PUBLIC_STRIPE_KEY
```

---

### ❌ DON'T

#### Don't Use Old Routing (next/router)
```typescript
// ❌ WRONG (legacy Pages Router)
import { useRouter } from 'next/router'
const router = useRouter()
router.push('/products')

// ✅ CORRECT (App Router)
import { useRouter } from 'next/navigation'
const router = useRouter()
router.push('/products')
```

#### Don't Use Deprecated Data Fetching Methods
```typescript
// ❌ WRONG (deprecated)
export async function getServerSideProps() {
  const data = await fetch(...)
  return { props: { data } }
}

export async function getStaticProps() {
  return { props: {} }
}

// ✅ CORRECT (Server Components)
export default async function Page() {
  const data = await fetch(...)
  return <div>{data}</div>
}
```

#### Don't Hardcode Colors Without CSS Variables
```typescript
// ❌ WRONG (hardcoded colors)
<div className="bg-slate-900 text-white">
  Primary button
</div>

// ✅ CORRECT (uses CSS variables)
<button style={{
  backgroundColor: 'var(--primary)',
  color: 'var(--foreground)'
}}>
  Primary button
</button>
```

#### Don't Use HTML `<img>` Tags
```typescript
// ❌ WRONG
<img src="/images/logo.png" alt="Logo" />

// ✅ CORRECT
import Image from 'next/image'
<Image src="/images/logo.png" alt="Logo" width={200} height={100} />
```

#### Don't Use HTML `<a>` Tags for Internal Links
```typescript
// ❌ WRONG
<a href="/products">Products</a>

// ✅ CORRECT
import Link from 'next/link'
<Link href="/products">Products</Link>
```

#### Don't Use Middleware for Authentication
```typescript
// ❌ WRONG (deprecated and unreliable)
// middleware.ts
export function middleware(req) {
  if (!req.cookies.get('session')) {
    return redirect('/login')
  }
}

// ✅ CORRECT (use proxy.ts for routing, Server Components for auth)
// proxy.ts
export function proxy(request) {
  // Only handle routing/headers
  return NextResponse.next()
}

// In your Server Component
const session = await getServerSession()
if (!session) redirect('/login')
```

#### Don't Use npm or yarn
```bash
# ❌ WRONG
npm install
yarn add lodash

# ✅ CORRECT
pnpm install
pnpm add lodash
```

#### Don't Install Duplicate Packages
```typescript
// ❌ WRONG — Check package.json first!
pnpm add lodash          # Already installed?

// ✅ CORRECT — Check what's available
grep "lodash" package.json
pnpm list lodash
```

#### Don't Store Secrets in Components
```typescript
// ❌ WRONG (exposed to browser)
const stripe = new Stripe('sk_test_secret_key')

// ✅ CORRECT (use API route)
// app/api/checkout/route.ts
import Stripe from 'stripe'
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!)
```

#### Don't Use `middleware.ts`
```typescript
// ❌ WRONG (deprecated in v16)
// middleware.ts
export function middleware(req) {}

// ✅ CORRECT (use proxy.ts)
// proxy.ts
export function proxy(req) {}
```

#### Don't Mix Admin and Shop Components
```typescript
// ❌ WRONG — Shop component in admin context
// app/admin/page.tsx
import { ProductCard } from '@/components/shop/modules/ProductCard'

// ✅ CORRECT — Use appropriate components
// app/admin/page.tsx
import { AdminProductList } from '@/components/admin/AdminProductList'
```

#### Don't Hardcode Tailwind Config
```javascript
// ❌ WRONG (old v3 style — file doesn't exist in v4)
// tailwind.config.js
module.exports = {
  theme: {
    colors: { primary: '#3b82f6' }
  }
}

// ✅ CORRECT (use CSS)
// app/globals.css
@import "tailwindcss";

:root {
  --color-primary: #3b82f6;
}
```

#### Don't Fetch Data in Client Components
```typescript
// ❌ WRONG (inefficient, security risk)
'use client'

import { useState, useEffect } from 'react'

export default function Products() {
  const [products, setProducts] = useState([])
  
  useEffect(() => {
    fetch('/api/products').then(r => r.json()).then(setProducts)
  }, [])
  
  return <div>{/* ... */}</div>
}

// ✅ CORRECT (fetch in Server Component)
import { supabaseClient } from '@/lib/supabaseClient'

export default async function Products() {
  const { data: products } = await supabaseClient
    .from('products')
    .select()
  
  return <div>{/* ... */}</div>
}
```

---

## Performance Tips

### Image Optimization
- Always use `next/image` (automatic compression, lazy-loading, responsive)
- Specify `width` and `height` to prevent layout shift
- Use `priority` for above-the-fold images

```typescript
import Image from 'next/image'

export default function Hero() {
  return (
    <Image
      src="/hero.jpg"
      alt="Hero image"
      width={1200}
      height={400}
      priority  // Load immediately
    />
  )
}
```

### Link Prefetching
- `next/link` automatically prefetches linked pages
- Improves perceived performance
- No manual setup needed

```typescript
import Link from 'next/link'

export default function Menu() {
  return (
    <nav>
      <Link href="/products">Products</Link>
      {/* Product page is already prefetched */}
    </nav>
  )
}
```

### Code Splitting
- Automatically happens per route
- Use `dynamic()` for on-demand imports

```typescript
import dynamic from 'next/dynamic'

const HeavyComponent = dynamic(() => import('@/components/Heavy'), {
  loading: () => <div>Loading...</div>,
})

export default function Page() {
  return <HeavyComponent />
}
```

### Database Queries
- Reuse `supabaseClient` instance (don't create new ones)
- Use indexes on frequently queried columns
- Implement pagination for large datasets

```typescript
// ✅ CORRECT
const { data: products } = await supabaseClient
  .from('products')
  .select()
  .limit(20)
  .range(0, 19)  // Pagination
```

---

## Testing Guidelines

### Server Component Testing
Test async components with a test runner:

```typescript
// products.test.tsx
import { render } from '@testing-library/react'
import ProductsPage from '@/app/(shop)/products/page'

test('renders products', async () => {
  const { container } = await render(<ProductsPage />)
  expect(container).toHaveTextContent('Products')
})
```

### Client Component Testing
Use mocking for hooks:

```typescript
// counter.test.tsx
import { render, screen } from '@testing-library/react'
import { useState } from 'react'
import Counter from '@/components/Counter'

test('increments count on click', () => {
  render(<Counter />)
  const button = screen.getByRole('button')
  button.click()
  expect(button).toHaveTextContent('1')
})
```

---

## Security Checklist

- [ ] Store secrets in `.env.local` (never commit)
- [ ] Use Restricted API Keys (RAKs) for Stripe
- [ ] Enable HTTPS in production
- [ ] Validate all user input
- [ ] Use Row Level Security (RLS) in Supabase
- [ ] Never expose secret keys in components
- [ ] Sanitize user-generated content
- [ ] Use CSP headers in `proxy.ts`

---

## Common Mistakes to Avoid

| Mistake | Impact | Fix |
|---------|--------|-----|
| Fetching data in Client Component | Slow, security risk | Use Server Component |
| Using `npm install` | Lockfile mismatch | Use `pnpm install` |
| Hardcoding colors | Theme doesn't work | Use `var(--primary)` |
| Using `/api/` folder | Deprecated | Use `route.ts` files |
| Using `middleware.ts` | Breaks in v16 | Rename to `proxy.ts` |
| Mixing shop/admin components | Confusion, bugs | Separate components |
| Creating new Supabase clients | Memory leaks | Use shared `supabaseClient` |
| Using CSS without v4 import | Styles don't work | Use `@import "tailwindcss"` |

---

**Next:** Read [Supabase Integration](supabase-integration.md) for database setup.
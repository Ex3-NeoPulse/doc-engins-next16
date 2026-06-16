# Supabase Integration Guide

> Last updated: May 24, 2026

## Project Credentials

**Project URL:**
```
https://mculatbcnsowekoryzcy.supabase.co
```

**Publishable Key (Safe for Client):**
```
sb_publishable_QHNa-oKfUvYgmBaYm0zUqA_nS71jA-n
```

**Note:** Never commit secrets to Git. Store them in `.env.local`.

## Environment Variables

Create `.env.local` with:

```env
NEXT_PUBLIC_SUPABASE_URL=https://mculatbcnsowekoryzcy.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=sb_publishable_QHNa-oKfUvYgmBaYm0zUqA_nS71jA-n
```

- `NEXT_PUBLIC_*` — Safe to expose to browser (public keys)
- No prefix — Server-only (secret keys, keep private)

## Database Schema

### Tables

| Table | Purpose | Columns |
|---|---|---|
| `users` | User accounts | `id`, `email`, `name`, `password_hash`, `created_at` |
| `products` | Product catalog | `id`, `name`, `description`, `price`, `image`, `created_at` |
| `orders` | Customer orders | `id`, `user_id`, `total_price`, `status`, `created_at` |
| `order_items` | Items in orders | `id`, `order_id`, `product_id`, `quantity`, `price` |
| `license_keys` | License management | `id`, `key`, `product_id`, `owner_id`, `created_at` |
| `site_config` | Store configuration | `key`, `value`, `updated_at` |
| `live_streams` | Live commerce | `id`, `title`, `status`, `created_at` |

### Row Level Security (RLS)

All tables have RLS enabled. Policies control who can access data.

**Example: Orders table**
```sql
-- Users can only read their own orders
CREATE POLICY "Users can read their own orders"
ON orders FOR SELECT
USING (auth.uid() = user_id);

-- Only authenticated users can create orders
CREATE POLICY "Authenticated users can create orders"
ON orders FOR INSERT
WITH CHECK (auth.uid() = user_id);
```

## Using the Shared Client

### Import the Client

Always import the shared client (don't create new instances):

```typescript
import { supabaseClient } from '@/lib/supabaseClient'
```

### Server Component Query

```typescript
// app/(shop)/products/page.tsx
import { supabaseClient } from '@/lib/supabaseClient'

export default async function ProductsPage() {
  const { data: products, error } = await supabaseClient
    .from('products')
    .select('id, name, price, image')
    .limit(10)
  
  if (error) {
    throw new Error(`Failed to fetch products: ${error.message}`)
  }
  
  return (
    <div>
      {products.map((product) => (
        <div key={product.id}>
          <h3>{product.name}</h3>
          <p>${product.price}</p>
        </div>
      ))}
    </div>
  )
}
```

### API Route Query

```typescript
// app/api/products/route.ts
import { NextResponse } from 'next/server'
import { supabaseClient } from '@/lib/supabaseClient'

export async function GET() {
  const { data, error } = await supabaseClient
    .from('products')
    .select('*')
  
  if (error) {
    return NextResponse.json({ error: error.message }, { status: 400 })
  }
  
  return NextResponse.json(data)
}
```

### Pagination

```typescript
const { data: products, error } = await supabaseClient
  .from('products')
  .select()
  .range(0, 19)  // First 20 items
  .limit(20)

// For next page:
// .range(20, 39)  // Items 20-39
// .range(40, 59)  // Items 40-59
```

### Filtering

```typescript
// Get products by category
const { data } = await supabaseClient
  .from('products')
  .select()
  .eq('category', 'electronics')

// Get products over $100
const { data } = await supabaseClient
  .from('products')
  .select()
  .gt('price', 100)

// Complex filters
const { data } = await supabaseClient
  .from('products')
  .select()
  .in('category', ['electronics', 'computers'])
  .lte('price', 5000)
```

### Ordering

```typescript
// Sort by price ascending
const { data } = await supabaseClient
  .from('products')
  .select()
  .order('price', { ascending: true })

// Sort by newest first
const { data } = await supabaseClient
  .from('products')
  .select()
  .order('created_at', { ascending: false })
```

### Inserting Data

```typescript
// Insert single product
const { data, error } = await supabaseClient
  .from('products')
  .insert([
    {
      name: 'Laptop',
      price: 999,
      category: 'electronics',
    }
  ])
  .select()

if (error) {
  console.error('Insert failed:', error.message)
}
```

### Updating Data

```typescript
const { data, error } = await supabaseClient
  .from('products')
  .update({ price: 899 })
  .eq('id', 'product-123')
  .select()
```

### Deleting Data

```typescript
const { data, error } = await supabaseClient
  .from('products')
  .delete()
  .eq('id', 'product-123')
```

## Server-Side SSR Client (Optional)

For cookie-based authentication in Server Components:

```typescript
// lib/supabase/server.ts
import { createServerClient } from '@supabase/ssr'
import { cookies } from 'next/headers'

export async function createClient() {
  const cookieStore = await cookies()
  
  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY!,
    {
      cookies: {
        getAll() {
          return cookieStore.getAll()
        },
        setAll(cookiesToSet) {
          try {
            cookiesToSet.forEach(({ name, value, options }) =>
              cookieStore.set(name, value, options)
            )
          } catch {
            // The `setAll` method was called from a Server Component.
            // This can be ignored if you have middleware/proxy refreshing user sessions.
          }
        },
      },
    }
  )
}
```

### Using SSR Client

```typescript
// app/(shop)/products/page.tsx
import { createClient } from '@/lib/supabase/server'

export default async function ProductsPage() {
  const supabase = await createClient()
  const { data: products } = await supabase.from('products').select()
  
  return <div>{/* render */}</div>
}
```

## Authentication

### Sign Up

```typescript
// app/api/auth/register/route.ts
import { supabaseClient } from '@/lib/supabaseClient'
import bcrypt from 'bcryptjs'

export async function POST(request) {
  const { email, password, name } = await request.json()
  
  // Hash password
  const salt = bcrypt.genSaltSync(10)
  const hashedPassword = bcrypt.hashSync(password, salt)
  
  // Create user
  const { data, error } = await supabaseClient
    .from('users')
    .insert([{ email, password_hash: hashedPassword, name }])
    .select()
  
  if (error) {
    return Response.json({ error: error.message }, { status: 400 })
  }
  
  return Response.json({ user: data[0] })
}
```

### Sign In (NextAuth)

See auth configuration in `app/api/auth/[...nextauth]/route.ts` (NextAuth handles this).

### Get Current User (Server)

```typescript
import { getServerSession } from 'next-auth'

export default async function Page() {
  const session = await getServerSession()
  const userId = session?.user?.id
  
  const { data: user } = await supabaseClient
    .from('users')
    .select()
    .eq('id', userId)
    .single()
}
```

### Get Current User (Client)

```typescript
'use client'

import { useSession } from 'next-auth/react'
import { useEffect, useState } from 'react'
import { supabaseClient } from '@/lib/supabaseClient'

export default function Profile() {
  const { data: session } = useSession()
  const [user, setUser] = useState(null)
  
  useEffect(() => {
    if (session?.user?.id) {
      supabaseClient
        .from('users')
        .select()
        .eq('id', session.user.id)
        .single()
        .then(({ data }) => setUser(data))
    }
  }, [session])
  
  return <div>{user?.name}</div>
}
```

## Real-Time Subscriptions

Listen for database changes:

```typescript
'use client'

import { useEffect, useState } from 'react'
import { supabaseClient } from '@/lib/supabaseClient'

export default function ProductsList() {
  const [products, setProducts] = useState([])
  
  useEffect(() => {
    // Initial fetch
    supabaseClient
      .from('products')
      .select()
      .then(({ data }) => setProducts(data))
    
    // Subscribe to changes
    const subscription = supabaseClient
      .on(
        'postgres_changes',
        { event: '*', schema: 'public', table: 'products' },
        (payload) => {
          if (payload.eventType === 'INSERT') {
            setProducts([...products, payload.new])
          } else if (payload.eventType === 'UPDATE') {
            setProducts(products.map(p => 
              p.id === payload.new.id ? payload.new : p
            ))
          } else if (payload.eventType === 'DELETE') {
            setProducts(products.filter(p => p.id !== payload.old.id))
          }
        }
      )
      .subscribe()
    
    return () => subscription.unsubscribe()
  }, [])
  
  return <div>{products.map(p => <div key={p.id}>{p.name}</div>)}</div>
}
```

## Transactions

For multi-table operations:

```typescript
// ✅ Simple approach: Insert order + order items
const { data: order } = await supabaseClient
  .from('orders')
  .insert([{ user_id, total_price }])
  .select()

const { data: items } = await supabaseClient
  .from('order_items')
  .insert(
    cart.items.map(item => ({
      order_id: order[0].id,
      product_id: item.id,
      quantity: item.quantity,
      price: item.price,
    }))
  )
  .select()
```

## Error Handling

```typescript
const { data, error } = await supabaseClient
  .from('products')
  .select()

if (error) {
  console.error('Database error:', error.code, error.message)
  
  // Handle specific errors
  if (error.code === 'PGRST116') {
    // Not found
    return null
  } else if (error.code === '42P01') {
    // Table doesn't exist
    throw new Error('Database schema missing')
  } else {
    throw error
  }
}
```

## Fallback Data

If Supabase is unavailable, the app loads fallback data:

```typescript
// lib/products.ts
export const FALLBACK_PRODUCTS = [
  {
    id: '1',
    name: 'Product 1',
    price: 99.99,
    image: '/images/product-1.jpg',
  },
  // ... more products
]

// In your query
try {
  const { data } = await supabaseClient.from('products').select()
  return data
} catch (error) {
  console.warn('Using fallback data:', error.message)
  return FALLBACK_PRODUCTS
}
```

## Performance Tips

### Use Indexes
Add indexes to frequently queried columns:

```sql
CREATE INDEX idx_products_category ON products(category);
CREATE INDEX idx_orders_user_id ON orders(user_id);
```

### Select Only Needed Columns
```typescript
// ✅ Efficient
const { data } = await supabaseClient
  .from('products')
  .select('id, name, price')  // Only needed fields

// ❌ Inefficient
const { data } = await supabaseClient
  .from('products')
  .select('*')  // All fields
```

### Use Pagination
```typescript
const pageSize = 20
const page = 1

const { data } = await supabaseClient
  .from('products')
  .select()
  .range((page - 1) * pageSize, page * pageSize - 1)
```

### Cache Results
```typescript
// Using Next.js cache
const products = await supabaseClient
  .from('products')
  .select()
  .then(r => r.data)

// With revalidation
export const revalidate = 60  // Revalidate every 60 seconds
```

## Common Queries

### Get Product by ID
```typescript
const { data: product } = await supabaseClient
  .from('products')
  .select()
  .eq('id', productId)
  .single()
```

### Get User's Orders
```typescript
const { data: orders } = await supabaseClient
  .from('orders')
  .select()
  .eq('user_id', userId)
  .order('created_at', { ascending: false })
```

### Get Order with Items
```typescript
const { data: order } = await supabaseClient
  .from('orders')
  .select(`
    *,
    order_items (
      *,
      products (id, name, price)
    )
  `)
  .eq('id', orderId)
  .single()
```

### Search Products
```typescript
const { data: results } = await supabaseClient
  .from('products')
  .select()
  .or(`name.ilike.%${query}%,description.ilike.%${query}%`)
```

## Resources

- **Official Docs:** https://supabase.com/docs
- **JavaScript Client:** https://supabase.com/docs/reference/javascript
- **Next.js Quickstart:** https://supabase.com/docs/guides/getting-started/quickstarts/nextjs

---

**Next:** Read [Stripe Integration](stripe-integration.md) for payment processing.
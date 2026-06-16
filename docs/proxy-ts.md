# Proxy.ts — Request Handling (Next.js 16+)

> Last updated: May 24, 2026

## What is Proxy.ts?

In **Next.js 16.0.0+**, `proxy.ts` replaces the deprecated `middleware.ts`.

The proxy file runs **before** a request reaches your routes. Use it to:
- Redirect requests
- Rewrite requests to different routes
- Modify headers and cookies
- Respond directly without hitting your routes

## ⚠️ Breaking Change: middleware.ts → proxy.ts

### Before (v13–v15)
```typescript
// middleware.ts ❌ DEPRECATED
export function middleware(request) {
  // logic
}
```

### After (v16+)
```typescript
// proxy.ts ✅ NEW
export function proxy(request) {
  // logic
}
```

### Migration Codemod
If upgrading from v15:
```bash
npx @next/codemod@latest proxy-upgrade
```

## File Location

Place `proxy.ts` at the **project root**, same level as `app/`:

```
ecommerce-v1.2-kiro/
├── app/
├── components/
├── lib/
├── proxy.ts              ← Here
├── next.config.ts
└── package.json
```

## Basic Example

```typescript
// proxy.ts
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function proxy(request: NextRequest) {
  // Redirect /about → /about-us
  if (request.nextUrl.pathname === '/about') {
    return NextResponse.redirect(new URL('/about-us', request.url))
  }
  
  // Allow request to continue normally
  return NextResponse.next()
}

export const config = {
  matcher: ['/about', '/about-us'],
}
```

## Matcher Configuration

### What is a Matcher?
A `matcher` tells the proxy which paths it should run on. Without a matcher, the proxy runs on **every** request (including static assets), which is slow.

### Single Path
```typescript
export const config = {
  matcher: '/admin/:path*',
}
```

Matches: `/admin/dashboard`, `/admin/users`, etc.

### Multiple Paths
```typescript
export const config = {
  matcher: ['/admin/:path*', '/api/:path*', '/shop/:path*'],
}
```

### Exclude Static Assets (Recommended)
```typescript
export const config = {
  matcher: [
    '/((?!api|_next/static|_next/image|favicon.ico|sitemap.xml|robots.txt).*)',
  ],
}
```

This runs the proxy on all routes **except**:
- `/api/*` — API routes
- `/_next/static/*` — Next.js static files
- `/_next/image/*` — Next.js image optimization
- `/favicon.ico`, `/sitemap.xml`, `/robots.txt` — Static files

### Named Parameters
```typescript
export const config = {
  matcher: '/products/:id',
}
```

**Matches:**
- `/products/123` ✅
- `/products/abc` ✅

**Does NOT match:**
- `/products/123/reviews` ❌ (use `:id*` for catch-all)

### Catch-All Parameters
```typescript
export const config = {
  matcher: '/docs/:path*',
}
```

**Matches:**
- `/docs` ✅
- `/docs/guide` ✅
- `/docs/guide/intro` ✅
- `/docs/api/reference` ✅

### Optional Parameters
```typescript
export const config = {
  matcher: '/blog/:slug?',
}
```

**Matches:**
- `/blog` ✅
- `/blog/hello-world` ✅

**Does NOT match:**
- `/blog/hello/world` ❌

### One or More Parameters
```typescript
export const config = {
  matcher: '/api/:path+',
}
```

**Matches:**
- `/api/users` ✅
- `/api/users/123` ✅

**Does NOT match:**
- `/api` ❌ (requires at least one segment)

### Regex Patterns (Advanced)
```typescript
export const config = {
  matcher: [
    '/admin/((?!login).*)',  // /admin/* except /admin/login
    '/(.*).json',             // Any path ending in .json
  ],
}
```

## Proxy Function Signature

```typescript
import type { NextRequest } from 'next/server'
import type { NextFetchEvent } from 'next/server'

// Function signature
export function proxy(request: NextRequest, event?: NextFetchEvent) {
  // request — the incoming HTTP request
  // event — for background tasks (waitUntil)
  
  return NextResponse.next() // or redirect, rewrite, etc.
}

// Or type alias
import type { NextProxy } from 'next/server'

export const proxy: NextProxy = (request, event) => {
  return NextResponse.next()
}
```

## NextResponse API Reference

### Redirect
Sends a redirect response to the browser:

```typescript
export function proxy(request: NextRequest) {
  if (request.nextUrl.pathname === '/old-path') {
    return NextResponse.redirect(new URL('/new-path', request.url))
  }
}
```

### Rewrite
Serves a different URL internally (browser still shows original URL):

```typescript
export function proxy(request: NextRequest) {
  if (request.nextUrl.pathname.startsWith('/blog')) {
    return NextResponse.rewrite(new URL('/articles', request.url))
  }
}
```

**Redirect vs Rewrite:**
- **Redirect:** Browser navigates to new URL (visible in address bar)
- **Rewrite:** Browser stays on original URL (hides internal routing)

### Pass-Through with Modified Headers
Modify request headers before passing to routes:

```typescript
export function proxy(request: NextRequest) {
  const requestHeaders = new Headers(request.headers)
  
  // Add custom header
  requestHeaders.set('x-user-agent', request.headers.get('user-agent'))
  requestHeaders.set('x-pathname', request.nextUrl.pathname)
  
  // Pass modified headers upstream ✅
  return NextResponse.next({
    request: { headers: requestHeaders },
  })
}
```

### Set Response Headers
Modify the response sent to the browser:

```typescript
export function proxy(request: NextRequest) {
  const response = NextResponse.next()
  
  response.headers.set('x-custom-header', 'value')
  response.headers.set('cache-control', 'public, max-age=3600')
  
  return response
}
```

### Manage Cookies
Read, modify, or delete cookies:

```typescript
export function proxy(request: NextRequest) {
  // Read cookie
  const token = request.cookies.get('token')?.value
  
  // Check if cookie exists
  if (request.cookies.has('session')) {
    console.log('Session cookie exists')
  }
  
  // Create response with modified cookies
  const response = NextResponse.next()
  response.cookies.set('analytics', 'enabled')
  response.cookies.delete('temp-storage')
  
  return response
}
```

### Send Direct Response
Respond directly without hitting your routes:

```typescript
export function proxy(request: NextRequest) {
  if (!request.headers.get('authorization')) {
    return NextResponse.json(
      { error: 'Unauthorized' },
      { status: 401 }
    )
  }
  
  return NextResponse.next()
}
```

## Common Patterns

### Authentication Guard
Protect routes by checking auth headers or cookies:

```typescript
export function proxy(request: NextRequest) {
  // Protect admin routes
  if (request.nextUrl.pathname.startsWith('/admin')) {
    const session = request.cookies.get('session')?.value
    
    if (!session) {
      return NextResponse.redirect(new URL('/login', request.url))
    }
  }
  
  return NextResponse.next()
}

export const config = {
  matcher: '/admin/:path*',
}
```

### CORS Headers
Allow cross-origin requests:

```typescript
const allowedOrigins = ['https://example.com', 'https://app.example.com']
const corsOptions = {
  'Access-Control-Allow-Methods': 'GET, POST, PUT, DELETE, OPTIONS',
  'Access-Control-Allow-Headers': 'Content-Type, Authorization',
}

export function proxy(request: NextRequest) {
  const origin = request.headers.get('origin') ?? ''
  const isAllowedOrigin = allowedOrigins.includes(origin)
  
  // Handle preflight requests
  if (request.method === 'OPTIONS') {
    return NextResponse.json({}, {
      headers: {
        ...(isAllowedOrigin && { 'Access-Control-Allow-Origin': origin }),
        ...corsOptions,
      },
    })
  }
  
  const response = NextResponse.next()
  
  // Add CORS headers to actual response
  if (isAllowedOrigin) {
    response.headers.set('Access-Control-Allow-Origin', origin)
  }
  Object.entries(corsOptions).forEach(([key, value]) => {
    response.headers.set(key, value)
  })
  
  return response
}

export const config = {
  matcher: '/api/:path*',
}
```

### Conditional Rewriting
Rewrite based on request properties:

```typescript
export function proxy(request: NextRequest) {
  const { pathname } = request.nextUrl
  
  // Rewrite /api/v1/* to /api/v2/*
  if (pathname.startsWith('/api/v1')) {
    return NextResponse.rewrite(
      new URL(pathname.replace('/api/v1', '/api/v2'), request.url)
    )
  }
  
  // Rewrite /blog to /articles
  if (pathname.startsWith('/blog')) {
    return NextResponse.rewrite(new URL('/articles', request.url))
  }
  
  return NextResponse.next()
}
```

### Add Analytics Headers
Track requests:

```typescript
export function proxy(request: NextRequest, event: NextFetchEvent) {
  const response = NextResponse.next()
  
  // Send analytics in background (doesn't block response)
  event.waitUntil(
    fetch('https://analytics.example.com', {
      method: 'POST',
      body: JSON.stringify({
        pathname: request.nextUrl.pathname,
        method: request.method,
        timestamp: new Date().toISOString(),
      }),
    })
  )
  
  return response
}
```

## Execution Order

Proxy runs in this order:

1. `headers` from `next.config.ts`
2. `redirects` from `next.config.ts`
3. **← Proxy (YOU ARE HERE)**
4. `beforeFiles` rewrites from `next.config.ts`
5. Filesystem routes (`public/`, `_next/`, `app/`, etc.)
6. `afterFiles` rewrites from `next.config.ts`
7. Dynamic routes
8. `fallback` rewrites from `next.config.ts`

This means:
- Proxy can't rewrite to a route that doesn't exist
- Use `NextResponse.redirect()` for paths that aren't real routes
- Use `NextResponse.rewrite()` for existing routes

## Important Notes

### 🔴 Do NOT use Proxy for
- Protecting routes (use `getServerSession()` in Server Components instead)
- Checking user permissions (use Server Components + RLS database rules)
- Complex business logic (use API routes or services)

**Why?** Proxy runs on every request, including static files and Server Functions. Use it for simple routing/header logic only.

### ✅ DO use Proxy for
- URL rewriting / redirecting
- Adding security headers (CSP, HSTS)
- Modifying request/response headers
- Routing based on URL patterns
- Basic authentication checks (as a first line of defense)

## Deployment Platforms

| Platform | Support |
|----------|---------|
| Vercel | ✅ Full support |
| Node.js Server | ✅ Full support |
| Docker | ✅ Full support |
| Static Export | ❌ Not supported (proxy requires server) |

## Debugging Proxy Issues

### Check if Proxy is Running
Add a debug header:

```typescript
export function proxy(request: NextRequest) {
  const response = NextResponse.next()
  response.headers.set('x-proxy-running', 'true')
  return response
}
```

Then check browser DevTools → Network → Response Headers

### Log Request Info
```typescript
export function proxy(request: NextRequest) {
  console.log({
    pathname: request.nextUrl.pathname,
    method: request.method,
    headers: Object.fromEntries(request.headers),
  })
  
  return NextResponse.next()
}
```

### Test Matcher
If proxy isn't running on a path you expect:
- Check `config.matcher` includes the path
- Reload the page (not just refresh)
- Clear browser cache

## Quick Reference

| Task | Code |
|---|---|
| Redirect | `NextResponse.redirect(new URL('/path', request.url))` |
| Rewrite | `NextResponse.rewrite(new URL('/path', request.url))` |
| Add header | `response.headers.set('key', 'value')` |
| Add cookie | `response.cookies.set('name', 'value')` |
| Delete cookie | `response.cookies.delete('name')` |
| JSON response | `NextResponse.json({...}, {status: 200})` |
| Continue | `NextResponse.next()` |

---

**Next:** Read [Best Practices](best-practices.md) for development guidelines.
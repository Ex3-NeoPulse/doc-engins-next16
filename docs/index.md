# Next.js 16+ Specialized Documentation

> Last updated: May 24, 2026

This documentation contains **Next.js 16.2.6+** specific knowledge tailored for the ecommerce project and modern Next.js development.

## 📚 Documentation Overview

### Core Concepts
- **[Next16 Overview](next16-overview.md)** — Project stack, versions, and critical dependencies
- **[Architecture Rules](architecture.md)** — Routing, auth, styling, state management, database
- **[File Structure](file-structure.md)** — Directory layout and component organization
- **[Best Practices](best-practices.md)** — Do's and Don'ts for Next16 development

### Advanced Topics
- **[Tailwind CSS v4](tailwind-css-v4.md)** — CSS-first approach, v4.2–v4.3 features
- **[Proxy.ts File Convention](proxy-ts.md)** — Replacement for deprecated middleware (v16.0.0)
- **[Routing & App Router](routing-and-app-router.md)** — Deep dive into Next16 App Router
- **[Supabase Integration](supabase-integration.md)** — Database setup and queries
- **[Stripe Integration](stripe-integration.md)** — Payment processing

## ⚠️ Critical Notes

### Version Warning
This project uses **Next.js 16.2.6** — this is **NOT** the version in your training data (cutoff April 2024).

**APIs, conventions, and file structure may differ significantly.** Before writing code:
1. Read the relevant guide in `node_modules/next/dist/docs/`
2. Heed all deprecation notices
3. Do not assume behavior from older Next.js versions

### Major Breaking Changes (v16.0.0)
- ❌ **`middleware.ts` is DEPRECATED** → Use `proxy.ts` instead
- ✅ **App Router is standard** — `pages/` directory is legacy
- ✅ **React 19.2.4** — Requires understanding of latest React features
- ✅ **Turbopack is default** — Webpack available via `--webpack` flag (optional)

## 🚀 Quick Start

See [Next16 Overview](next16-overview.md#running-the-project) for development commands.

```bash
pnpm dev      # Development server (Turbopack — default)
pnpm build    # Production build (Turbopack)
pnpm start    # Production server
pnpm lint     # ESLint
```

## 📋 Package.json Stack

| Package | Version | Purpose |
|---------|---------|---------|
| `next` | 16.2.6 | Framework |
| `react` | 19.2.4 | UI library |
| `typescript` | 5 | Type safety |
| `tailwindcss` | v4 | CSS-first styling |
| `@supabase/ssr` | Latest | Database + Auth |
| `@supabase/supabase-js` | Latest | Database client |
| `next-auth` | v4 | Authentication |
| `zustand` | v5 | State management |
| `stripe` | Latest | Payment processing |

## 🔗 Key Files to Know

- **Config:** `next.config.ts`, `tsconfig.json`, `postcss.config.mjs`
- **Root layout:** `app/layout.tsx` (providers only)
- **Shop layout:** `app/(shop)/layout.tsx` (header, footer, theme)
- **Admin layout:** `app/admin/layout.tsx` (sidebar)
- **Proxy:** `proxy.ts` (request handling)
- **Global styles:** `app/globals.css` (CSS variables, Tailwind v4)
- **Stores:** `store/useCartStore.ts` (Zustand)
- **Database:** `lib/supabaseClient.ts`

## 📖 Learning Path

1. Start with [Next16 Overview](next16-overview.md)
2. Understand [Architecture Rules](architecture.md)
3. Learn [File Structure](file-structure.md)
4. Deep dive: [Proxy.ts](proxy-ts.md), [Tailwind CSS v4](tailwind-css-v4.md)
5. Integration guides: [Supabase](supabase-integration.md), [Stripe](stripe-integration.md)

## 🔧 Troubleshooting

| ปัญหา | เอกสาร |
|-------|--------|
| `[next-auth][error][CLIENT_FETCH_ERROR]` | [NextAuth CLIENT_FETCH_ERROR](nextauth-client-fetch-error.md) |

---

**Note:** This documentation does NOT cover outdated Vercel guides or deprecated Next.js patterns. Always refer to official Next.js 16 documentation when in doubt.

# NextAuth CLIENT_FETCH_ERROR — การวินิจฉัยและแก้ไข

> Last updated: May 24, 2026  
> Applies to: Next.js 16.2.6 + NextAuth v4 + React 19 + Turbopack

---

## อาการ

```
[next-auth][error][CLIENT_FETCH_ERROR]
"Failed to fetch" {}
at new Promise (<anonymous>:null:null)
```

Error นี้ปรากฏใน browser console ทุกครั้งที่โหลดหน้า — ไม่ใช่ HTTP error (ไม่มี status code) แต่เป็น **network-level fetch failure** ฝั่ง client

---

## สาเหตุที่แท้จริง (Next.js 16 + Turbopack)

### ❌ สาเหตุหลัก — SessionProvider ไม่ได้รับ session จาก server

เมื่อ `SessionProvider` ไม่ได้รับ `session` prop จาก server มันจะ fetch `/api/auth/session` ทันทีตอน **client hydration**

ใน **React 19 + Turbopack** มี timing ที่ต่างจาก webpack — fetch เกิดขึ้นก่อนที่ browser จะ establish connection กับ dev server ได้สมบูรณ์ จึงได้ `Failed to fetch`

### ❌ สาเหตุรอง — proxy.ts matcher ครอบ `/api/*`

`proxy.ts` ที่ใช้ matcher ไม่ถูกต้องจะดักจับ request ไปที่ `/api/auth/session` ทำให้ NextAuth ตอบไม่ได้

**Regex ที่ผิด:**
```ts
// ❌ ผิด — lookahead ไม่ครอบ /api/auth ได้จริง
'/((?!api/auth|_next/static|_next/image|favicon.ico).*)'
```

**ทดสอบ:**
```js
const re = /^\/((?!api\/auth|_next\/).*)/
re.test('/api/auth/session') // true = BAD (ยังถูก match อยู่)
```

---

## วิธีแก้ไข (ครบทุกขั้นตอน)

### 1. ส่ง session จาก server ลงมาให้ SessionProvider

**`app/layout.tsx`** — เปลี่ยนเป็น async server component:

```tsx
// app/layout.tsx
import { getServerSession } from "next-auth";
import { authOptions } from "@/app/api/auth/[...nextauth]/auth";
import { Providers } from "./providers";

export default async function RootLayout({ children }) {
  // ดึง session จาก server ก่อน render
  const session = await getServerSession(authOptions);

  return (
    <html lang="th">
      <body>
        <Providers session={session}>
          {children}
        </Providers>
      </body>
    </html>
  );
}
```

**`app/providers.tsx`** — รับ session prop และปิด refetch:

```tsx
// app/providers.tsx
"use client";

import { SessionProvider } from "next-auth/react";
import type { Session } from "next-auth";
import type { ReactNode } from "react";

interface ProvidersProps {
  children: ReactNode;
  session: Session | null;
}

export function Providers({ children, session }: ProvidersProps) {
  return (
    // ส่ง session จาก server — client ไม่ต้อง fetch /api/auth/session ตอน hydration
    // ปิด refetchOnWindowFocus และ refetchInterval เพื่อป้องกัน CLIENT_FETCH_ERROR
    <SessionProvider
      session={session}
      basePath="/api/auth"
      refetchOnWindowFocus={false}
      refetchInterval={0}
    >
      {children}
    </SessionProvider>
  );
}
```

### 2. แก้ proxy.ts matcher ให้ exclude /api/* ทั้งหมด

```ts
// proxy.ts
export const config = {
  matcher: [
    // ❌ อย่าใช้แบบนี้ — exclude แค่ api/auth ไม่พอ
    // '/((?!api/auth|_next/static|_next/image|favicon.ico).*)'

    // ✅ ถูกต้อง — exclude /api/ ทั้งหมด + escape . ใน extension
    '/((?!api/|_next/static|_next/image|favicon\\.ico|sitemap\\.xml|robots\\.txt).*)',
  ],
};
```

**ทดสอบ regex ก่อน deploy:**
```js
const re = /^\/((?!api\/|_next\/static|_next\/image|favicon\.ico|sitemap\.xml|robots\.txt).*)/;

// ต้องได้ผลแบบนี้:
re.test('/api/auth/session')  // false = SKIP ✅
re.test('/api/auth/csrf')     // false = SKIP ✅
re.test('/api/cart/sync')     // false = SKIP ✅
re.test('/_next/static/x.js') // false = SKIP ✅
re.test('/products')          // true  = PROXY ✅
re.test('/login')             // true  = PROXY ✅
```

### 4. แก้ login page — ใช้ fetch แทน getSession() หลัง signIn

`getSession()` จาก `next-auth/react` อาจ return session เก่าหรือ null ทันทีหลัง `signIn()` เพราะ JWT ยังไม่ sync กับ client state

```tsx
// ❌ ผิด — getSession() อาจ return null หลัง signIn() ทันที
import { signIn, getSession } from "next-auth/react";
const session = await getSession();

// ✅ ถูกต้อง — fetch โดยตรงเพื่อดึง session ที่ update แล้ว
const sessionRes = await fetch("/api/auth/session");
const session = await sessionRes.json();
if (session?.user?.role === "admin") {
  router.push("/admin/dashboard");
} else {
  router.push("/");
}
```

```ts
// app/api/auth/[...nextauth]/auth.ts
export const authOptions: NextAuthOptions = {
  // ...
  debug: false, // ❌ อย่าใช้ process.env.NODE_ENV === "development"
                // debug: true ทำให้ NextAuth POST ไปที่ /_log ซึ่ง proxy อาจดักจับ
};
```

---

## ผลลัพธ์หลังแก้ไข

| ก่อนแก้ | หลังแก้ |
|---------|---------|
| Client fetch `/api/auth/session` ตอน hydration | Server ส่ง session มาพร้อมกับ HTML |
| `Failed to fetch` ใน React 19 + Turbopack | ไม่มี initial fetch — session พร้อมทันที |
| Routes เป็น `○ (Static)` | Routes เป็น `ƒ (Dynamic)` — session-aware |

---

## ทำไม Turbopack ถึงเจอปัญหานี้มากกว่า Webpack

Turbopack มี **HMR timing** และ **module graph** ที่ต่างจาก webpack — ทำให้ React 19 Strict Mode double-invoke + initial hydration fetch เกิดขึ้นในช่วงที่ connection ยังไม่ stable

Webpack ช้ากว่าในการ compile ทำให้ browser มีเวลา establish connection ก่อนที่ `useSession` จะ trigger fetch — จึงไม่เจอปัญหานี้บ่อย

---

## Checklist สำหรับโปรเจกต์ใหม่

- [ ] `RootLayout` เป็น `async` และเรียก `getServerSession(authOptions)`
- [ ] `SessionProvider` รับ `session` prop, `basePath="/api/auth"`, `refetchOnWindowFocus={false}`, `refetchInterval={0}`
- [ ] `proxy.ts` matcher exclude `/api/` ทั้งหมด (ไม่ใช่แค่ `/api/auth`)
- [ ] `authOptions` ตั้ง `debug: false`
- [ ] Login page ใช้ `fetch("/api/auth/session")` แทน `getSession()` หลัง `signIn()`
- [ ] `NEXTAUTH_URL` ตรงกับ URL จริงใน `.env.local`
- [ ] `NEXTAUTH_SECRET` ตั้งค่าไว้ (จำเป็นใน production)

---

## ไฟล์ที่เกี่ยวข้อง

| ไฟล์ | บทบาท |
|------|-------|
| `app/layout.tsx` | ดึง session จาก server แล้วส่งลง Providers |
| `app/providers.tsx` | รับ session prop → ส่งให้ SessionProvider |
| `proxy.ts` | matcher ต้อง exclude `/api/*` ทั้งหมด |
| `app/api/auth/[...nextauth]/auth.ts` | authOptions — ปิด debug |
| `.env.local` | `NEXTAUTH_URL`, `NEXTAUTH_SECRET` |

---

## อ้างอิง

- [NextAuth.js — Session Management](https://next-auth.js.org/getting-started/client#sessionprovider)
- [NextAuth CLIENT_FETCH_ERROR](https://next-auth.js.org/errors#client_fetch_error)
- [Next.js 16 proxy.ts convention](proxy-ts.md)

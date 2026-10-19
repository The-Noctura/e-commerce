# Architecture Overview

## Project Structure Analysis

```
e-commerce/
├── app/                          # Next.js App Router (v13+)
│   ├── api/
│   │   └── produk/route.ts       # API Route - GET only (Read)
│   ├── dashboard/
│   │   ├── layout.tsx            # Dashboard layout with sidebar navigation
│   │   ├── page.tsx              # Dashboard home (static cards)
│   │   ├── produk/page.tsx       # Product list (read-only table)
│   │   └── pengaturan/page.tsx   # Settings placeholder
│   ├── produk/
│   │   ├── page.tsx              # Product listing with search & API demo
│   │   └── [id]/page.tsx         # Dynamic product detail (Static Generation)
│   ├── globals.css               # Tailwind CSS imports
│   ├── layout.tsx                # Root layout with header/footer
│   └── page.tsx                  # Home page (static)
├── components/
│   ├── PencarianProduk.tsx       # Client-side search component ('use client')
│   └── DaftarProdukApi.tsx       # Client-side fetch from /api/produk ('use client')
├── lib/
│   └── produk.ts                 # TypeScript interface + mock data array
├── next.config.ts                # Minimal Next.js config (no output: 'export')
├── tsconfig.json                 # Strict TypeScript config
└── package.json                  # Next.js 16.3.5, React 19.2.8
```

## Router Configuration

**App Router is used** (not Pages Router):
- File-based routing under `app/` directory
- Dynamic routes via `[id]` folder convention
- Route groups not utilized
- No `middleware.ts` present

## Next.js Configuration (`next.config.ts`)

```typescript
const nextConfig: NextConfig = {
  /* config options here */
};
```

**Critical Observations:**
- **No `output: 'export'`** — Application is NOT configured for static export
- **No `images.unoptimized`** — Image optimization enabled (requires server)
- **No experimental features** — No Server Actions, no PPR config
- **No rewrites/headers** — No API proxy or custom routing

## Why the Application Runs as Static

### 1. **Data Source is Hardcoded Mock Data** (`lib/produk.ts:9-44`)
```typescript
export const daftarProduk: Produk[] = [
  { id: 1, nama: "Laptop Gaming", harga: 15000000, ... },
  // ... 4 more static objects
];
```
- Zero database integration
- Zero external API dependency
- Data baked into JavaScript bundle at build time

### 2. **API Route Only Implements GET** (`app/api/produk/route.ts:4-5`)
```typescript
export async function GET() {
  return NextResponse.json(daftarProduk);
}
```
- No POST (Create), PUT/PATCH (Update), DELETE endpoints
- Directly returns the same mock array — no persistence layer

### 3. **Dynamic Route Uses `generateMetadata` + Direct Data Access** (`app/produk/[id]/page.tsx`)
```typescript
const produk = daftarProduk.find((p) => p.id === id);
```
- No `generateStaticParams` — but data is static so it works
- Page is **statically generated at build time** because:
  - No `fetch()` with `cache: 'no-store'`
  - No `cookies()`/`headers()` usage
  - No database calls
  - Next.js detects no dynamic dependencies → treats as static

### 4. **Client Components Fetch from Static API** (`components/DaftarProdukApi.tsx:16`)
```typescript
const res = await fetch("/api/produk");
```
- Fetches from same-origin API route
- API route returns static mock data
- No authentication, no mutations

### 5. **Dashboard Pages Are Purely Presentational**
- `/dashboard/produk/page.tsx` — reads `daftarProduk` directly (server component)
- `/dashboard/page.tsx` — static cards with placeholder text
- `/dashboard/pengaturan/page.tsx` — "coming soon" placeholder

## Rendering Strategy Summary

| Route | Rendering Type | Data Source | Dynamic? |
|-------|---------------|-------------|----------|
| `/` | Static (SSG) | None | No |
| `/produk` | Static (SSG) | `daftarProduk` import | No |
| `/produk/[id]` | Static (SSG) | `daftarProduk` import | No (params static) |
| `/api/produk` | Static Response | `daftarProduk` import | No |
| `/dashboard` | Static (SSG) | None | No |
| `/dashboard/produk` | Static (SSG) | `daftarProduk` import | No |
| `/dashboard/pengaturan` | Static (SSG) | None | No |

## Missing Dynamic Capabilities

| Feature | Status | Reason |
|---------|--------|--------|
| Server Actions | ❌ None | Not implemented |
| API Mutations (POST/PUT/DELETE) | ❌ None | Only GET exists |
| Database/ORM | ❌ None | No Prisma, Drizzle, etc. |
| Authentication | ❌ None | No NextAuth, Clerk, etc. |
| Session/Cookie Management | ❌ None | No `cookies()` usage |
| Real-time Updates | ❌ None | No WebSockets/SSE |
| ISR (Incremental Static Regeneration) | ❌ None | No `revalidate` config |

## Build Output Evidence

The `.next/export-marker.json` exists but **`next.config.ts` has no `output: 'export'`**. This suggests:
- A previous build may have used `next export` (legacy)
- Or the marker was created by a different configuration
- Current config builds as **standalone server** (default for App Router)

**Conclusion**: The application is "static" not because of Next.js static export configuration, but because **all data is hardcoded in TypeScript files** and **no backend persistence layer exists**.
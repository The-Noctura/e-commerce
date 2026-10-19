# Data Flow Analysis

## Current Data Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         DATA FLOW DIAGRAM                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌──────────────┐     Import      ┌──────────────────┐                    │
│   │ lib/produk.ts │ ──────────────► │ Server Components │                    │
│   │ (Mock Data)  │                 │ - app/produk/page │                    │
│   └──────────────┘                 │ - app/produk/[id] │                    │
│         │                          │ - dashboard/produk│                    │
│         │                          └──────────────────┘                    │
│         │                                    │                            │
│         │           ┌────────────────────────┘                            │
│         ▼           ▼                                                     │
│   ┌─────────────────────────┐                                             │
│   │  app/api/produk/route.ts│  GET /api/produk                            │
│   │  (API Route - READ ONLY)│  Returns: daftarProduk[]                    │
│   └───────────┬─────────────┘                                             │
│               │                                                           │
│               ▼                                                           │
│   ┌─────────────────────────┐     fetch()      ┌──────────────────────┐  │
│   │   Client Components     │ ───────────────► │  Browser Runtime     │  │
│   │ - PencarianProduk.tsx   │                  │  - useState (query)  │  │
│   │ - DaftarProdukApi.tsx   │                  │ - useEffect (fetch)  │  │
│   └─────────────────────────┘                  └──────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Data Sources

### 1. Primary: `lib/produk.ts` (Single Source of Truth)
```typescript
export interface Produk {
  id: number;
  nama: string;
  harga: number;
  deskripsi: string;
  kategori?: string;
}

export const daftarProduk: Produk[] = [ /* 5 hardcoded products */ ];
```

**Characteristics:**
- TypeScript const array — immutable at runtime (no mutation methods exported)
- 5 products, IDs 1-5
- Categories: "Elektronik", "Aksesoris"
- No timestamps, no stock/inventory, no images, no SKUs
- No relationships (categories not normalized)

### 2. API Layer: `app/api/produk/route.ts`
```typescript
export async function GET() {
  return NextResponse.json(daftarProduk);
}
```

**Capabilities:**
| Method | Implemented | Purpose |
|--------|-------------|---------|
| GET | ✅ | List all products |
| POST | ❌ | Create product |
| PUT/PATCH | ❌ | Update product |
| DELETE | ❌ | Delete product |

**Response Format:**
```json
[
  {"id":1,"nama":"Laptop Gaming","harga":15000000,"deskripsi":"...","kategori":"Elektronik"},
  ...
]
```

## Data Consumption Patterns

### Pattern A: Direct Import (Server Components)
```typescript
// app/produk/page.tsx, app/produk/[id]/page.tsx, app/dashboard/produk/page.tsx
import { daftarProduk } from "@/lib/produk";
```
- **When**: Build time / Server render time
- **Caching**: Automatic (Next.js caches module imports)
- **Freshness**: Only updates on rebuild

### Pattern B: Client-Side Fetch (Client Components)
```typescript
// components/DaftarProdukApi.tsx
const res = await fetch("/api/produk");
const data = await res.json();
```
- **When**: Browser runtime (hydration + user interaction)
- **Caching**: Browser cache + Next.js Data Cache (GET = Force-Cache default)
- **Freshness**: Stale until next deploy or manual revalidation

### Pattern C: Props Drilling (Client Component from Server)
```typescript
// app/produk/page.tsx
<PencarianProduk produk={daftarProduk} />
```
- **When**: Server render → serialized to RSC payload → client hydrates
- **Data Size**: Full product array sent to client (5 items = negligible)

## E-Commerce Feature Gap Analysis

### 🛒 Shopping Cart (Keranjang Belanja)
| Aspect | Status | Missing |
|--------|--------|---------|
| Add to Cart | ❌ | No cart state, no API, no persistence |
| Update Quantity | ❌ | No cart data model |
| Remove Item | ❌ | N/A |
| Cart Persistence | ❌ | No localStorage/cookie/database |
| Cart Summary | ❌ | No checkout flow |

### 💳 Checkout Process
| Aspect | Status | Missing |
|--------|--------|---------|
| Shipping Address | ❌ | No forms, no validation |
| Payment Integration | ❌ | No Stripe/Midtrans/Xendit |
| Order Creation | ❌ | No Order model, no API |
| Order Confirmation | ❌ | No email/notification |
| Order History | ❌ | No user-orders relationship |

### 🔐 Authentication & Authorization
| Aspect | Status | Missing |
|--------|--------|---------|
| User Registration | ❌ | No auth pages, no user model |
| Login/Logout | ❌ | No session management |
| Role-Based Access | ❌ | Dashboard accessible to all |
| Protected Routes | ❌ | No middleware |
| Admin vs Customer | ❌ | Single dashboard for all |

### 📦 Product Management (CRUD)
| Operation | Server Component | API Route | Client Component | Database |
|-----------|-----------------|-----------|------------------|----------|
| **Create** | ❌ | ❌ | ❌ | ❌ |
| **Read** (List) | ✅ Direct import | ✅ GET /api/produk | ✅ fetch() | ❌ |
| **Read** (Detail) | ✅ Direct import | ❌ | ❌ | ❌ |
| **Update** | ❌ | ❌ | ❌ | ❌ |
| **Delete** | ❌ | ❌ | ❌ | ❌ |

### 📊 Dashboard Functionality
| Feature | Current State | Required for Dynamic |
|---------|---------------|---------------------|
| Product Table | Static display | Inline edit, delete buttons |
| Add Product Form | ❌ Placeholder only | Modal/form + POST API |
| Stock Management | ❌ No stock field | Inventory model |
| Category Management | ❌ Hardcoded strings | Category CRUD |
| Analytics/Summary | ❌ Static cards | Real queries/aggregations |

## Data Flow for Hypothetical CRUD Operations

### Create Product (Current: Impossible)
```
User Action → Form Submit → POST /api/produk → Validate → Insert DB → Revalidate Cache → Return 201
                                      ↑
                              MISSING: API handler, DB, validation, auth
```

### Update Product (Current: Impossible)
```
User Action → Edit Form → PUT /api/produk/[id] → Validate → Update DB → Revalidate → Return 200
                                      ↑
                              MISSING: API handler, DB, validation, auth
```

### Delete Product (Current: Impossible)
```
User Action → Confirm → DELETE /api/produk/[id] → Check Ref → Delete DB → Revalidate → Return 204
                                      ↑
                              MISSING: API handler, DB, referential integrity, auth
```

## State Management Status

| Layer | Technology | Scope | Persistence |
|-------|------------|-------|-------------|
| Server State | None (static imports) | Request | Build-time only |
| Client State (UI) | `useState` (React) | Component | Memory (lost on refresh) |
| Client State (Data) | `useState` + `fetch` | Component | Refetch on mount |
| Global State | None (no Context/Redux/Zustand) | N/A | N/A |
| Server Session | None | N/A | N/A |

## Critical Data Integrity Issues

1. **No ID Generation Strategy** — Manual ID assignment in mock data
2. **No Referential Integrity** — Categories as strings, not FK
3. **No Audit Trail** — No createdAt/updatedAt
4. **No Soft Delete** — No isDeleted flag
5. **No Concurrency Control** — No version/timestamp for optimistic locking
6. **No Validation Layer** — No Zod/Yup schemas for API input

## Summary: Why CRUD is Non-Existent

The application has **Read-only data flow** because:
1. **Data Source** = TypeScript const array (compile-time constant)
2. **API Surface** = Single GET endpoint
3. **Persistence** = None (no database, no file storage)
4. **Mutations** = Zero implementation across all layers
5. **Auth/Authorization** = Zero (anyone can access dashboard)
6. **State Management** = Local component state only (ephemeral)
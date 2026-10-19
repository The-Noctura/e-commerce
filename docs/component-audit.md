# Component Audit

## Component Inventory

| Component | File | Type | Lines | 'use client' | Interactivity |
|-----------|------|------|-------|--------------|---------------|
| RootLayout | `app/layout.tsx` | Server | 50 | No | Navigation links only |
| HomePage | `app/page.tsx` | Server | 33 | No | Static links |
| ProdukPage | `app/produk/page.tsx` | Server | 32 | No | Composes client components |
| ProdukDetailPage | `app/produk/[id]/page.tsx` | Server | 96 | No | Static display + Link |
| DashboardLayout | `app/dashboard/layout.tsx` | Server | 73 | No | Navigation links |
| DashboardPage | `app/dashboard/page.tsx` | Server | 32 | No | Static cards |
| DashboardProdukPage | `app/dashboard/produk/page.tsx` | Server | 51 | No | Static table |
| DashboardPengaturanPage | `app/dashboard/pengaturan/page.tsx` | Server | 25 | No | Placeholder text |
| **PencarianProduk** | `components/PencarianProduk.tsx` | **Client** | 62 | **Yes** | **Search input, filter, Links** |
| **DaftarProdukApi** | `components/DaftarProdukApi.tsx` | **Client** | 76 | **Yes** | **Fetch, loading, error states** |

## Client Component Analysis

### 1. PencarianProduk (`components/PencarianProduk.tsx`)

```tsx
"use client";

interface PencarianProdukProps {
  produk: Produk[];  // Received as props from server component
}
```

**Interactive Elements:**
| Element | Type | Handler | Connected to Backend? |
|---------|------|---------|----------------------|
| `<input id="search">` | Controlled input | `onChange={(e) => setQuery(e.target.value)}` | ❌ Local state only |
| `<Link href="/produk/${item.id}">` | Navigation | Native Next.js Link | ❌ Client-side routing only |

**State Management:**
```typescript
const [query, setQuery] = useState("");           // Local search query
const hasilFilter = produk.filter(...);           // Derived state (memoized inline)
```

**Issues:**
- Props `produk` received at render time — **cannot refresh without parent re-render**
- No debounce on search input (filters on every keystroke)
- No "clear search" button
- No keyboard accessibility (Enter to submit, Escape to clear)
- Results render as `<ul><li>` — not semantic for product cards

**Missing CRUD Connections:**
- ❌ No "Add to Cart" button
- ❌ No "Edit Product" link (would need auth)
- ❌ No "Delete Product" action

---

### 2. DaftarProdukApi (`components/DaftarProdukApi.tsx`)

```tsx
"use client";

const [produk, setProduk] = useState<Produk[]>([]);
const [loading, setLoading] = useState(true);
const [error, setError] = useState<string | null>(null);
```

**Interactive Elements:**
| Element | Type | Handler | Connected to Backend? |
|---------|------|---------|----------------------|
| `useEffect(() => { fetch('/api/produk') }, [])` | Side effect | Mount-only fetch | ✅ READ only (GET) |
| Loading spinner | Conditional render | N/A | N/A |
| Error message | Conditional render | N/A | N/A |
| Product list | Static render | N/A | ❌ Display only |

**Data Flow:**
```
Mount → fetch('/api/produk') → GET /api/produk → JSON response → setProduk(data) → Render
```

**Issues:**
- **No retry mechanism** on failure
- **No refresh/reload button** for user to re-fetch
- **No optimistic updates** (not applicable without mutations)
- **Race condition handling** via `cancelled` flag (good practice)
- **No pagination/infinite scroll** — loads all at once
- **No cache invalidation strategy** — stale until page refresh

**Missing CRUD Connections:**
- ❌ No "Create Product" button/form
- ❌ No "Edit" button per row
- ❌ No "Delete" button per row
- ❌ No bulk actions (select multiple, delete selected)

---

## Server Component Analysis

### 3. ProdukPage (`app/produk/page.tsx`)

```tsx
// Server Component - No 'use client'
import { daftarProduk } from "@/lib/produk";
import PencarianProduk from "@/components/PencarianProduk";
import DaftarProdukApi from "@/components/DaftarProdukApi";

export default function ProdukPage() {
  return (
    <section>
      <PencarianProduk produk={daftarProduk} />  // Props: full array
      <DaftarProdukApi />                         // Self-fetching
    </section>
  );
}
```

**Architecture Issue:** Dual data fetching pattern
- `PencarianProduk` receives data via **props** (server → client)
- `DaftarProdukApi` fetches same data via **API** (client → server → client)
- **Result**: Same data loaded twice, two sources of truth

**Missing Interactive Elements:**
- ❌ No "Tambah Produk" button (Create)
- ❌ No category filter
- ❌ No sort controls (price, name, date)
- ❌ No view toggle (grid/list)

---

### 4. ProdukDetailPage (`app/produk/[id]/page.tsx`)

```tsx
// Server Component - Async (Next.js 15+ params as Promise)
export default async function ProdukDetailPage({ params }: ProdukDetailProps) {
  const resolvedParams = await params;
  const id = Number(resolvedParams.id);
  const produk = daftarProduk.find((p) => p.id === id);
  // ... render
}
```

**Interactive Elements:**
| Element | Type | Handler | Connected to Backend? |
|---------|------|---------|----------------------|
| `<Link href="/produk">` | Navigation | Native | ❌ Routing only |

**Missing Interactive Elements (Standard E-Commerce):**
- ❌ **Add to Cart** button (primary CTA)
- ❌ **Quantity Selector** (input + increment/decrement)
- ❌ **Wishlist/Favorite** button
- ❌ **Share** button
- ❌ **Related Products** section
- ❌ **Reviews/Ratings** display + form
- ❌ **Stock Availability** indicator
- ❌ **Image Gallery** (no images in data model)

---

### 5. DashboardProdukPage (`app/dashboard/produk/page.tsx`)

```tsx
// Server Component - Static table
{daftarProduk.map((produk) => (
  <tr key={produk.id}>
    <td>{produk.nama}</td>
    <td>Rp {produk.harga.toLocaleString("id-ID")}</td>
    <td>{produk.kategori}</td>
    {/* MISSING: Actions column */}
  </tr>
))}
```

**Missing Interactive Elements (Admin Dashboard Standard):**
| Missing Element | Purpose | Backend Needed |
|----------------|---------|----------------|
| "Tambah Produk" button | Navigate to create form | POST API + Form |
| "Edit" button per row | Navigate to edit form | PUT API + Form |
| "Hapus" button per row | Delete with confirmation | DELETE API |
| Search/Filter toolbar | Filter table client/server-side | Query params |
| Pagination | Large datasets | LIMIT/OFFSET |
| Bulk delete checkbox | Multi-delete | Batch API |
| Export CSV/PDF | Reporting | Stream response |
| Stock column + edit | Inventory management | PATCH /stock |

**Current State:** Read-only display table — **zero admin actions possible**

---

## Form & Button Audit

### Forms Present: **ZERO**
- No `<form>` elements anywhere
- No form validation (Zod, React Hook Form, etc.)
- No controlled/uncontrolled input patterns for data entry

### Buttons with Potential Actions (All Non-Functional):

| Location | Button/Link | Intended Action | Actual Behavior |
|----------|-------------|-----------------|-----------------|
| `/produk` | "Lihat Produk" | Navigate | Works (Link) |
| `/produk` | "Buka Dashboard" | Navigate | Works (Link) |
| `/produk/[id]` | "Kembali ke Daftar Produk" | Navigate | Works (Link) |
| Dashboard sidebar | Nav links | Navigate | Works (Link) |
| Dashboard cards | None | Placeholder | Static text |
| `PencarianProduk` | Search input | Filter local | Works (local) |
| `DaftarProdukApi` | None | N/A | Display only |

### Interactive Elements Requiring Backend (All Missing):

| Feature | Required Component | Required API | Required DB |
|---------|-------------------|--------------|-------------|
| User Login | LoginForm | POST /api/auth/login | Users table |
| User Register | RegisterForm | POST /api/auth/register | Users table |
| Add Product | ProductForm (Modal/Page) | POST /api/produk | Products table |
| Edit Product | ProductForm (Prefilled) | PUT /api/produk/[id] | Products table |
| Delete Product | Confirm Dialog | DELETE /api/produk/[id] | Products table |
| Add to Cart | Button + Quantity | POST /api/cart | Cart table |
| Update Cart | Quantity Input | PATCH /api/cart/[id] | Cart table |
| Checkout | Multi-step Form | POST /api/orders | Orders table |
| Category CRUD | CategoryForm | CRUD /api/kategori | Categories table |

---

## Accessibility & UX Gaps

| Component | Issue | Severity |
|-----------|-------|----------|
| `PencarianProduk` | No `aria-label` on input (has sr-only label ✓) | Low |
| `PencarianProduk` | No live region for results count | Medium |
| `DaftarProdukApi` | No `aria-live` for loading/error states | Medium |
| `DashboardProdukPage` | Table lacks `<caption>` | Low |
| `DashboardProdukPage` | No keyboard navigation for rows | Medium |
| All | No focus management on route change | Low |
| All | No skip-to-content link | Medium |

---

## Component Dependency Graph

```
app/layout.tsx (Server)
├── Header: Link, Link
└── Main: {children}
    ├── app/page.tsx (Server)
    │   └── Link, Link
    ├── app/produk/page.tsx (Server)
    │   ├── PencarianProduk (Client) ← props: daftarProduk
    │   └── DaftarProdukApi (Client) ← fetch: /api/produk
    ├── app/produk/[id]/page.tsx (Server)
    │   └── Link
    └── app/dashboard/layout.tsx (Server)
        ├── NavigationLinks (Server) → Link ×3
        └── Main: {children}
            ├── app/dashboard/page.tsx (Server)
            ├── app/dashboard/produk/page.tsx (Server)
            │   └── Table (static)
            └── app/dashboard/pengaturan/page.tsx (Server)
```

**Key Observations:**
- **No shared state** between components (no Context, no external store)
- **No component composition** for CRUD (no Form, Modal, Button primitives)
- **Client components only at leaves** — no interactive parents
- **Server components pass data down** — no callback props for mutations

---

## Summary: Component Readiness for CRUD

| Category | Ready? | Work Needed |
|----------|--------|-------------|
| **UI Primitives** (Button, Input, Modal, Form) | ❌ | Build design system or install shadcn/ui |
| **Data Fetching** (React Query / SWR) | ❌ | Replace manual fetch with library |
| **Form Handling** (React Hook Form + Zod) | ❌ | Install and create form components |
| **State Management** (Zustand / Context) | ❌ | Add cart, auth, UI state stores |
| **Optimistic Updates** | ❌ | Requires mutation library + API |
| **Error Boundaries** | ❌ | Add per-route error.tsx files |
| **Loading States** (Skeleton) | ❌ | Create skeleton components |
| **Confirmation Dialogs** | ❌ | Build or install dialog component |
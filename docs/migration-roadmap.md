# Migration Roadmap: Static → Dynamic E-Commerce

## Executive Summary

This project is a **Next.js 16 App Router application with zero backend integration**. All data is hardcoded in `lib/produk.ts`. To enable CRUD and dynamic features, a **phased migration** adding database, API mutations, authentication, and client-state management is required.

**Estimated Effort**: 8-12 weeks for MVP with core e-commerce features
**Team Size**: 1-2 full-stack developers
**Risk Level**: Medium (greenfield backend, existing frontend mostly reusable)

---

## Phase 0: Foundation (Week 1-2) — *Prerequisites*

### 0.1 Database & ORM Setup
```bash
# Recommended Stack
npm install prisma @prisma/client        # ORM
npm install postgres                     # or mysql2, sqlite3 for dev
npx prisma init
```

**Schema Design (`prisma/schema.prisma`):**
```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id            String    @id @default(cuid())
  email         String    @unique
  passwordHash  String
  name          String?
  role          Role      @default(CUSTOMER)
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
  orders        Order[]
  cart          CartItem[]
  addresses     Address[]
}

model Category {
  id          String    @id @default(cuid())
  name        String    @unique
  slug        String    @unique
  description String?
  products    Product[]
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt
}

model Product {
  id          String    @id @default(cuid())
  name        String
  slug        String    @unique
  description String
  price       Int       // Store in cents (minor units)
  stock       Int       @default(0)
  images      String[]  // URLs
  isActive    Boolean   @default(true)
  categoryId  String
  category    Category  @relation(fields: [categoryId], references: [id])
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt
  cartItems   CartItem[]
  orderItems  OrderItem[]
}

model CartItem {
  id        String   @id @default(cuid())
  quantity  Int      @default(1)
  userId    String
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  productId String
  product   Product  @relation(fields: [productId], references: [id], onDelete: Cascade)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@unique([userId, productId])
}

model Order {
  id              String       @id @default(cuid())
  orderNumber     String       @unique
  status          OrderStatus  @default(PENDING)
  subtotal        Int
  tax             Int
  shipping        Int
  total           Int
  userId          String
  user            User         @relation(fields: [userId], references: [id])
  shippingAddress Json         // Snapshot
  billingAddress  Json         // Snapshot
  createdAt       DateTime     @default(now())
  updatedAt       DateTime     @updatedAt
  items           OrderItem[]
}

model OrderItem {
  id        String  @id @default(cuid())
  quantity  Int
  price     Int     // Price at time of order
  orderId   String
  order     Order   @relation(fields: [orderId], references: [id], onDelete: Cascade)
  productId String
  product   Product @relation(fields: [productId], references: [id])
}

enum Role {
  CUSTOMER
  ADMIN
}

enum OrderStatus {
  PENDING
  CONFIRMED
  PROCESSING
  SHIPPED
  DELIVERED
  CANCELLED
  REFUNDED
}
```

### 0.2 Environment & Config
```bash
# .env
DATABASE_URL="postgresql://user:pass@localhost:5432/ecommerce"
NEXTAUTH_SECRET="generate-with-openssl-rand-base64-32"
NEXTAUTH_URL="http://localhost:3000"

# Payment (Phase 3)
MIDTRANS_SERVER_KEY="..."
MIDTRANS_CLIENT_KEY="..."
```

### 0.3 Seed Script
```typescript
// prisma/seed.ts
import { PrismaClient } from '@prisma/client';
import bcrypt from 'bcryptjs';

const prisma = new PrismaClient();

async function main() {
  const passwordHash = await bcrypt.hash('password123', 12);
  
  const admin = await prisma.user.upsert({
    where: { email: 'admin@example.com' },
    update: {},
    create: { email: 'admin@example.com', passwordHash, name: 'Admin', role: 'ADMIN' },
  });

  const electronics = await prisma.category.create({
    data: { name: 'Elektronik', slug: 'elektronik' },
  });
  const aksesoris = await prisma.category.create({
    data: { name: 'Aksesoris', slug: 'aksesoris' },
  });

  await prisma.product.createMany({
    data: [
      { name: 'Laptop Gaming', slug: 'laptop-gaming', description: '...', price: 1500000000, stock: 10, categoryId: electronics.id },
      // ... migrate existing 5 products
    ],
  });
}

main().finally(() => prisma.$disconnect());
```

---

## Phase 1: Read API & Server Components (Week 2-3)

### 1.1 API Routes — Full CRUD
```
app/api/
├── produk/
│   ├── route.ts              # GET (list), POST (create)
│   └── [id]/
│       ├── route.ts          # GET (detail), PUT (update), DELETE
│       └── stok/
│           └── route.ts      # PATCH (stock update)
├── kategori/
│   ├── route.ts              # GET, POST
│   └── [id]/route.ts         # GET, PUT, DELETE
├── auth/
│   ├── register/route.ts
│   ├── login/route.ts
│   └── logout/route.ts
├── cart/
│   ├── route.ts              # GET (user cart), POST (add)
│   └── [id]/route.ts         # PUT (qty), DELETE
├── orders/
│   ├── route.ts              # GET (list), POST (create)
│   └── [id]/route.ts         # GET (detail), PUT (status - admin)
└── upload/
    └── route.ts              # POST (product images)
```

**Example: `app/api/produk/route.ts`**
```typescript
import { NextRequest, NextResponse } from 'next/server';
import { prisma } from '@/lib/prisma';
import { productCreateSchema } from '@/lib/validations/product';
import { getServerSession } from 'next-auth';
import { authOptions } from '@/lib/auth';

export async function GET(request: NextRequest) {
  const { searchParams } = new URL(request.url);
  const page = parseInt(searchParams.get('page') || '1');
  const limit = parseInt(searchParams.get('limit') || '12');
  const category = searchParams.get('category');
  const search = searchParams.get('search');
  const sort = searchParams.get('sort') || 'newest';

  const where = {
    isActive: true,
    ...(category && { category: { slug: category } }),
    ...(search && {
      OR: [
        { name: { contains: search, mode: 'insensitive' } },
        { description: { contains: search, mode: 'insensitive' } },
      ],
    }),
  };

  const [products, total] = await Promise.all([
    prisma.product.findMany({
      where,
      include: { category: true },
      orderBy: sort === 'price_asc' ? { price: 'asc' }
        : sort === 'price_desc' ? { price: 'desc' }
        : { createdAt: 'desc' },
      skip: (page - 1) * limit,
      take: limit,
    }),
    prisma.product.count({ where }),
  ]);

  return NextResponse.json({
    data: products,
    pagination: { page, limit, total, totalPages: Math.ceil(total / limit) },
  });
}

export async function POST(request: NextRequest) {
  const session = await getServerSession(authOptions);
  if (!session || session.user.role !== 'ADMIN') {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }

  const body = await request.json();
  const validated = productCreateSchema.parse(body);

  const product = await prisma.product.create({
    data: validated,
    include: { category: true },
  });

  // Revalidate cache
  revalidatePath('/produk');
  revalidatePath('/dashboard/produk');

  return NextResponse.json(product, { status: 201 });
}
```

### 1.2 Server Components — Data Fetching with Cache Control
```typescript
// app/produk/page.tsx
import { getProducts } from '@/lib/actions/product';

export default async function ProdukPage({
  searchParams,
}: {
  searchParams: Promise<{ page?: string; category?: string; search?: string }>;
}) {
  const resolvedParams = await searchParams;
  const products = await getProducts(resolvedParams);

  return (
    <ProductListPage products={products} searchParams={resolvedParams} />
  );
}

// lib/actions/product.ts
'use server';

import { prisma } from '@/lib/prisma';
import { revalidatePath } from 'next/cache';

export async function getProducts(params: {
  page?: string;
  category?: string;
  search?: string;
  sort?: string;
}) {
  // Same logic as API but direct DB access for Server Components
  // Use unstable_cache for caching with tags
}

export async function createProduct(data: ProductInput) {
  const product = await prisma.product.create({ data });
  revalidatePath('/produk');
  revalidatePath('/dashboard/produk');
  return product;
}
```

---

## Phase 2: Authentication & Authorization (Week 3-4)

### 2.1 NextAuth.js v5 (Auth.js) Setup
```bash
npm install next-auth@beta @auth/prisma-adapter bcryptjs
npm install -D @types/bcryptjs
```

```typescript
// lib/auth.ts
import NextAuth from 'next-auth';
import Credentials from 'next-auth/providers/credentials';
import { PrismaAdapter } from '@auth/prisma-adapter';
import { prisma } from '@/lib/prisma';
import bcrypt from 'bcryptjs';

export const { handlers, auth, signIn, signOut } = NextAuth({
  adapter: PrismaAdapter(prisma),
  providers: [
    Credentials({
      credentials: { email: {}, password: {} },
      authorize: async (credentials) => {
        const user = await prisma.user.findUnique({
          where: { email: credentials.email as string },
        });
        if (!user) return null;
        const valid = await bcrypt.compare(
          credentials.password as string,
          user.passwordHash
        );
        if (!valid) return null;
        return { id: user.id, email: user.email, name: user.name, role: user.role };
      },
    }),
  ],
  callbacks: {
    async jwt({ token, user }) {
      if (user) token.role = user.role;
      return token;
    },
    async session({ session, token }) {
      session.user.id = token.sub;
      session.user.role = token.role;
      return session;
    },
  },
  pages: { signIn: '/login' },
});
```

### 2.2 Middleware Protection
```typescript
// middleware.ts
import { auth } from '@/lib/auth';

export default auth((req) => {
  const isAdmin = req.auth?.user?.role === 'ADMIN';
  const isDashboard = req.nextUrl.pathname.startsWith('/dashboard');
  const isApiAdmin = req.nextUrl.pathname.startsWith('/api/') && 
    !req.nextUrl.pathname.startsWith('/api/auth');

  if (isDashboard && !req.auth) {
    return Response.redirect(new URL('/login', req.url));
  }
  if (isApiAdmin && !isAdmin) {
    return NextResponse.json({ error: 'Forbidden' }, { status: 403 });
  }
});

export const config = { matcher: ['/dashboard/:path*', '/api/:path*'] };
```

---

## Phase 3: Client State & Mutations (Week 4-5)

### 3.1 React Query + Server Actions
```bash
npm install @tanstack/react-query @tanstack/react-query-devtools
npm install zod react-hook-form @hookform/resolvers
```

```typescript
// lib/queryClient.ts
'use client';
import { QueryClient } from '@tanstack/react-query';

export function getQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: {
        staleTime: 60 * 1000,
        refetchOnWindowFocus: false,
      },
    },
  });
}
```

```tsx
// components/providers/QueryProvider.tsx
'use client';
import { QueryClientProvider } from '@tanstack/react-query';
import { getQueryClient } from '@/lib/queryClient';

export function QueryProvider({ children }: { children: React.ReactNode }) {
  const [queryClient] = useState(() => getQueryClient());
  return (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  );
}
```

### 3.2 Server Actions for Mutations
```typescript
// lib/actions/cart.ts
'use server';

import { prisma } from '@/lib/prisma';
import { getServerSession } from 'next-auth';
import { authOptions } from '@/lib/auth';
import { revalidatePath } from 'next/cache';

export async function addToCart(productId: string, quantity: number = 1) {
  const session = await getServerSession(authOptions);
  if (!session) throw new Error('Unauthorized');

  const cartItem = await prisma.cartItem.upsert({
    where: { userId_productId: { userId: session.user.id, productId } },
    update: { quantity: { increment: quantity } },
    create: { userId: session.user.id, productId, quantity },
    include: { product: true },
  });

  revalidatePath('/produk');
  revalidatePath('/cart');
  return cartItem;
}

export async function updateCartQuantity(cartItemId: string, quantity: number) {
  const session = await getServerSession(authOptions);
  if (!session) throw new Error('Unauthorized');

  if (quantity <= 0) {
    await prisma.cartItem.delete({ where: { id: cartItemId } });
  } else {
    await prisma.cartItem.update({
      where: { id: cartItemId },
      data: { quantity },
    });
  }

  revalidatePath('/cart');
}

export async function removeFromCart(cartItemId: string) {
  const session = await getServerSession(authOptions);
  if (!session) throw new Error('Unauthorized');

  await prisma.cartItem.delete({ where: { id: cartItemId } });
  revalidatePath('/cart');
}
```

### 3.3 Client Hooks for Mutations
```typescript
// hooks/useCart.ts
'use client';
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query';

export function useCart() {
  const queryClient = useQueryClient();
  
  const { data: cart } = useQuery({
    queryKey: ['cart'],
    queryFn: () => fetch('/api/cart').then(r => r.json()),
  });

  const addMutation = useMutation({
    mutationFn: ({ productId, quantity }: { productId: string; quantity?: number }) =>
      fetch('/api/cart', {
        method: 'POST',
        body: JSON.stringify({ productId, quantity }),
      }).then(r => r.json()),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ['cart'] }),
  });

  return { cart, addToCart: addMutation.mutate, isAdding: addMutation.isPending };
}
```

---

## Phase 4: UI Components & Forms (Week 5-7)

### 4.1 Design System (shadcn/ui)
```bash
npx shadcn@latest init
npx shadcn@latest add button input label textarea select checkbox dialog toast table form
```

### 4.2 Product Form (Create/Edit)
```tsx
// components/admin/ProductForm.tsx
'use client';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { productSchema } from '@/lib/validations/product';
import { Button, Input, Textarea, Select } from '@/components/ui';

interface ProductFormProps {
  initialData?: Product;
  onSubmit: (data: ProductInput) => Promise<void>;
}

export function ProductForm({ initialData, onSubmit }: ProductFormProps) {
  const form = useForm<ProductInput>({
    resolver: zodResolver(productSchema),
    defaultValues: initialData || { name: '', price: 0, description: '', categoryId: '', stock: 0 },
  });

  return (
    <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-4">
      <FormField
        control={form.control}
        name="name"
        render={({ field }) => <FormItem><FormLabel>Nama Produk</FormLabel><FormControl><Input {...field} /></FormControl></FormItem>}
      />
      {/* ... other fields */}
      <Button type="submit" disabled={form.formState.isSubmitting}>
        {initialData ? 'Update' : 'Buat Produk'}
      </Button>
    </form>
  );
}
```

### 4.3 Cart & Checkout UI
```tsx
// app/cart/page.tsx (Server Component)
import { getCart } from '@/lib/actions/cart';
import { CartClient } from '@/components/cart/CartClient';

export default async function CartPage() {
  const cart = await getCart();
  return <CartClient initialCart={cart} />;
}

// components/cart/CartClient.tsx
'use client';
import { useCart } from '@/hooks/useCart';

export function CartClient({ initialCart }) {
  const { cart, updateQuantity, removeItem } = useCart();
  // Render with quantity inputs, remove buttons, checkout CTA
}
```

---

## Phase 5: Payments & Orders (Week 7-9)

### 5.1 Midtrans Integration (Indonesia)
```bash
npm install midtrans-client
```

```typescript
// lib/payments/midtrans.ts
import midtransClient from 'midtrans-client';

export const snap = new midtransClient.Snap({
  isProduction: false,
  serverKey: process.env.MIDTRANS_SERVER_KEY!,
  clientKey: process.env.MIDTRANS_CLIENT_KEY!,
});

export async function createTransaction(order: Order, user: User) {
  const parameter = {
    transaction_details: {
      order_id: order.orderNumber,
      gross_amount: order.total,
    },
    customer_details: {
      first_name: user.name || 'Customer',
      email: user.email,
    },
    item_details: order.items.map(item => ({
      id: item.productId,
      price: item.price,
      quantity: item.quantity,
      name: item.product.name,
    })),
  };

  return snap.createTransaction(parameter);
}
```

### 5.2 Webhook Handler
```typescript
// app/api/webhooks/midtrans/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { prisma } from '@/lib/prisma';
import crypto from 'crypto';

export async function POST(request: NextRequest) {
  const body = await request.json();
  const { order_id, transaction_status, signature_key } = body;

  // Verify signature
  const expectedSignature = crypto
    .createHash('sha512')
    .update(`${order_id}${process.env.MIDTRANS_SERVER_KEY}`)
    .digest('hex');

  if (signature_key !== expectedSignature) {
    return NextResponse.json({ error: 'Invalid signature' }, { status: 400 });
  }

  const statusMap = {
    settlement: 'CONFIRMED',
    capture: 'CONFIRMED',
    cancel: 'CANCELLED',
    deny: 'CANCELLED',
    expire: 'CANCELLED',
  };

  await prisma.order.update({
    where: { orderNumber: order_id },
    data: { status: statusMap[transaction_status] || 'PENDING' },
  });

  return NextResponse.json({ success: true });
}
```

---

## Phase 6: Dashboard Admin Features (Week 8-10)

### 6.1 Admin Product Management
```tsx
// app/dashboard/produk/page.tsx → Server Component with actions
// - Table with edit/delete buttons per row
// - "Tambah Produk" button → Dialog with ProductForm
// - Bulk actions (delete selected)
// - Search, filter, pagination (server-side)

// app/dashboard/produk/[id]/edit/page.tsx → Edit form page
```

### 6.2 Order Management
```tsx
// app/dashboard/orders/page.tsx
// - Order table with status badges
// - Status update dropdown (PENDING → CONFIRMED → SHIPPED → DELIVERED)
// - Order detail modal with items, addresses, payment info
```

### 6.3 Analytics (Optional)
```typescript
// lib/actions/analytics.ts
export async function getDashboardStats() {
  const [totalRevenue, totalOrders, totalProducts, totalUsers] = await Promise.all([
    prisma.order.aggregate({ _sum: { total: true }, where: { status: 'DELIVERED' } }),
    prisma.order.count(),
    prisma.product.count({ where: { isActive: true } }),
    prisma.user.count({ where: { role: 'CUSTOMER' } }),
  ]);
  return { totalRevenue, totalOrders, totalProducts, totalUsers };
}
```

---

## Phase 7: Polish & Production (Week 10-12)

### 7.1 Performance
- [ ] `next.config.ts` → `images: { remotePatterns: [...] }` for product images
- [ ] ISR with `revalidate: 60` on product pages
- [ ] `unstable_cache` for category trees, product lists
- [ ] Bundle analysis: `npm run build && npx @next/bundle-analyzer`

### 7.2 SEO & Metadata
```typescript
// app/produk/[id]/page.tsx
export async function generateMetadata({ params }): Promise<Metadata> {
  const product = await getProductById((await params).id);
  return {
    title: product.name,
    description: product.description,
    openGraph: {
      images: product.images[0],
      type: 'product',
    },
    other: {
      'product:price:amount': String(product.price / 100),
      'product:price:currency': 'IDR',
    },
  };
}
```

### 7.3 Error Handling
```
app/
├── error.tsx           # Global error boundary
├── not-found.tsx       # 404 page
├── loading.tsx         # Route loading states
└── global-error.tsx    # Root error (rare)
```

### 7.4 Testing
```bash
npm install -D vitest @testing-library/react @testing-library/user-event
npm install -D playwright @playwright/test
```

### 7.5 Deployment
```yaml
# .github/workflows/deploy.yml
# Vercel + PostgreSQL (Neon/Supabase/PlanetScale)
# Or Docker + Kubernetes
```

---

## Migration Checklist Summary

| Phase | Deliverable | Status | Dependencies |
|-------|-------------|--------|--------------|
| 0 | Database schema, Prisma, Seed | 🔴 | — |
| 1 | Full CRUD API Routes | 🔴 | Phase 0 |
| 1 | Server Components with DB | 🔴 | Phase 0 |
| 2 | NextAuth + Middleware | 🔴 | Phase 0 |
| 3 | React Query + Server Actions | 🔴 | Phase 1, 2 |
| 3 | Cart & Wishlist hooks | 🔴 | Phase 2, 3 |
| 4 | shadcn/ui + Forms | 🔴 | Phase 3 |
| 4 | Product Form (Admin) | 🔴 | Phase 4 |
| 4 | Cart/Checkout UI | 🔴 | Phase 3, 4 |
| 5 | Midtrans Integration | 🔴 | Phase 3, 4 |
| 5 | Webhook + Order Flow | 🔴 | Phase 5 |
| 6 | Admin Dashboard CRUD | 🔴 | Phase 1, 2, 4 |
| 6 | Order Management | 🔴 | Phase 5 |
| 7 | ISR, SEO, Error Boundaries | 🔴 | Phase 1-6 |
| 7 | Tests + CI/CD | 🔴 | Phase 7 |

---

## Alternative: Minimal Viable Dynamic (2-3 Weeks)

If timeline is constrained, deliver **read-write products only**:

1. **Week 1**: Prisma + SQLite (local) + Seed + API CRUD
2. **Week 2**: Server Actions for mutations + Admin product table with edit/delete
3. **Week 3**: Client-side cart (localStorage) + Checkout simulation + Deploy

**Trade-offs**: No auth, no payments, no orders, localStorage cart lost on device change.

---

## Architecture Decision Records (ADRs)

| ADR | Decision | Rationale |
|-----|----------|-----------|
| ADR-001 | Prisma ORM | Type-safe, migration support, Prisma Adapter for NextAuth |
| ADR-002 | NextAuth v5 (Auth.js) | Built-in Prisma adapter, App Router support, credentials + OAuth |
| ADR-003 | Server Actions for mutations | Reduces API boilerplate, integrates with `revalidatePath`, type-safe |
| ADR-004 | React Query for client fetching | Caching, deduping, optimistic updates, devtools |
| ADR-005 | Zod + React Hook Form | Schema validation shared client/server, great DX |
| ADR-006 | Midtrans for payments | Indonesia market, Snap popup, webhook support |
| ADR-007 | shadcn/ui | Copy-paste components, Tailwind native, accessible, customizable |

---

## Risk Mitigation

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Prisma migration issues | Medium | High | Use `prisma migrate dev` locally, test on staging |
| NextAuth v5 breaking changes | Medium | Medium | Pin version, read changelog, integration tests |
| Midtrans sandbox complexity | Low | Medium | Use official docs, test all status codes |
| Performance at scale | Low | High | Add Redis caching, CDN, read replicas later |
| TypeScript strictness errors | High | Low | Fix incrementally, use `@ts-expect-error` sparingly |

---

## Next Immediate Steps (This Week)

1. [ ] `npm install prisma @prisma/client postgres`
2. [ ] `npx prisma init` → configure `schema.prisma`
3. [ ] Create seed script with existing 5 products
4. [ ] `npx prisma migrate dev --name init`
5. [ ] Build `/api/produk` GET with pagination + search
6. [ ] Convert `app/produk/page.tsx` to fetch from DB
7. [ ] Add `revalidatePath` on mutations (when created)

**Success Criteria for Week 1**: Products loaded from PostgreSQL, API returns paginated results, zero hardcoded data in components.
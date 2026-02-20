# NYC Coffee — Architecture

## Tech Stack
- **Framework:** Next.js 14+ (App Router, TypeScript)
- **Styling:** Tailwind CSS
- **Database:** Supabase (PostgreSQL)
- **LLM:** Anthropic Claude (claude-sonnet-4-20250514) via @anthropic-ai/sdk
- **Streaming:** Vercel AI SDK (`ai` package)
- **Charts:** Recharts
- **Icons:** lucide-react (NO emojis)
- **Fonts:** DM Serif Display, DM Sans, JetBrains Mono (via next/font/google)
- **Hosting:** Vercel

---

## File Structure

```
nyc-coffee/
├── docs/
│   ├── PRODUCT_SPEC.md          # Product requirements & user group definitions
│   ├── STYLE_GUIDE.md           # Visual design rules (colors, fonts, components)
│   ├── ARCHITECTURE.md          # This file — structure & patterns
│   └── MENU_RULES.md            # Menu data, hidden rules, edge cases
│
├── src/
│   ├── app/
│   │   ├── layout.tsx           # Root layout: fonts, nav, global providers
│   │   ├── page.tsx             # Customer chat view (default route)
│   │   ├── globals.css          # Tailwind base + CSS variables
│   │   ├── barista/
│   │   │   └── page.tsx         # Barista order queue
│   │   ├── dashboard/
│   │   │   └── page.tsx         # Owner analytics dashboard
│   │   └── api/
│   │       ├── chat/
│   │       │   └── route.ts     # POST — Claude AI streaming chat
│   │       └── orders/
│   │           ├── route.ts     # GET all orders, POST new order
│   │           └── [id]/
│   │               └── route.ts # PATCH order status
│   │
│   ├── components/
│   │   ├── chat/
│   │   │   ├── ChatInterface.tsx    # Main chat container
│   │   │   ├── MessageBubble.tsx    # Individual message display
│   │   │   ├── ChatInput.tsx        # Text input + send button
│   │   │   ├── VoiceToggle.tsx      # Mic/keyboard mode switch
│   │   │   ├── VoiceIndicator.tsx   # Pulsing mic animation
│   │   │   └── OrderReceipt.tsx     # Styled receipt card in chat
│   │   ├── barista/
│   │   │   ├── OrderQueue.tsx       # Queue layout with status sections
│   │   │   └── TicketCard.tsx       # Individual order ticket
│   │   ├── dashboard/
│   │   │   ├── KpiCards.tsx         # Top-level metric cards
│   │   │   ├── HourlyChart.tsx      # Orders-by-hour bar chart
│   │   │   ├── TopItems.tsx         # Best-selling items list/chart
│   │   │   └── CategoryBreakdown.tsx # Coffee/tea/pastry donut chart
│   │   └── shared/
│   │       ├── Nav.tsx              # Navigation (bottom tabs mobile, sidebar desktop)
│   │       ├── StatusBadge.tsx      # Reusable status pill
│   │       └── Logo.tsx             # NYC Coffee logo/wordmark
│   │
│   └── lib/
│       ├── supabase.ts          # Supabase client initialization
│       ├── system-prompt.ts     # Full AI cashier system prompt
│       ├── menu.ts              # Menu data as typed constants
│       ├── types.ts             # Shared TypeScript interfaces
│       └── utils.ts             # Formatting helpers (price, time, etc.)
│
├── orders.csv                   # Sample order export (required deliverable)
├── .env.local                   # API keys (not committed)
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

---

## Key Patterns

### Data Flow
1. Customer talks to AI via chat → messages sent to `/api/chat` → Claude responds via streaming
2. When AI confirms order, response includes `order_json` code block
3. Client-side parses the JSON → POSTs to `/api/orders` → Supabase insert
4. Barista view reads from `/api/orders` + Supabase real-time subscription
5. Barista updates status → PATCH `/api/orders/[id]` → Supabase update
6. Dashboard reads all orders → computes metrics client-side

### API Contracts

**POST /api/chat**
```typescript
// Request
{ messages: Array<{ role: "user" | "assistant", content: string }> }
// Response: streaming text (Vercel AI SDK format)
```

**GET /api/orders**
```typescript
// Query params: ?status=pending&date=2026-02-19 (both optional)
// Response
{ orders: Order[] }
```

**POST /api/orders**
```typescript
// Request
{ items: OrderItem[], subtotal: number, tax: number, total: number }
// Response
{ id: string, order_number: number }
```

**PATCH /api/orders/[id]**
```typescript
// Request
{ status: "pending" | "in-progress" | "completed" }
// Response
{ order: Order }
```

### TypeScript Types (define in lib/types.ts)
```typescript
interface OrderItem {
  name: string;                    // "Large Iced Oat Milk Latte"
  category: "coffee" | "tea" | "pastry";
  size?: "small" | "large";
  temperature?: "hot" | "iced";
  milk?: string;
  addOns?: string[];
  sweetness?: string;
  iceLevel?: string;
  basePrice: number;
  addOnTotal: number;
  itemTotal: number;
}

interface Order {
  id: string;
  order_number: number;
  status: "pending" | "in-progress" | "completed";
  items: OrderItem[];
  subtotal: number;
  tax: number;
  total: number;
  created_at: string;
  completed_at: string | null;
}
```

### Component Rules
- Server components by default. Only add `"use client"` when the component needs interactivity.
- Client components: ChatInterface, VoiceToggle, OrderQueue (real-time), dashboard charts
- Every status display uses the shared `StatusBadge` component
- All icons from `lucide-react` — zero emojis
- All prices displayed with `font-mono` class and formatted to 2 decimal places

### Supabase Table Schema
```sql
create table orders (
  id uuid default gen_random_uuid() primary key,
  order_number serial unique,
  status text default 'pending' check (status in ('pending', 'in-progress', 'completed')),
  items jsonb not null,
  subtotal decimal(10,2) not null,
  tax decimal(10,2) not null,
  total decimal(10,2) not null,
  created_at timestamptz default now(),
  completed_at timestamptz
);

-- Index for common queries
create index idx_orders_status on orders(status);
create index idx_orders_created_at on orders(created_at);

-- Enable real-time for barista view
alter publication supabase_realtime add table orders;
```

### Environment Variables (.env.local)
```
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
ANTHROPIC_API_KEY=your_anthropic_key
```

# NYC Coffee — Style Guide

## Design Philosophy
Warm, clean, confident. Independent NYC coffee shop — not a chain, not a tech startup.
Think: exposed brick warmth meets sharp modern typography. Approachable but polished.

---

## Colors

Use these as CSS variables in globals.css AND in tailwind.config.ts under `extend.colors.brand`.

| Token           | Value     | Tailwind Equivalent | Usage                          |
|-----------------|-----------|---------------------|--------------------------------|
| bg              | `#FAFAF8` | stone-50 (custom)   | Page backgrounds               |
| bg-card         | `#FFFFFF` | white               | Card surfaces                  |
| bg-dark         | `#1C1917` | stone-900           | Barista view background        |
| text            | `#1C1917` | stone-900           | Primary text                   |
| text-muted      | `#78716C` | stone-500           | Secondary/helper text          |
| primary         | `#B45309` | amber-700           | Buttons, active states, links  |
| primary-hover   | `#92400E` | amber-800           | Button hover                   |
| primary-light   | `#FEF3C7` | amber-100           | Light primary backgrounds      |
| accent-green    | `#059669` | emerald-600         | Success, completed states      |
| accent-blue     | `#2563EB` | blue-600            | In-progress states             |
| danger          | `#DC2626` | red-600             | Errors, destructive actions    |
| border          | `#E7E5E4` | stone-200           | Card borders, dividers         |

---

## Typography

Load via `next/font/google` in layout.tsx:

```typescript
import { DM_Serif_Display, DM_Sans, JetBrains_Mono } from "next/font/google";

const serif = DM_Serif_Display({ subsets: ["latin"], weight: "400", variable: "--font-serif" });
const sans = DM_Sans({ subsets: ["latin"], variable: "--font-sans" });
const mono = JetBrains_Mono({ subsets: ["latin"], variable: "--font-mono" });
```

| Role        | Font              | Usage                                     |
|-------------|-------------------|--------------------------------------------|
| Headings    | DM Serif Display  | Page titles, card headers, logo            |
| Body        | DM Sans           | Everything else — UI text, chat, labels    |
| Mono        | JetBrains Mono    | Prices, order numbers, totals, timestamps  |

---

## Icons

**ALWAYS use lucide-react. NEVER use emojis, emoji unicode, or icon fonts.**

```tsx
import { Coffee, ShoppingBag, BarChart3 } from "lucide-react";
```

| Context              | Size  | strokeWidth |
|----------------------|-------|-------------|
| Inline with text     | 16    | 1.5         |
| Default / buttons    | 18    | 1.5         |
| Navigation           | 20    | 1.5         |
| Hero / empty states  | 32    | 1           |

Common icons to use:
- Navigation: `Coffee` (customer), `ClipboardList` (barista), `BarChart3` (dashboard)
- Actions: `Send`, `Mic`, `Keyboard`, `Play`, `Check`, `X`
- Status: `Clock` (pending), `Loader2` (in progress, add animate-spin), `CheckCircle2` (done)
- Dashboard: `DollarSign`, `ShoppingBag`, `TrendingUp`, `Package`
- Misc: `ChevronRight`, `Plus`, `Volume2`, `VolumeX`

---

## Component Patterns

### Buttons
```
Primary:   bg-amber-700 hover:bg-amber-800 text-white rounded-lg px-4 py-2.5 font-medium
Secondary: bg-white border border-stone-200 hover:bg-stone-50 text-stone-900 rounded-lg px-4 py-2.5
Ghost:     hover:bg-stone-100 text-stone-600 rounded-lg px-3 py-2
```
- Minimum height: 44px (tap target)
- Always rounded-lg, NEVER rounded-full on buttons

### Cards
```
bg-white rounded-xl border border-stone-200 shadow-sm
Padding: p-4 on mobile, p-5 on md+
```

### Inputs
```
w-full rounded-lg border border-stone-300 px-4 py-2.5 text-sm
focus:outline-none focus:ring-2 focus:ring-amber-500 focus:border-transparent
placeholder:text-stone-400
```

### Status Badges
```
Pending:     bg-amber-100 text-amber-800 rounded-full px-2.5 py-0.5 text-xs font-medium
In Progress: bg-blue-100 text-blue-800 rounded-full px-2.5 py-0.5 text-xs font-medium
Completed:   bg-emerald-100 text-emerald-800 rounded-full px-2.5 py-0.5 text-xs font-medium
```

---

## Spacing & Layout

### Mobile-first breakpoints
- Default (no prefix): 0-639px — phone portrait
- `sm:` 640px+ — phone landscape
- `md:` 768px+ — tablet (barista primary)
- `lg:` 1024px+ — desktop (dashboard primary)

### View-specific max widths
- Customer chat: `max-w-lg mx-auto` (always single column)
- Barista queue: full width, `grid grid-cols-1 md:grid-cols-2 gap-3`
- Dashboard: `max-w-6xl mx-auto`

### Page padding
- Mobile: `px-4 py-4`
- Desktop: `px-6 py-6` or `px-8 py-8`

### Card gaps
- Mobile: `gap-3`
- Desktop: `gap-4`

---

## Responsive Rules

1. ALL components are built mobile-first. Start with the mobile layout, add md: and lg: overrides.
2. No horizontal scrolling. Ever.
3. No fixed pixel widths on containers. Use max-w-* and w-full.
4. Touch targets minimum 44x44px on mobile.
5. Chat input bar must respect safe-area-inset-bottom for phones with gesture bars.
6. Dashboard charts must resize fluidly — use ResponsiveContainer from Recharts.

---

## NEVER DO — Hard Rules
- Never use emojis anywhere in the UI (not in text, headings, badges, nothing)
- Never use Inter, Roboto, Arial, or system font stack
- Never use purple or blue gradients
- Never use rounded-full on buttons
- Never hardcode widths on containers
- Never add horizontal scroll on mobile
- Never use more than 2 font weights in one component (regular + medium, or regular + bold)
- Never put placeholder text like "Lorem ipsum" — use realistic coffee shop content

# NYC Coffee — AI Voice Cashier

## Product Overview
AI-powered ordering system for a busy NYC coffee shop at 512 West 43rd Street.
Three views serving three user groups. Mobile-first. Fast. Warm but efficient.

---

## User Groups & What They Care About

### 1. Customers (ordering via chat/voice)
- **Speed.** They're New Yorkers. They don't want 20 questions.
- They speak naturally: "lemme get a large iced oat milk latte with caramel"
- They might order for multiple people in one session
- They want to see their total before confirming
- They want confirmation that the order went through
- **Primary device: phone (standing in line or walking in)**
- They appreciate a quick, relevant suggestion — not a hard sell

### 2. Baristas (making drinks from the ticket queue)
- **Clarity above all.** Zero ambiguity on what to make.
- They glance at the screen from 2-3 feet away while working
- Ticket info should read in the order they make the drink:
  drink name > size > temperature > milk > add-ons > sweetness > ice
- They need to know: what's next, what's in progress, what's done
- **Primary device: tablet (iPad mounted behind counter)**
- New orders should appear automatically — no manual refresh

### 3. Store Owner (reviewing daily performance)
- Checks this at end of day or during a break
- Wants fast answers to: "How did we do today?" / "What's selling?" / "When's our rush?"
- **Not data-savvy.** No jargon, no complex visualizations.
- Cares about: revenue, order volume, popular items, busy hours, what to stock
- **Primary device: phone or laptop**

---

## Upsell & Recommendation Strategy

The AI cashier should make ONE natural suggestion per drink ordered, at most.

### When to suggest
- After each drink is confirmed (before asking "anything else?")
- Before finalizing the full order ("Anything else I can get you?")

### Pairing logic
| Drink Ordered        | Suggest Add-on             | Suggest Pastry           |
|----------------------|----------------------------|--------------------------|
| Latte                | Caramel or Hazelnut syrup  | Plain or Choc Croissant  |
| Americano            | Extra espresso shot         | Banana Bread             |
| Cold Brew            | Oat milk splash            | Chocolate Chip Cookie    |
| Mocha                | Extra shot                 | Chocolate Croissant      |
| Matcha Latte         | Extra matcha shot           | Plain Croissant          |
| Coffee Frappuccino   | Hazelnut syrup             | Chocolate Chip Cookie    |
| Any tea              | (none)                     | Plain Croissant          |

### Tone rules
- Conversational, not salesy: "A lot of people add a shot of caramel to that — want one?"
- Never suggest an add-on that doesn't apply to their drink
- Don't upsell pastries if they already ordered one
- If they say "that's it" or "I'm good," stop immediately — never push twice
- Vary the phrasing so it doesn't feel scripted

---

## Feature Scope

### Must Have (build these)
- Customer: multi-turn chat with voice/text toggle, order confirmation + receipt
- Barista: live order queue with status management (pending/in-progress/completed)
- Owner: daily dashboard with revenue, volume, top items, hourly breakdown
- Persistent order storage in Supabase
- Menu rule enforcement (see MENU_RULES.md)
- Natural upsell suggestions

### Nice to Have (mention in interview as "what's next")
- Order estimated wait time based on queue depth
- Sound/vibration notification for baristas on new orders
- "Repeat my last order" for returning customers
- Inventory alerts (pastry running low)
- Weekly/monthly trend comparisons on dashboard
- Customer satisfaction rating after order

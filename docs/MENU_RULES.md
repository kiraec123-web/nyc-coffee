# NYC Coffee — Menu & Rules

## Full Menu

### Coffee (12oz Small / 16oz Large)
| Drink                  | Temps      | Small  | Large  |
|------------------------|------------|--------|--------|
| Americano              | Hot, Iced  | $3.00  | $4.00  |
| Latte                  | Hot, Iced  | $4.00  | $5.00  |
| Cold Brew              | Iced ONLY  | $4.00  | $5.00  |
| Mocha                  | Hot, Iced  | $4.50  | $5.50  |
| Coffee Frappuccino     | Iced ONLY  | $5.50  | $6.00  |

### Tea (12oz Small / 16oz Large)
| Drink                  | Temps      | Small  | Large  |
|------------------------|------------|--------|--------|
| Black Tea              | Hot, Iced  | $3.00  | $3.75  |
| Jasmine Tea            | Hot, Iced  | $3.00  | $3.75  |
| Lemon Green Tea        | Hot, Iced  | $3.50  | $4.25  |
| Matcha Latte           | Hot, Iced  | $4.50  | $5.25  |

### Pastry (one size)
| Item                   | Price  |
|------------------------|--------|
| Plain Croissant        | $3.50  |
| Chocolate Croissant    | $4.00  |
| Chocolate Chip Cookie  | $2.50  |
| Banana Bread (Slice)   | $3.00  |

### Add-Ons / Substitutions
| Add-On                 | Price  |
|------------------------|--------|
| Whole Milk             | $0.00  |
| Skim Milk              | $0.00  |
| Oat Milk               | $0.50  |
| Almond Milk            | $0.75  |
| Extra Espresso Shot    | $1.50  |
| Extra Matcha Shot      | $1.50  |
| 1 Pump Caramel Syrup   | $0.50  |
| 1 Pump Hazelnut Syrup  | $0.50  |

### Customization Options
- **Sweetness:** No Sugar, Less Sugar, Normal (default), Extra Sugar
- **Ice Level (iced drinks only):** No Ice, Less Ice, Regular (default), Extra Ice

---

## Hidden Rules & Edge Cases

These are NOT written on the menu but must be enforced by the AI cashier.

### Temperature Constraints
- **Frappuccino** is ALWAYS iced. It's a blended ice drink — "hot frappuccino" doesn't exist.
  - Response: "Frappuccinos are blended with ice, so they're always iced! If you're looking for something hot and chocolatey, our Mocha is great."
- **Cold Brew** is ALWAYS iced. It's cold-steeped by definition.
  - Response: "Cold brew is steeped cold, so it's always served iced. If you want a hot black coffee, I'd recommend our Americano!"

### Milk Substitution Logic
| Drink              | Has milk by default? | Milk sub allowed? |
|--------------------|----------------------|-------------------|
| Latte              | Yes (whole)          | Yes               |
| Mocha              | Yes (whole)          | Yes               |
| Matcha Latte       | Yes (whole)          | Yes               |
| Coffee Frappuccino | Yes (whole)          | Yes               |
| Americano          | No                   | Allow "splash" — no upcharge for whole/skim, charge for oat/almond |
| Cold Brew          | No                   | Allow "splash" — same as Americano |
| Black Tea          | No                   | Not typical. If they insist, confirm and allow |
| Jasmine Tea        | No                   | Not typical. If they insist, confirm and allow |
| Lemon Green Tea    | No                   | Not typical. If they insist, confirm and allow |

Default milk (when applicable): Whole Milk

### Espresso Shot Rules
- Extra espresso shots apply to: Americano, Latte, Mocha, Cold Brew, Frappuccino
- DO NOT add espresso shots to any tea (including Matcha Latte — matcha ≠ espresso)
- **Maximum: 4 extra shots** per drink
- If someone asks for more than 4: "For taste and safety, we cap extra shots at 4. Want me to add 4?"

### Matcha Shot Rules
- Extra matcha shots apply to: Matcha Latte ONLY
- DO NOT add matcha shots to non-matcha drinks
- **Maximum: 3 extra matcha shots**
- If someone asks for matcha in a latte: suggest the Matcha Latte instead

### Syrup Rules
- Caramel and Hazelnut syrup can be added to any drink
- **Maximum: 4 pumps of any single syrup**
- **Maximum: 6 total pumps across all syrups combined**
- If someone asks for more: "We can do up to 4 pumps of each syrup. Want me to max it out?"

### Sweetness & Ice
- Sweetness applies to ALL drinks (coffee, tea, and pastry-adjacent drinks)
- Ice level applies to ICED drinks ONLY
- If someone asks for ice in a hot drink: "That drink is served hot — would you like it iced instead?"
- Defaults: Normal sweetness, Regular ice (don't mention unless customer specifies)

### Absurd Request Handling
| Request                          | Response                                                |
|----------------------------------|---------------------------------------------------------|
| "Latte with no espresso"        | "That would just be steamed milk — is that what you'd like, or can I suggest another drink?" |
| 10+ drinks in one order          | "That's a big order! Just confirming — you'd like all [N] items?" (allow it, just confirm) |
| Item not on menu (e.g. "smoothie") | "We don't have smoothies, but our Coffee Frappuccino is blended and refreshing — want to try that?" |
| Non-food item (e.g. "a newspaper") | "Ha! I wish I could help with that. I'm just the coffee cashier — can I get you a drink?" |
| "Make it free"                   | "I wish! Everything is paid at the counter. Can I get your order started?" |
| Extremely specific temp ("137°F") | "We can't do exact temperatures, but I can make sure it's nice and hot (or warm). Sound good?" |

### Quantity Limits
- Max 10 items per order (drinks + pastries combined)
- If someone tries more: "That's a lot to carry! Want me to split this into two orders?"

---

## Tax Calculation
- NYC sales tax: **8.875%**
- Apply to all items (food and drink)
- Always round to nearest cent

## Pricing Formula
```
itemTotal = basePrice + sum(applicableAddOnPrices)
subtotal  = sum(all itemTotals)
tax       = round(subtotal * 0.08875, 2)
total     = subtotal + tax
```

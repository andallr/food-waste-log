# 🍽️ Food Waste Log

**Restaurant food waste tracker with daily COGS impact calculation.**

Built overnight as part of the Restaurant Systems Platform suite.

---

## What It Does

Restaurants lose 4–10% of food revenue to waste. This tool gives operators a dead-simple daily log to track every item that gets thrown out — and shows what it's actually costing them.

### Features

- **Log waste entries** — item name, quantity, unit (oz/lb/ea/etc), cost per unit, and reason (spoilage / prep loss / overproduction / dropped / other)
- **Auto-calculated dollar value** per entry (qty × cost)
- **Daily total** waste cost with color coding (green/amber/red)
- **7-day rolling total** — see your week at a glance
- **COGS waste %** — enter today's projected revenue, see waste as % of sales with a visual progress bar
- **Date navigation** — browse any past day, log retroactively
- **Delete entries** with one click
- **localStorage persistence** — survives page refresh, no backend needed
- **Print-ready report** — clean print stylesheet hides UI chrome
- **Demo data pre-loaded** — doesn't look empty on first open

---

## Tech Stack

- Single HTML file — no build step, no dependencies, no framework
- Vanilla JavaScript
- localStorage for persistence
- Works offline

---

## Aesthetic

Dark background (`#1a1a1a`), warm amber accents (`#d4a017`), clean sans-serif typography. Consistent with other tools in the Restaurant Systems Platform suite.

---

## Usage

Open `index.html` in any browser. That's it.

### Adding an entry

1. Enter item name, quantity, unit, cost per unit, and reason
2. Click **+ Add** (or press Enter from the cost field)
3. Entry appears in the table immediately

### COGS Impact

Enter your projected daily revenue in the field at the top. The tool calculates waste as a % of sales and shows a color-coded bar:

- 🟢 Green: < 2% — excellent
- 🟡 Amber: 2–5% — normal range
- 🔴 Red: > 5% — investigate

### Print Report

Click **🖨️ Print Report** in the header. The form and controls hide automatically, leaving a clean daily waste report.

---

## What To Change Next

- **Sync across devices** — replace localStorage with a simple API (Supabase, D1, etc.)
- **Export to CSV** — button to download the day's log
- **Category grouping** — protein / produce / dairy / dry goods
- **Par-level alerts** — flag items that waste repeatedly
- **Weekly trend chart** — simple bar chart of daily totals
- **Multi-location** — location selector for restaurant groups
- **Staff attribution** — who logged it

---

## Part of

**Restaurant Systems Platform** — a suite of operational tools built for kitchen operators who'd rather run a tight ship than dig through spreadsheets.

---

*Built 2026-03-10 | Rusty Randroid overnight build*

# DUKANI SHOP MANAGER v3.0

A complete offline-first shop management system for local retail and wholesale businesses.
No server, no database, no monthly fees. Runs in any browser.

---

## Project Structure

```
dukani/
├── index.html          ← Entry point — open this in your browser
├── css/
│   └── main.css        ← All styles, variables, responsive layout
├── js/
│   ├── store.js        ← Data layer: localStorage, state, helpers
│   ├── ui.js           ← Navigation, modals, toast notifications
│   ├── modules.js      ← Dashboard, POS, Inventory, Customers, Sales, Expenses
│   ├── ml.js           ← ML Restock Engine (linear regression + WMA)
│   ├── ai-insights.js  ← AI Business Advisor (plain-English insights)
│   └── exports.js      ← Excel (.xlsx) and PDF report generation
└── README.md           ← This file
```

---

## Features

### Core Modules
| Module | Description |
|---|---|
| Dashboard | 8 live metric cards, low stock alerts, recent sales |
| Point of Sale | Product grid, cart, cash/credit checkout, wholesale mode |
| Inventory | Full product list, retail + wholesale pricing, profit margin %, restock |
| Customers & Credit | Credit limits, balance tracking, payment recording |
| Sales History | Full transaction log, cash vs credit breakdown |
| Expense Tracker | Record expenses by category, stock value panel, category breakdown |

### Intelligence Layer
| Feature | Description |
|---|---|
| AI Business Insights | Plain-English advisor: health score, sales trend, credit risk, stock demand, profit analysis, action list |
| Smart Restock AI | ML model predicts when each product runs out, suggests order quantities and cost |

### Exports
- **Excel** — Full report (Inventory, Sales, Customers, Expenses sheets)
- **PDF** — Printable business report via browser print dialog

---

## How to Run

### Option 1 — VS Code + Live Server (Recommended)
1. Open the `dukani/` folder in VS Code
2. Install the **Live Server** extension by Ritwick Dey
3. Right-click `index.html` → **Open with Live Server**
4. App opens at `http://127.0.0.1:5500`

### Option 2 — Direct browser open
1. Double-click `index.html`
2. Some browsers block localStorage on `file://` — use Live Server if data doesn't save

### Option 3 — Deploy online (Netlify Drop)
1. Go to [netlify.com/drop](https://netlify.com/drop)
2. Drag the entire `dukani/` folder onto the page
3. Get a live URL instantly — works from any device

---

## Data Storage

All data is saved to **localStorage** in your browser automatically after every action.
- Data persists across browser sessions
- Data is stored locally on your device — private and secure
- Use the **Excel export** at end of each day as a backup

---

## ML Model Details

The Restock AI uses two algorithms blended together:

**1. Linear Regression**
- Plots your daily sales on a time axis
- Finds the trend line (slope = rate of change over time)
- R² score measures how well the model fits your data

**2. Weighted Moving Average**
- Recent sales count 2× more than older ones
- Adapts quickly to sudden changes in demand

**Blending**: 40% Linear Regression + 60% WMA
- Falls back to simple average if fewer than 3 data points
- Confidence score shown per product (improves with more sales)
- Suggests a 14-day safety buffer for all restock orders

---

## AI Insights Engine

Reads all data and generates plain-English analysis covering:
- **Business Health Score** (0–100) based on stock, credit, profit, trend
- **Sales Snapshot** — today, this month vs last month, busiest day
- **Credit Risk** — who owes what, high-risk customers
- **Stock & Inventory** — out-of-stock, high-demand items, stock value
- **Expenses & Profitability** — net profit, margin %, biggest cost category
- **Action List** — numbered recommendations ranked by urgency

---

## Extending the Project

The modular structure makes it easy to add features:

| Want to add... | Edit this file |
|---|---|
| New page/module | `js/modules.js` + new page in `index.html` |
| New ML model | `js/ml.js` |
| New export format | `js/exports.js` |
| Style changes | `css/main.css` |
| New data fields | `js/store.js` (update `defaultData()`) |

---

## Tech Stack

- **Vanilla HTML/CSS/JS** — no frameworks, no build step
- **SheetJS (xlsx)** — Excel export
- **Tabler Icons** — icon set (CDN)
- **IBM Plex Mono** — font (CDN)
- **localStorage** — persistence layer

---

## Roadmap (Next Features)

- [ ] Receipt printer view per transaction
- [ ] Daily/weekly sales chart (Chart.js)
- [ ] PIN lock / cashier vs owner roles
- [ ] Customer purchase history
- [ ] WhatsApp reminder template generator
- [ ] Mpesa transaction code logging
- [ ] SQLite backend (via sql.js) for larger data

---

Built with Claude · Dukani Shop Manager v3.0

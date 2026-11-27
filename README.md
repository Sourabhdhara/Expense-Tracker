# Apex Spend — Smart Financial Ledger (Expense Tracker)

![HTML5](https://img.shields.io/badge/HTML5-Semantic%20Markup-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Grid%20%26%20Flexbox-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B%20Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Offline Ready](https://img.shields.io/badge/Offline-100%25%20Client--Side-10B981?style=flat-square)

**Apex Spend** is a responsive, zero-dependency, offline-first personal finance and expense tracking web application built with **HTML5**, **CSS3**, and **Vanilla JavaScript (ES6+)**. Designed for fast everyday bookkeeping without external CDNs, frameworks, or backend servers, it delivers real-time balance & savings analytics, category-wise spending breakdowns, multi-criteria filtering, `localStorage` persistence, and one-click CSV exports directly in the browser.

---

## Table of Contents

- [Features](#features)
- [Tech Stack & Offline Design](#tech-stack--offline-design)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Application Architecture & Concepts Used](#application-architecture--concepts-used)
  - [1. HTML5 Structure & Accessibility](#1-html5-structure--accessibility)
  - [2. CSS3 Design System & Responsive Layout](#2-css3-design-system--responsive-layout)
  - [3. JavaScript State, Metrics & DOM Logic](#3-javascript-state-metrics--dom-logic)
- [Data Model & LocalStorage Schema](#data-model--localstorage-schema)
- [Core Module & Function Reference](#core-module--function-reference)
- [Financial Calculations & Metrics](#financial-calculations--metrics)
- [Security & Validation](#security--validation)
- [CSV Export Format](#csv-export-format)
- [Future Enhancements](#future-enhancements)
- [Author](#author)

---

## Features

- **Real-Time KPI Overview**
  - **Net Balance** card with dynamic **Savings Rate (%)** badge (`Savings: X%`).
  - **Total Income** and **Total Expenses** summary cards with live transaction counts.
- **Add Income & Expense Transactions**
  - Segmented toggle switch (`− Expense` / `+ Income`) styled with pure CSS.
  - Supports description, decimal-precision amount (`min="0.01"`, `step="0.01"`), category selection, and date picker (defaults to today).
  - Pre-seeded with realistic demo transactions on first launch when storage is empty.
- **Dynamic Expense Breakdown**
  - Aggregates spending per category, sorts categories from highest to lowest spend, and renders animated colour-coded percentage bars.
- **Live Search, Filtering & Sorting**
  - Real-time search across transaction titles and categories.
  - Quick entry-type tabs (**All**, **Income**, **Expense**).
  - Category dropdown filter across 9 categories (`Food & Dining`, `College & Studies`, `Transportation`, `Rent & Housing`, `Utilities & Bills`, `Entertainment`, `Shopping`, `Salary / Allowance`, `Other`).
  - Four sorting modes: **Newest First**, **Oldest First**, **Highest Amount**, and **Lowest Amount**.
  - One-click **Reset Filters** and live filtered record count badge.
- **Multi-Currency Support**
  - Instant switching between **₹ INR**, **$ USD**, **€ EUR**, **£ GBP**, and **¥ JPY**, persisted across browser sessions.
- **Safe Deletion & Confirmation Modal**
  - Single-click deletion on individual rows via event delegation.
  - **Clear All** confirmation modal overlay with `backdrop-filter: blur(2px)` to prevent accidental data loss.
- **Offline CSV Export & Toast Feedback**
  - Exports all stored records to a timestamped CSV file (`Apex_Spend_Export_YYYY-MM-DD.csv`) completely client-side.
  - Non-blocking slide-in toast notifications (`info`, `success`, `danger`) for every user action.

---

## Tech Stack & Offline Design

| Layer | Technology / Approach | Purpose |
| :--- | :--- | :--- |
| **Markup** | HTML5 | Semantic landmarks (`<header>`, `<main>`, `<section>`), accessible forms, inline `<svg>` wallet logo |
| **Styling** | CSS3 | `:root` design tokens, CSS Grid, Flexbox, media queries, transitions, backdrop blur |
| **Logic** | JavaScript (ES6+) | State management, array pipelines, DOM manipulation, event delegation |
| **Persistence** | Web Storage API (`localStorage`) | Persistent storage for transactions and currency selection |
| **Icons & Fonts** | Inline SVG + Unicode Glyphs + System Font Stack | Zero external network/CDN requests — works 100% offline |

---

## Project Structure

```text
Expense Tracker/
├── index.html                                  # Semantic HTML5 markup, KPI cards, form, ledger & modal
├── style.css                                   # CSS custom properties, layout grids & responsive styling
├── script.js                                   # State management, calculations, DOM updates & CSV export
├── Expense_Tracker_Lab_Project_File.docx       # Software Engineering project documentation (lab file)
└── README.md                                   # Project documentation
```

---

## Getting Started

Because Apex Spend has **zero build steps and zero external dependencies**, you can run it in seconds:

### Option 1: Open Directly in Browser
1. Clone or download this repository.
2. Double-click `index.html` (or open it with Chrome, Edge, Firefox, or Safari).

### Option 2: Run via a Local Static Server (Recommended)
Using a local server ensures consistent `localStorage` origin behaviour across browsers:

```bash
# Using Python 3
python -m http.server 8000

# Or using Node.js
npx serve .
```

Then visit `http://localhost:8000` in your browser.

---

## Application Architecture & Concepts Used

### 1. HTML5 Structure & Accessibility
- **Document & Encoding:** Uses `<!DOCTYPE html>`, `charset="UTF-8"` (for multi-currency symbols), and a responsive `viewport` meta tag.
- **Semantic Landmarks:** Organizes content cleanly into `<header class="app-header">`, `<main class="main-wrapper">`, and `<section class="kpi-grid">`.
- **Accessible Forms:** Pairs every input (`#trans-title`, `#trans-amount`, `#trans-category`, `#trans-date`) with explicit `<label for="...">` attributes and HTML5 validation attributes (`required`, `min="0.01"`, `step="0.01"`).
- **Custom `data-*` Attributes:** Binds metadata cleanly to DOM elements via `data-type-filter` on filter buttons and `data-id` on generated delete buttons.
- **Inline SVG:** Renders the brand wallet icon directly with `<svg>` `<path>` commands for sharp scaling at any resolution.

### 2. CSS3 Design System & Responsive Layout
- **Design Tokens (`:root`):** Centralises brand colours (`--primary: #4f46e5`, `--emerald: #10b981`, `--rose: #ef4444`), border radii (`--radius-sm/md/lg`), layered shadows, and `--font-stack`.
- **Box Model Reset:** Applies `* { margin: 0; padding: 0; box-sizing: border-box; }` globally for predictable sizing.
- **CSS Grid & Flexbox:**
  - `.kpi-grid` uses `grid-template-columns: repeat(auto-fit, minmax(240px, 1fr))` for fluid wrapping.
  - `.workspace-grid` splits the dashboard into a `4.5fr` sidebar and `7.5fr` ledger column.
  - Flexbox handles alignment in `.app-header`, `.tx-item`, `.breakdown-info`, `.form-row`, and `.modal-actions`.
- **Pure-CSS Segmented Radio Control:** Uses `.segment-option input:checked + .expense-btn` (adjacent sibling combinator) to toggle active tab styles without JavaScript class juggling.
- **Responsive Breakpoints:**
  - `@media (max-width: 900px)` stacks `.workspace-grid` into a single column (`1fr`).
  - `@media (max-width: 600px)` stacks `.search-row` vertically.
- **Visual Polish:** Sticky header (`position: sticky; top: 0; z-index: 30;`), `135deg` gradients on `.balance-card` and `.brand-icon`, `0.5s ease` width transitions on `.breakdown-fill`, `text-overflow: ellipsis` on long titles, and `backdrop-filter: blur(2px)` on `.modal-overlay`.

### 3. JavaScript State, Metrics & DOM Logic
- **Centralised State:** Maintains `transactions`, `currentCurrency`, `filterType`, `searchTerm`, `filterCategory`, and `sortBy` in memory, synchronized with `localStorage`.
- **Higher-Order Array Methods:**
  - `forEach()` computes income/expense sums, record counts, and category expense totals.
  - `filter()` applies type, category, and case-insensitive search filters non-destructively.
  - `sort()` orders ledger items by timestamp or numeric value, and ranks categories by spend.
  - `map()` formats transaction rows for CSV export.
- **Event Delegation:** A single click listener on `#transactions-list` uses `e.target.closest('.delete-trans-btn')` to handle deletion of dynamically rendered items efficiently.
- **Frame-Synced Toast Animations:** `showToast()` uses `requestAnimationFrame()` before applying `.show` and `setTimeout()` to auto-dismiss toasts after `2400 ms`.

---

## Data Model & LocalStorage Schema

### Storage Keys
| Key | Format | Description |
| :--- | :--- | :--- |
| `apex_spend_offline_data` | JSON Array | Persisted array of transaction objects |
| `apex_spend_offline_curr` | String | Selected currency symbol (`₹`, `$`, `€`, `£`, `¥`) |

### Transaction Object Schema
```json
{
  "id": "tx_1732645000000a1b2",
  "title": "Semester Study Material & Books",
  "amount": 3200,
  "category": "College & Studies",
  "date": "2026-11-26",
  "type": "expense"
}
```

On first launch (when `transactions.length === 0`), `DOMContentLoaded` automatically seeds three sample records (`Monthly Allowance / Salary`, `Semester Study Material & Books`, and `Mess & Food Expenses`) so the dashboard displays realistic metrics immediately.

---

## Core Module & Function Reference

| Function / Handler | Responsibility |
| :--- | :--- |
| `loadTransactions()` | Safely loads transactions and saved currency from `localStorage` inside `try...catch`. |
| `saveTransactions()` | Serializes `transactions` and `currentCurrency` back to `localStorage`. |
| `updateMetrics()` | Calculates `incomeSum`, `expenseSum`, `netBalance`, `savingsRate`, and category map. |
| `renderCategoryBreakdown()` | Sorts expense categories descending and renders animated coloured progress bars. |
| `renderTransactions()` | Chains type, category, and search filters; applies sorting; updates `#filtered-count-badge` and DOM list. |
| `formatCurrency(amount)` | Formats numbers to 2 decimal places prefixed with `currentCurrency`. |
| `formatDisplayDate(dateStr)` | Converts `YYYY-MM-DD` strings into localized readable dates (e.g., `Nov 26, 2026`). |
| `escapeHTML(str)` | Sanitizes user-supplied strings via `textContent` before `innerHTML` insertion. |
| `showToast(message, type)` | Displays animated toast banners (`info`, `success`, `danger`). |

---

## Financial Calculations & Metrics

| Metric | Formula |
| :--- | :--- |
| **Net Balance** | `Total Income - Total Expenses` (prefixed with `-` when negative) |
| **Savings Rate** | `Math.round(((Total Income - Total Expenses) / Total Income) * 100)%`, or `0%` when Total Income is `0` |
| **Category Share** | `((Category Expense / Total Expenses) * 100).toFixed(1)%` |

---

## Security & Validation

- **Input Validation:** Form submission calls `e.preventDefault()`, trims whitespace from the description, parses amount with `parseFloat()`, and rejects empty strings, `NaN`, or amounts `<= 0` with an error toast.
- **XSS Prevention:** All dynamic transaction titles and category names are escaped through `escapeHTML()` (`p.textContent = str; return p.innerHTML;`) before being interpolated into template literals, preventing injected HTML/script execution.
- **Storage Resilience:** `loadTransactions()` wraps `localStorage.getItem` and `JSON.parse` in a `try...catch` block so restricted or corrupted browser storage falls back gracefully to an empty array.

---

## CSV Export Format

Clicking **Export CSV** triggers an offline download named `Apex_Spend_Export_YYYY-MM-DD.csv` with properly quote-escaped values:

```csv
Date,Title,Category,Type,Amount
"2026-11-26","Monthly Allowance / Salary","Salary / Allowance","income",25000
"2026-11-26","Semester Study Material & Books","College & Studies","expense",3200
"2026-11-26","Mess & Food Expenses","Food & Dining","expense",1850.5
```

---

## Future Enhancements

- Edit existing transactions inline directly from the activity ledger.
- Monthly budget targets with visual overspend warnings.
- Interactive `<canvas>` / SVG charts for monthly income vs. expense trends.
- JSON backup import/restore alongside CSV export.
- Dark mode toggle using CSS custom properties.

---

## Author

**Sourabh Dhara**  
B.Tech. Computer Science & Engineering (IoT)  
Global Institute of Technology, Jaipur

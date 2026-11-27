<div align="center">

# Apex Spend

### A clean, private, and completely offline expense tracker

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Offline First](https://img.shields.io/badge/Offline-First-22c55e?style=for-the-badge)](#)

**Apex Spend** turns everyday transactions into a clear financial overview—no account, backend, or internet connection required.

</div>

---

## Why Apex Spend?

Managing money should be quick and distraction-free. Apex Spend is a responsive personal finance dashboard built with vanilla web technologies that keeps all data in your browser.

- No sign-up or external APIs
- No build tools or package installation
- Works directly in the browser
- Saves transactions and currency locally
- Runs on desktop, tablet, and mobile

## Highlights

| Feature | Description |
| --- | --- |
| **Live dashboard** | Instantly view net balance, income, expenses, savings rate, and transaction counts |
| **Flexible ledger** | Add income or expense records with title, amount, category, and date |
| **Smart filtering** | Search transactions, filter by type or category, and sort by date or amount |
| **Category insights** | See animated spending breakdowns ranked from highest to lowest |
| **Multiple currencies** | Switch between INR, USD, EUR, GBP, and JPY |
| **Local-first storage** | Transactions and preferences persist with `localStorage` |
| **CSV export** | Download the complete ledger as a timestamped CSV file |
| **Safe data controls** | Individual deletion, confirmation for clearing all data, and toast feedback |

## Dashboard Overview

The interface is organized around three practical areas:

1. **Financial summary** — net balance, income, expenses, and savings rate
2. **Transaction entry** — fast income and expense recording
3. **Ledger and analytics** — search, filtering, sorting, category breakdown, and deletion

## Getting Started

### Run locally

Apex Spend has no dependencies or build step.

```bash
git clone https://github.com/Sourabhdhara/Expense-Tracker.git
cd Expense-Tracker
python -m http.server 8000
```

Open `http://localhost:8000` in your browser.

You can also open `index.html` directly, although a local server is recommended for consistent browser behavior.

## Project Structure

```text
Expense-Tracker/
├── index.html    # Application markup and accessible form controls
├── style.css     # Responsive layout, theme, and visual components
├── script.js     # State, calculations, filtering, storage, and CSV export
└── README.md     # Project documentation
```

## How It Works

### Data storage

Transactions and the selected currency are stored locally in the browser:

| Storage key | Purpose |
| --- | --- |
| `apex_spend_offline_data` | Saved transaction array |
| `apex_spend_offline_curr` | Selected currency symbol |

### Transaction format

```json
{
  "id": "tx_1732645000000a1b2",
  "title": "Semester Study Material",
  "amount": 3200,
  "category": "College & Studies",
  "date": "2026-11-26",
  "type": "expense"
}
```

### Calculations

```text
Net Balance = Total Income - Total Expenses
Savings Rate = ((Income - Expenses) / Income) × 100
Category Share = (Category Expenses / Total Expenses) × 100
```

## CSV Export

The **Export CSV** action creates a local file in this format:

```csv
Date,Title,Category,Type,Amount
2026-11-26,"Semester Study Material","College & Studies","expense",3200
2026-11-26,"Monthly Allowance","Salary / Allowance","income",25000
```

The file name includes the export date, for example: `Apex_Spend_Export_2026-11-26.csv`

## Privacy

Apex Spend does not send financial data to a server. Transaction records remain in the browser's local storage and should be exported before clearing browser data or switching devices.

## Technology

- **HTML5** — semantic structure and native form validation
- **CSS3** — responsive Grid and Flexbox layouts
- **Vanilla JavaScript** — state management and DOM rendering
- **Local Storage API** — persistent browser data
- **SVG and system fonts** — zero external UI dependencies

## Potential Improvements

- [ ] Edit existing transactions
- [ ] Monthly budgets and overspending alerts
- [ ] Income versus expense trend charts
- [ ] Import and restore JSON backups
- [ ] Light and dark themes
- [ ] Optional cloud synchronization

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a pull request

Please keep contributions framework-free and compatible with the project's static, offline-first design.

---

<div align="center">

Built with care by **Sourabh Dhara**

[![GitHub](https://img.shields.io/badge/GitHub-Sourabhdhara-181717?style=for-the-badge&logo=github)](https://github.com/Sourabhdhara)

</div>

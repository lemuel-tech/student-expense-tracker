# CampusLedger — Student Expense Tracker

A clean, responsive, single-file expense tracker built for university students to track allowances, campus spending, and monthly budgets.

## Features

- **Multi-Currency Support**: Defaults to **GHS (₵)** with instant switching to USD (`$`), GBP (`£`), EUR (`€`), and NGN (`₦`).
- **Campus-Tailored Categories**: Food & Canteen, Transport, Hostel & Utilities, Books & Printing, Data & Airtime, Fees & Dues, Health & Personal, Social & Hangouts, plus student income categories (Allowance, Scholarship/Stipend, Part-time/Gig, Refund).
- **Quick-Add Presets**: One-tap logging for everyday student purchases (Campus Lunch, Trotro/Shuttle, Handout Printing, Data Bundle, Snacks & Water, Laundry/Soap).
- **Monthly & Category Budgets**: Overall monthly budget bar with remaining days and safe daily spend, plus per-category caps with live status indicators (`On Track`, `Near Limit`, `Over Budget`).
- **Transactions Management**: Search, filter by type/category/month, sort by date or amount, inline edit/delete with undo toast, and **CSV export**.
- **Analytics & Smart Tips**: Spending breakdown donut chart, 6-month income vs. spending bar chart, day-of-week spending chart, and projected month-end insights.
- **Privacy First**: All data stays locally in your browser via `localStorage` — no account or backend required.
- **Responsive & Theme-Aware**: Adapts cleanly to mobile and desktop screens, with automatic light/dark mode support.

## Getting Started

Just open `index.html` in any modern web browser:

```bash
git clone https://github.com/lemuel-tech/student-expense-tracker.git
cd student-expense-tracker
open index.html # or double-click index.html
```

Or deploy it for free with **GitHub Pages** (`Settings → Pages → Deploy from branch: main`).

## License

MIT

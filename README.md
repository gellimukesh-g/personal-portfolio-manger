# personal-portfolio-manger
# PortfolioFlow — Personal Portfolio Manager

PortfolioFlow is a browser-based personal investment portfolio manager built as a single HTML application. It provides a dashboard for tracking portfolios, recording transactions, reviewing performance, and managing investment-related alerts.

## Features

- **Portfolio dashboard:** View portfolio summaries, holdings, valuation, and performance.
- **Multiple portfolios:** Create and switch between investment portfolios.
- **Transaction ledger:** Record BUY, SELL, DIVIDEND, DEPOSIT, and WITHDRAWAL transactions.
- **Ledger validation:** Prevent invalid transactions such as selling more units than are available.
- **Portfolio analytics:** Review asset allocation, sector exposure, and portfolio performance.
- **Watchlist:** Track assets and their target prices.
- **Price alerts:** Create price conditions and review triggered notifications.
- **Market price editing:** Update displayed prices and recalculate portfolio values.
- **CSV export:** Export a portfolio holdings summary and transaction ledger.
- **Sync-code portability:** Export and import portfolio data using a `PF1-...` sync code.
- **Role modes:** Investor mode, read-only Family Reviewer mode, and Guest Demo mode.
- **Interface options:** Responsive layout, light/dark theme, and INR/USD display toggle.

## Technologies Used

- HTML5
- CSS3
- JavaScript (vanilla)
- [Tailwind CSS](https://tailwindcss.com/) via CDN
- [Chart.js](https://www.chartjs.org/) for charts
- [Lucide](https://lucide.dev/) icons
- Browser Local Storage for local persistence

## Getting Started

This project is a single-file web application. No build step or package installation is required.

1. Download or clone this repository.
2. Open `portfolioflow_personal_portfolio_manager.html` in a modern web browser.
3. Choose Investor, Family Reviewer, or Guest Demo mode.
4. Start adding portfolios and transactions.

For the best experience, use a recent version of Chrome, Edge, Firefox, or Safari with an internet connection so the CDN-hosted libraries and Google Font can load.

## Project Structure

```text
.
├── portfolioflow_personal_portfolio_manager.html
└── README.md
```

## Data and Sync Notes

- Portfolio data is stored locally in the browser; it is not automatically uploaded to a remote database.
- The sync-code feature creates a portable text code that can be copied and imported on another device or browser.
- Keep exported sync codes private because they contain portfolio data.
- Clearing browser storage or site data may remove locally saved application data. Export a sync code periodically if you need a backup.
- Market-price refresh in this app is a simulated/manual update workflow; do not treat displayed prices as verified live market quotes.

## Important Disclaimer

PortfolioFlow is an educational and personal tracking tool. It is not a broker, trading platform, or source of guaranteed real-time market data. Calculations and sample data are provided for informational use only. Verify financial information independently before making investment decisions.
license.


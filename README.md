<p align="center"><img src="assets/banner.svg" alt="Hotel Kusum Palace POS" width="100%"/></p>

A point-of-sale (POS) system built for **Hotel Kusum Palace** to run day-to-day restaurant operations from a single, fast interface — billing at the counter, kitchen order tickets (KOT), customer credit (khata), stock, staff salaries and reporting.

## Features

- **Billing** — Table-wise and counter billing with quick item search, quantity editing and bill settlement.
- **KOT with delta printing** — Kitchen order tickets print only the newly added/changed items (delta) when an order is updated, so the kitchen never re-prepares items already sent.
- **Kitchen display** — Live kitchen view of pending KOTs with item status tracking.
- **Veg / Non-Veg menu** — Menu items clearly marked and filterable as vegetarian or non-vegetarian, organised by category.
- **GST invoicing** — GST-compliant bills with configurable tax rates and tax breakup on the printed invoice.
- **Khata (customer credit)** — Maintain running credit accounts for regular customers, record payments and track outstanding balances.
- **Stock management** — Track inventory levels, record stock in/out and get visibility of low-stock items.
- **Staff salary automation** — Automated staff salary calculation with attendance/advance adjustments and payout records.
- **Role-based access with PIN** — Separate roles (e.g. admin, cashier, kitchen) protected by PIN login, so each staff member sees only what they need.
- **Thermal printing** — Optimised layouts for thermal receipt/KOT printers (80 mm) for bills and kitchen tickets.
- **Reports** — Daily and periodic sales reports exportable as **CSV** and printable in **A4** format.
- **Auto sync** — Data syncs automatically when connectivity is available, keeping devices up to date.

## Screenshots

A look at the Hotel Kusum Palace POS in daily use — from PIN login and table billing to the kitchen, stock, staff salary, reports and shift close.

<table><tr><td align="center" width="50%"><img src="assets/screenshots/splash.jpg" alt="Splash" width="100%"/><br/><b>Splash</b></td><td align="center" width="50%"><img src="assets/screenshots/pin-login.jpg" alt="PIN Login" width="100%"/><br/><b>PIN Login</b></td></tr><tr><td align="center"><img src="assets/screenshots/billing-tables.jpg" alt="Billing Tables" width="100%"/><br/><b>Billing Tables</b></td><td align="center"><img src="assets/screenshots/kitchen.jpg" alt="Kitchen" width="100%"/><br/><b>Kitchen</b></td></tr><tr><td align="center"><img src="assets/screenshots/service.jpg" alt="Service" width="100%"/><br/><b>Service</b></td><td align="center"><img src="assets/screenshots/tasks.jpg" alt="Tasks" width="100%"/><br/><b>Tasks</b></td></tr><tr><td align="center"><img src="assets/screenshots/dashboard.jpg" alt="Dashboard" width="100%"/><br/><b>Dashboard</b></td><td align="center"><img src="assets/screenshots/stock.jpg" alt="Stock" width="100%"/><br/><b>Stock</b></td></tr><tr><td align="center"><img src="assets/screenshots/bills.jpg" alt="Bills" width="100%"/><br/><b>Bills</b></td><td align="center"><img src="assets/screenshots/customers.jpg" alt="Customers" width="100%"/><br/><b>Customers</b></td></tr><tr><td align="center"><img src="assets/screenshots/staff-salary.jpg" alt="Staff Salary" width="100%"/><br/><b>Staff Salary</b></td><td align="center"><img src="assets/screenshots/reports.jpg" alt="Reports" width="100%"/><br/><b>Reports</b></td></tr><tr><td align="center"><img src="assets/screenshots/shift-close.jpg" alt="Shift Close" width="100%"/><br/><b>Shift Close</b></td><td align="center"><img src="assets/screenshots/devices.jpg" alt="Devices" width="100%"/><br/><b>Devices</b></td></tr></table>

## Tech Stack

- **Frontend:** HTML, CSS and JavaScript (single-page application in `index.html`)
- **Storage & Sync:** Browser storage with automatic cloud sync
- **Printing:** Browser print layouts tuned for thermal (80 mm) and A4 printers
- **Exports:** CSV report generation

## Getting Started

### Prerequisites

- A modern web browser (Chrome recommended for thermal printing)
- A thermal receipt printer (optional, for bill/KOT printing)

### Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/ccnikam/kusum-palace-pos.git
   cd kusum-palace-pos
   ```

2. Open `index.html` in your browser, or serve the folder with any static file server:

   ```bash
   npx serve .
   ```

3. Log in with your role PIN, configure the menu, GST rates and printer settings, and start billing.

## Development Activity

This project is actively maintained with daily public contributions. Development progress is shared openly through regular commits, issues and pull requests, covering new features, refinements, bug fixes and documentation updates. This consistent activity keeps the POS reliable, up to date and continuously improving for day-to-day restaurant operations.

## Project Structure

```
kusum-palace-pos/
├── index.html   # POS application (billing, KOT, kitchen, khata, stock, salary, reports)
└── README.md    # Project documentation
```

## License

Private project for Hotel Kusum Palace. All rights reserved.

# Num Food Waste Tracker

A free food waste tracker for restaurants, cafes and hotel kitchens, built by **Num Kunwar** as part of the Num software studio.

**Live demo:** https://num.com.np/food-waste-tracker/

Food waste is money in the bin. This app makes it visible: staff log what they throw away, and the dashboard shows what it costs, why it happens, and what to fix first.

## Features

- **Quick waste logging:** item, quantity, reason, shift and an optional note, with the cost shown live
- **Dashboard (7 or 30 days):** total waste cost, change vs the previous period, weight wasted and the monthly target used
- **Charts:** daily waste cost with an average line, waste by cause, top wasted items and waste by shift
- **Automatic insights and tips:** biggest cause with a practical fix, most wasted item, worst day of the week, trend, and the yearly cost with savings from a 20% cut
- **Monthly waste target** with a progress bar (green, amber or red)
- **Items:** ingredients and dishes with a unit (kg, litre, portion, item) and cost per unit
- **Waste log:** filter by period and reason, delete entries
- **CSV export** for deeper analysis in Excel, Google Sheets, Python or Power BI
- **Backup and restore** (JSON), demo data, and "Start fresh"
- **Private:** all data stays in your browser (localStorage); nothing is sent to a server
- Works on desktop and mobile

## How to use

1. Download or clone this repository.
2. Open `index.html` in any modern browser. No installation needed.
3. Explore the demo kitchen, then go to **Settings → Delete all data & start fresh**.
4. Add your items with their cost, then log waste at the end of each shift.

## Built with

- HTML, CSS and plain JavaScript (no frameworks, no dependencies)
- Hand-built SVG charts and a rule-based insights engine

## Ideas for next versions

- Shared kitchen accounts with cloud sync
- Photo of waste for each entry
- Weekly email report for managers
- Nepali (Devanagari) language option

## Licence

MIT — free to use and change. See `LICENSE`.

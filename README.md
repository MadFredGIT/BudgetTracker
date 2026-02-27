# Budget Tracker

A lightweight, responsive web app to track daily spending — no server, no installation required.

## Features

- **Quick spend buttons** — record 5 €, 10 €, 20 €, 50 €, or 100 € with one tap
- **Custom amounts** — enter any value manually
- **Bar chart** — visualizes spending over the last 7 days
- **Daily target** — set a target value displayed as a line in the chart
- **Average line** — shows your 7-day daily average in the chart
- **Stats** — today's total, 7-day average, and 7-day grand total at a glance
- **Day History** — browse and edit entries for any of the last 7 days
- **Edit & delete** — modify or remove individual entries inline
- **Offline-capable** — all data is stored in the browser via `localStorage`
- **Responsive** — works on mobile, tablet, and desktop

## Usage

Just open `index.html` in any modern browser. No build step, no dependencies to install.

```
open index.html
```

## Technology

| What | How |
|------|-----|
| UI & Logic | Vanilla HTML / CSS / JavaScript |
| Chart | [Chart.js 4.4](https://www.chartjs.org/) via CDN |
| Storage | Browser `localStorage` |

## Data Format

Data is saved in `localStorage` under the key `budgettracker_v1`:

```json
{
  "2026-02-27": {
    "entries": [
      { "amount": 10, "time": "08:30" },
      { "amount": 4.50, "time": "12:15" }
    ]
  },
  "_target": 30
}
```

## Screenshot

> Open `index.html` in your browser to see the app in action.

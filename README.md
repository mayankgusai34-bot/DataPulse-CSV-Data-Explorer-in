# DataPulse — In-Browser CSV Data Explorer

A lightweight, zero-backend web app for instant CSV profiling, descriptive statistics, and interactive charting directly in the browser.

🔗 **[Live Demo](https://mayankgusai34-bot.github.io/datapulse-csv-explorer/)** *


## Why I Built This
Analysts and small teams often need a fast sanity check on a raw CSV file—row counts, missing values, distributions, and quick charts—without spinning up a Python environment or uploading sensitive spreadsheets to third-party servers. DataPulse handles parsing, profiling, and visualization 100% locally on the client side.

## Key Features
* **Client-Side CSV Parsing:** Handles local `.csv` uploads (including quoted fields and embedded commas) with zero server calls—your data never leaves the browser.
* **Built-In Sample Datasets:** One-click sample datasets let recruiters and visitors test the dashboard immediately without hunting for a file.
* **Automated Data Profiling:** Computes total rows, column counts, missing-cell percentage, numeric column detection, and per-column descriptive stats (Min, Max, Mean, Median).
* **Interactive Chart Builder:** Generates dynamic Bar, Line, and Doughnut charts via Chart.js with Sum and Average aggregations.
* **Searchable Table & Export:** Filter rows in real time, spot `"Missing"` value badges at a glance, and download the generated summary statistics as a clean `.csv` file.
* **Responsive Dark/Light Theme:** Adapts cleanly across desktop and mobile screens.

## Tech Stack
* **Frontend:** Semantic HTML5, Modern CSS3 (CSS Variables, Flexbox, Grid)
* **Logic:** Vanilla JavaScript (ES6+)
* **Visualization:** Chart.js (via CDN)
* **Deployment:** GitHub Pages

## Project Structure
```text
datapulse-csv-explorer/
├── index.html       # Complete single-file web application
├── screenshot.png   # Preview image for this README
└── README.md        # Project documentation
```

## Run Locally
No build tools or package installations are required.

1. Clone the repository:
   ```bash
   git clone [https://github.com/mayankgusai34-bot/datapulse-csv-explorer.git](https://github.com/mayankgusai34-bot/datapulse-csv-explorer.git)
   ```
2. Open `index.html` directly in any modern web browser (or launch with VS Code Live Server).

## Known Limitations & Roadmap
* **Memory ceiling:** Because all parsing runs in browser memory, very large CSV files (above ~50 MB) may slow down rendering.
* **Planned upgrades:** Add Pearson correlation heatmaps for numeric columns, outlier flagging (IQR method), and PNG chart downloads.

## Author
**[mayank gusai]** — | [GitHub](https://github.com/mayankgusai34-bot)

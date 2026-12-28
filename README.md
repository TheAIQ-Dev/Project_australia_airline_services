# Australia Airline Services Research Dashboard

Developed by Ali Imran

An interactive, fully responsive research dashboard built with plain HTML, CSS and JavaScript. It explores the Australia airline services dataset through summary KPI cards and interactive visualizations covering flight routes, passenger demand, airline performance, pricing, and service quality.

## Files

| File | Purpose |
| --- | --- |
| `australia_airline_services_dashboard.html` | The complete dashboard. Data, styles, background and scripts are all inside this one file. |
| `australia_airline_services_dataset.csv` | Source dataset (already embedded in the HTML; not needed to run it). |

## How to use

1. Open `australia_airline_services_dashboard.html` in any modern browser (Chrome, Edge, Firefox, Safari), on desktop or mobile.
2. Stay online on first load: the page fetches Chart.js 4.4.1 from the cdnjs CDN.
3. Hover (or tap) any chart element for exact values. Click a legend entry to hide or show that series.

No build step, server or installation is required. To host it, upload the single HTML file to any static host (GitHub Pages, Cloudflare Pages, Netlify, etc.).

## What is on the dashboard

**Summary cards:** total flights/records, passengers/bookings, total revenue, average fare, average load factor/occupancy, on-time performance rate, cancellation/delay rate, average rating, top airline. *(Update to match your final KPI cards.)*

**Trends over time**

* Monthly revenue, volume, and average fare (bar + line combo)
* Activity by day of week (bar + line combo)
* Seasonal or quarterly demand trends (area + line combo)
* Monthly share by airline or cabin class (stacked area)

**Composition**

* Market share by airline, by route/state (doughnuts)
* Cabin class / booking channel / travel purpose distribution (doughnut / pie)
* Departure / arrival airport popularity (horizontal bars)
* Route performance by origin and destination (stacked bars)
* Passenger / customer segment economics (bar + line combo)

**Relationships**

* Ticket price vs distance / flight duration, coloured by airline or class (scatter)
* Delay duration vs customer satisfaction / rating (scatter)
* Airline performance profile (radar, each metric scaled so the best airline = 100)
* On-time rate and average rating by airline (bar + line combo)

Every chart has a legend.

## Dataset fields

`australia_airline_services_dataset.csv` *(Note: The attached CSV file was empty/unreadable in the prompt—paste your exact column headers here once finalized.)*

## Notes

* **Self-contained:** Only the fields the dashboard uses are embedded inside the HTML file.
* **Formatting:** Dates are stored as ISO text (`YYYY-MM-DD`) and sorted ascending.
* **Metrics:** Update this section with any specific aggregation or grouping definitions used in your dashboard (e.g., how delays, cancellations, or net revenue are calculated).

## Updating the data

The dataset is stored as a JSON array of arrays in the `D` constant near the top of the `<script>` block, in the column order given by the `H` list. To use a different CSV with the same columns, regenerate that array and replace it. Short keys are used per record to keep the HTML file lightweight.

## Tech

* HTML5, CSS3 (grid, flexbox, media queries, light and dark mode), vanilla JavaScript
* [Chart.js](https://www.chartjs.org/) 4.4.1 via cdnjs
* Background: inline SVG illustration with a semi-transparent overlay

## License and credits

© 2026 Fifth Insights. Public access is granted for viewing and informational purposes only.
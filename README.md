# Renusagar MIS Dashboard

Interactive analytics dashboard for exploring thermal power plant coal MIS efficiency metrics (turbine-generator heat rate, boiler efficiency, seasonal trends, and spare-boiler comparisons).

**Live Demo:** https://renusagar-mis-dashboard.vercel.app

## Features

- **Overview & Efficiency Ranking:** Compares 3-year average Plant Heat Rate, Turbine Heat Rate, and Boiler Efficiency across 10 TG–Boiler combinations (`TG#1`–`TG#10`), plus monthly Plant HR vs. ambient temperature trends.
- **Seasonal Analysis:** Breaks down seasonal heat-rate variations (Winter, Spring, Summer, Monsoon) across the fleet and per TG–Boiler pairing.
- **Spare & Cross-Boiler Analysis:** Compares 17 spare-boiler (`Blr#Spr`) events against designated-boiler baselines and estimates all 100 TG × Boiler cross-pairings using `Plant HR = Turbine HR / (Boiler Efficiency / 100)`.
- **Offline ML Findings View:** Displays precomputed feature-importance and 5-fold cross-validation model comparison summaries from offline analysis.
- **Client-Side Excel Upload:** Accepts monthly `.xlsx`/`.xls` MIS workbooks in the browser to recompute efficiency rankings and seasonal tables.

## Tech Stack

- React 19 + Vite
- Recharts (bar charts, dual-axis line charts)
- SheetJS (`xlsx`) for client-side workbook parsing

## Run Locally

```bash
npm install
npm run dev
```

Build for production:

```bash
npm run build
npm run preview
```

## License

MIT — see [LICENSE](LICENSE).

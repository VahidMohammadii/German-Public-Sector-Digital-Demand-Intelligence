# German Public-Sector Digital Demand Intelligence

**A market-intelligence project that turns 1.3 million public procurement notices into decision support for consulting and business-development firms.**

> **Status: work in progress.** The TED dataset is loaded and a two-page Power BI report is live. Further analyses and reproducible code are being added step by step (see [Planned extensions](#planned-extensions)). Details: [implementation status](docs/implementation-status.md).

## The problem

Consultancies must decide where to focus their business development. Public-sector demand in Germany is published as hundreds of thousands of individual notices, which makes it hard to see which sectors are growing, which buyers procure repeatedly, and how large a segment is.

## The approach

The project retrieves German procurement notices from TED (2016-10-28 to 2026-10-29) through the public API, stores them in a relational MySQL model, and exposes them in an interactive Power BI report. Notices are classified by CPV category, notice type, and contract nature, so demand can be explored by category, time period, and contract type.

`TED API → Python → MySQL → Power BI Desktop`

## Business questions answered so far

- How does published notice volume develop over time (annual and monthly)?
- Which CPV categories have the most notices?
- How are notices distributed by notice type and by contract nature (services, supplies, works)?

## Planned extensions

The project is under active development. The following parts will be added and documented here as they are completed:

- Sector segmentation: mapping CPV categories to business-friendly industries, with growth and decline trends per sector
- Buyer analysis: recurring buyers and their procurement patterns
- Contract-value analysis for market-size estimates (current figures are notice counts only)
- DÖE as a second source for below-threshold notices
- Sanitized, reproducible ingestion code with setup instructions

## Intended users

Managing directors and business-development leads at consulting firms who need a data-driven basis for choosing focus sectors and target buyers.

## Current results

- **TED scope:** German buyers; publication dates from **2016-10-28 through 2026-10-29** (inclusive).
- **Loaded dataset:** **1,316,938 distinct notices** in the local MySQL database.
- **Dashboard:** Two Power BI pages with a distinct-notice KPI, annual and monthly publication trends, the top 10 CPV categories, TED notice types with readable labels, and notice counts by contract nature.
- **Contract nature:** A MySQL view normalizes lot-level JSON values into distinct notice–contract-nature pairs. A notice is counted once within each nature category; categories can overlap.
- **Time coverage:** 2026 is partial through 29 October.

## Dashboard preview

### Market Overview

![Market Overview dashboard](assets/Dash_1.PNG)

### Time & Contract Analysis

![Time and Contract Analysis dashboard](assets/Dash_2.PNG)

## Skills demonstrated

- Market and trend analysis on large public datasets
- Public API data retrieval with token-based pagination
- Python data processing and MySQL Connector
- Relational schema design, keys, and SQL
- Power BI data modeling and dashboard reporting
- Source documentation, data coverage, and reproducible project communication

## Repository guide

- `docs/`: project scope, architecture, data sources, dashboard notes, and implementation status
- `code/database/schema/`: starter MySQL schema
- `code/analytics/metrics/`: metric definitions
- `assets/`: selected dashboard screenshots
- `powerbi/`: report documentation; the PBIX remains local
- `data/`: local workspace guidance; raw bulk data is not committed

## Data limits and handling

- A notice count is a count of distinct published notice records. It is **not** a measure of contract value or of total German public procurement.
- Coverage is limited to notices published on TED for the selected query and period.
- Buyer, CPV, and geographic fields can be missing or inconsistent in the source.
- Credentials, API continuation tokens, checkpoint files, the populated database, and the bulk extract are intentionally excluded. The ingestion script and PBIX currently remain local.
- Check source terms and attribution requirements before redistributing any downloaded data. See the [data-source register](docs/data-sources.md).

## Project documentation

- [Architecture](docs/architecture.md)
- [Implementation status](docs/implementation-status.md)
- [Project charter](docs/project-charter.md)
- [Data sources](docs/data-sources.md)
- [Power BI dashboard notes](docs/powerbi-dashboard.md)

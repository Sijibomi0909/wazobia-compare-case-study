# Wazobia Compare — Remittance Price Aggregator (Case Study)

**Live app:** [Wazobia Compare app](https://wazobiacompare.lovable.app)
**Builder:** Oluwasijibomi Oderinde — Data Analyst (MSc Data Science), Eastbourne, UK
**Contact:** [oderindesiji@gmail.com](mailto:oderindesiji@gmail.com) · [LinkedIn](https://www.linkedin.com/in/oluwasijibomi-oderinde-b1700724) · [Portfolio](https://sijibomi0909.github.io)

> Screenshots to add before publishing: homepage comparison form, GBP→NGN results list, per-provider breakdown with 14-day rate-history chart, mobile view. Save under `screenshots/` and embed here.

## The problem

Sending money home is a recurring, price-sensitive decision for diaspora users, yet comparing providers means opening a dozen sites, each quoting a different combination of exchange rate, fee, payout method and speed. The headline rate alone rarely tells you what the recipient actually receives. Wazobia Compare puts the true comparison — recipient amount for a given send amount — in one place.

## What it does

- Compares **23 providers** for **GBP→NGN** (including Wise, Remitly, WorldRemit, Western Union, MoneyGram, LemFi, Taptap Send, NALA and others), with additional send/receive currencies in the interface.
- For each provider: **recipient amount, exchange rate, fee, payout methods** (bank, mobile money, cash pickup, card), **speed** (instant / same day / 1–3 days) and a **last-updated timestamp**.
- **New vs existing customer** toggle, because introductory rates materially change who is cheapest.
- Filters and sorting: cheapest, fastest, no-fee, payout type; sort by best rate, fastest, lowest fee, A–Z.
- Per-provider **breakdown view**: send amount, fee, amount converted, rate, recipient receives, effective cost, delivery estimate, and a **14-day rate-history chart**.
- A "best value right now" recommendation with savings versus the average and worst options.
- Transparency pages — About, Data Sources, Integrity, Privacy Policy, Terms — including a clear statement that it is a data aggregator, not a money transmitter.

## How it works (data pipeline, as built)

1. **Collection** — provider rates and fees are gathered per corridor on a recurring refresh cycle and timestamped at source.
2. **Normalisation** — every provider is reduced to the same fields (rate, fee, payout methods, speed, customer type) so unlike offers become comparable; recipient amount is computed consistently from send amount, fee and rate.
3. **Validation & staleness handling** — rates are checked for plausibility and flagged when outdated, so stale quotes are visible rather than silently trusted.
4. **Presentation** — ranked cards with the recipient amount prominent, filters/sorts, breakdown modal and rate-history charts; dark mode and mobile-first layout.

*Tech-stack note: to be completed by the builder with the actual stack before publishing — deliberately not guessed here.*

## Data-quality lessons (the honest part)

Building a price aggregator taught me that the comparison maths is the easy part; trusting the inputs is the product.

- **One bad row poisons every derived claim.** An outlier rate in a single provider row (a wrong-currency value) inflated "you save vs worst/average" figures across the whole page. Lesson: enforce per-corridor sane-range validation and outlier rejection (e.g. a median ± % band) *before* publishing, and exclude outliers and stale rows from averages and savings claims.
- **Freshness claims must match the pipeline.** "Refreshes every 10 minutes" on screen while some rates were hours or weeks old undermines trust faster than having no claim at all. Lesson: pick one honest cadence, monitor scraper health with alerts, demote or remove stale providers, and keep homepage, Data Sources and Integrity wording consistent.
- **Coverage honesty.** Advertising corridors with no data behind them ("no providers available") overstates the product. Lesson: only offer corridors with live data, or label the rest "coming soon".
- **Explain the ranking.** A "best rated" or "AI recommendation" label without a visible basis reads as marketing. Lesson: show the rating/source or rename it to what it is — best value right now — and benchmark against the mid-market rate so total cost (fee + FX spread) is evidenced.

These checks — validation, reconciliation against source, staleness flags — are the same discipline I applied for a decade in bank reconciliations, applied here to consumer price data.

## Roadmap

- Automated outlier rejection and scraper-health alerting
- Custom domain and provider logos
- More corridors with live data; rate alerts for saved corridors
- Mid-market benchmark and total-cost (fee + spread) comparison

## About the builder

Data Analyst with an MSc in Data Science, a BSc in Statistics, Google Data Analytics certification and 10 years in Nigerian banking operations. I build data products and help small businesses clean up spreadsheets, reporting and dashboards. Open to freelance projects and data analyst roles: [oderindesiji@gmail.com](mailto:oderindesiji@gmail.com).

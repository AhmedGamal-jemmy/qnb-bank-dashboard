# QNB Bank Dashboard — Power BI

A (dynamic) banking analytics dashboard built in Power BI: an executive view of customers, accounts and transactions, customer segmentation and demographics, and a full transaction analysis.

This is an **educational project**. It was built to practise data modelling, DAX and custom report design on a banking dataset, and it is not affiliated with QNB (see [Educational project](#educational-project)).

The report is **(dynamic)** — every page reacts to the filter panel at the top, so a single selection updates the KPI cards, the charts and the breakdowns together.

**Tools:** Power BI Desktop · DAX · Power Query · Photoshop · Illustrator

---

## What it answers

- How many customers, accounts and transactions the bank has, and what they are worth
- How transaction volume moves across the year, and what share of transactions succeed, fail or stay pending
- How customers split by segment, income category, age group and city
- Which transaction types carry the money, and how credit compares with debit

## Overview

Executive KPIs — total customers, accounts, transactions and amount — with the monthly transaction trend, the transaction status split and customers by city.

![Executive Overview](images/overview.png)

## Customers

Average customer age and monthly income, premium customers and active accounts, then accounts per customer, the segment mix, income categories, customers by city and by age group.

![Customers Overview](images/customers.png)

## Transactions

Total transaction amount and count, successful transactions and failure rate, then transaction status, credit vs debit, the monthly trend, a transaction analysis scatter and amount by transaction type.

![Transaction Overview](images/transactions.png)

## Report structure

Five pages share one navigation rail and one filter panel:

| Page | Contents |
| --- | --- |
| Overview | Executive KPIs, transaction trend, transaction status, customers by city |
| Customers | Age and income, premium and active accounts, segment, income category, city, age group |
| Transactions | Amount, count, success and failure rate, status, credit vs debit, trend, type |
| Branches | Branch-level performance |
| Merchandises & Channels | Merchant and channel analysis |

The three pages shown above are the ones exported here.

## Key figures

| Metric | Value |
| --- | --- |
| Total customers | 500 |
| Total accounts | 650 |
| Total transactions | 3K |
| Total transaction amount | 18.1M |
| Successful transactions | 96.5% |
| Failed transactions | 2.37% |
| Average customer age | 46.92 |
| Average monthly income | 27.1K |
| Premium customers | 79 |
| Active accounts | 600 |

## Built with

- **Power BI Desktop** — data model, DAX measures, report design
- **Power Query** — cleaning and shaping the source tables
- **Photoshop and Illustrator** — background, icons and page furniture

## Data modelling

The report is built on a related model, not one flat table:

- A **customer dimension** that the customer, account and transaction tables relate to, so every customer attribute — segment, income category, age group, city — can slice the transaction figures.
- Separate **fact tables for accounts and transactions**, joined to the customer key, so customer counts and transaction amounts are measured independently and still filter each other.
- A **date table** behind the monthly trend, so January to December sorts and accumulates in the right order instead of alphabetically.
- One filter panel and page-level slicers that drive every visual from that model, which is why a single selection updates all four KPI cards and all six charts at once.

## DAX measures

The KPI cards and the ratio visuals are measures rather than dragged columns, so they respond to the filters correctly:

- Counts: distinct customers, accounts and transactions
- Amounts: total transaction amount, and amount by transaction type
- Rates: successful, failed and pending share of all transactions, and the failure rate KPI
- Averages: average customer age and average monthly income
- Customer measures: premium customers and active accounts
- Month-level figures feeding the trend lines and the card sparklines

## Custom graphics and design

The whole report is designed by hand rather than left on the default Power BI theme:

- A full-bleed background — dark navy with a maroon rail, a city skyline and a globe — built in Photoshop and Illustrator
- A left navigation rail with the logo, page icons and an active-page state, plus a matching pill navigation bar across the top
- KPI cards with icon badges, a headline value and an inline sparkline, drawn as custom visuals
- One fixed palette (navy, maroon, gold and blue) applied to every chart, with rounded card panels and consistent spacing on all five pages
- A page title and subtitle on each page, and a footer line with the report name and author

## Educational project

This is a personal learning project, not a banking product. It is **not affiliated with, endorsed by, or connected to QNB** or any of its subsidiaries. The figures shown come from the dataset used for the exercise and are not QNB's official numbers. The QNB name and logo belong to their owner and are used here only as the visual theme of the exercise.

## Files

- `images/` — the three dashboard pages: Overview, Customers, Transactions
- `qnb-bank-dashboard.pdf` — PDF export of the same three pages

---

**Ahmed Gamal** — Data analysis & dashboard portfolio
[GitHub](https://github.com/AhmedGamal-jemmy) · [Behance](https://www.behance.net/ahmedgamal596) · [LinkedIn](https://www.linkedin.com/in/ahmed-gamal-83926224a)

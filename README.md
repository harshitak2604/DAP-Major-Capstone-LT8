# SUPPLY CHAIN CAPACITY AND COST ANALYSIS

Major Capstone of Data Analytics using Python (DAP)
Learning Team 8 | Fortune Institute of International Business, New Delhi

## Domain

Operations / Supply Chain and Logistics

## Problem

Can the company's plants handle their order load, and where do its warehouse and freight costs and late deliveries come from?

1. Are plants overloaded compared to their daily capacity?
2. Which plants drive warehouse cost?
3. Which carriers and service levels ship late?
4. Do bigger orders mean heavier shipments?
5. Which carriers and transport modes give the cheapest freight rates?

## Dataset

Source: Kaggle, https://www.kaggle.com/datasets/laurinbrechter/supply-chain-data

File: `Supply chain logisitcs problem.xlsx`

| Sheet | Rows | Used for |
|---|---|---|
| OrderList | 9,215 | Orders, plants, carriers, late days, units, weight |
| FreightRates | 1,540 | Freight rates by carrier and mode |
| WhCosts | 19 | Warehouse cost per unit for each plant |
| WhCapacities | 19 | Daily capacity of each plant |

## Team Members

| Name | Roll No. | Contribution |
|---|---|---|
| Harshita Khandelwal | 26PGDM073 | Found the dataset, SQL queries, report |
| Advika Kulshreshtha | 26PGDM097 | Python analysis (Google Colab), report |
| Mayank Bisht | 26PGDM096 | Brainstorming, report |
| Paras Jalandra | 26PGDM143 | Brainstorming, report |
| Srishti Sinha | 26PGDM160 | Brainstorming, report |

Industry professional: Piyush Gupta

## Links

- Colab notebook: https://colab.research.google.com/drive/1hrs6hVjaDqS0BZwbBlrEpDPBcJed62FL?usp=sharing

## Repository Structure

| Folder | Contents |
|---|---|
| `data/` | Original dataset and cleaned data exported from Python |
| `notebooks/` | Python Colab notebook |
| `sql/` | SQL scripts |
| `report/` | Final report |

## Tools

- Python (Google Colab): pandas, numpy, matplotlib, seaborn, statsmodels, scikit-learn
- SQL (SQLite)

## AI Use

AI tools were used for support, as declared in the AI-Use Note (Section 9.2) of the report.

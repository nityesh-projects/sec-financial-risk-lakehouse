# SEC Financial Risk Lakehouse

A Databricks pipeline that turns raw SEC filings into an earnings-manipulation risk score, so an analyst can decide which companies to review first. It loads 3.66 million reported values, scores 1,024 non-financial companies with the Beneish M-Score, and shows the results in a dashboard.

![Financial Reporting Risk Monitor dashboard](Dashboard.png)

> A flag means "worth a closer look". It is not evidence of fraud. Many flagged companies are small or fast-growing, which this score often picks up for innocent reasons.

## Results

| | |
|---|---|
| Raw values loaded | 3,658,551 |
| Annual reports (10-K) | 4,171 |
| Non-financial companies with two years of data | 2,870 |
| Companies scored | 1,024 |
| Flagged for review (M-Score above -1.78) | 111 (10.8%) |

Mining, Oil & Gas has the highest flag rate (27%), but that is 6 of only 22 companies, so it should be read with caution.

## How it works

```mermaid
flowchart LR
    A[SEC files<br/>sub.txt, num.txt] --> B[Bronze<br/>raw data as text]
    B --> C[Silver<br/>clean 10-K figures]
    C --> D[Gold<br/>ratios and M-Score]
    D --> E[Dashboard]
```

| Layer | Notebook | What it does |
|---|---|---|
| Bronze | `01_bronze` | Loads the raw files into Delta tables unchanged, adding the source file name and load time |
| Silver | `02_silver` | Keeps 10-K filings, US dollar amounts and whole-company totals; sets data types; checks for duplicates; joins values to filings |
| Gold | `03_gold` | Puts the current and prior year side by side, calculates the 8 M-Score ratios, and flags companies |

A Databricks job runs the three notebooks in order. Each step starts only if the one before it succeeds. Tables are overwritten on each run, so rerunning the job does not create duplicates.

**Built with:** Databricks Free Edition, PySpark, Delta Lake, Unity Catalog, Databricks Jobs, Databricks dashboards

## Anomaly model

04_model trains an Isolation Forest on the eight ratios and tracks it in MLflow. Of its 111 most unusual companies, 62 (55.9%) were also flagged by the M-Score, compared with 10.8% expected by chance. This measures agreement, not accuracy.

## Key decisions

- **Different tags for the same item.** Companies report items such as revenue under different accounting tags. Mapping the alternatives, together with the debt rule below, raised coverage from 228 to 1,024 companies.
- **Missing debt.** If a company reports no long-term debt in either year, its leverage ratio is set to 1 (no change) and the row is marked `debt_missing`. Filling in 0 would claim something the filing does not say.
- **Extreme values.** Ratios are capped at the 1st and 99th percentiles. Before this, one company scored 2,844 because its profit margin was close to zero.
- **Financial companies.** SIC codes 6000-6999 are excluded, because the M-Score was not designed for banks and insurers.

## Limitations

- The data covers one quarter of filings (2025 Q1), so companies that file at other times of the year are missing.
- Only 36% of the eligible companies have enough data to be scored.
- 480 of the 1,024 scores use the missing-debt assumption. Those companies are flagged about twice as often (15% compared with 7%).
- If a company reports only general and administrative costs, that figure is used for all overhead costs.
- The scores have not been tested against known fraud or restatement cases.

## Run it yourself

1. Download the 2025 Q1 file from the [SEC Financial Statement Data Sets](https://www.sec.gov/data-research/sec-markets-data/financial-statement-data-sets) page and unzip it.
2. In Databricks, create the schema `workspace.sec_risk` and a volume inside it called `raw`.
3. Upload `sub.txt` and `num.txt` to that volume.
4. Run `01_bronze`, `02_silver` and `03_gold` in order.

The dashboard was built in the Databricks interface and is not included in this repository.

## Next steps

- Add more quarters, and load only new data instead of reloading everything
- Test the model and the M-Score against later amended filings (10-K/A)
## Reference

Beneish, M. D. (1999). The Detection of Earnings Manipulation. *Financial Analysts Journal*, 55(5), 24-36.

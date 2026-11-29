
# Nordic Risk Analysis

Credit risk analysis of ten Nordic listed companies in three industries, 
comparing Finland and Sweden within each industry. The project calculates 
leverage, debt service capacity and bankruptcy risk metrics from Refinitiv 
data, adjusts EBITDA with company reported one-off items and cross-checks 
the results against the companies' own figures.

Built as an independent project with Python (pandas, openpyxl, matplotlib). 
Notebooks and charts are in Finnish.

## Companies

| Industry | Finland | Sweden |
|---|---|---|
| Healthcare | Terveystalo, Pihlajalinna | Ambea, Medicover |
| Forest | UPM-Kymmene, Metsä Board | SCA |
| Food and retail | Kesko, Raisio | Cloetta |

## Metrics

- Net Debt / EBITDA, both with Refinitiv EBITDA and with company reported comparable EBITDA
- DSCR with a stress test (EBITDA −15 %, interest +2 percentage points on total debt)
- Altman Z-score with Safe, Grey and Distress zones
- Net working capital, DSO and DPO

## Key findings (fiscal year 2025)

![Cross-validation](output/figures/01_cross_validation.png)

Adjusting for one-off items changes the picture most for Metsä Board. With 
Refinitiv EBITDA its leverage is 11.3x, with the company's comparable EBITDA 
it is 8.6x. The 8.6x matches the ratio Metsä Board reports in its 2025 annual 
report. For Terveystalo and UPM the adjustment is small.

![Net debt to EBITDA by industry](output/figures/02_net_debt_ebitda_by_industry.png)

Metsä Board is clearly the most leveraged company because of its weak 2025 
result. Raisio has a net cash position. In healthcare the Swedish companies 
are more leveraged than the Finnish ones, but in the other two industries 
there is no systematic difference between the countries. Leverage seems to 
depend more on the company and the business cycle than on the country.

![DSCR stress test](output/figures/03_dscr_dumbbell.png)

Metsä Board, Ambea and Medicover fall below 1.0x DSCR in the stress scenario. 
Medicover is already slightly below 1.0x in the base 
case because of loan maturities within the next year. For Ambea a large part 
of the debt is IFRS 16 lease liabilities, which makes the ratio look weaker 
than the actual refinancing risk.

## Cross-validation

For six companies (Metsä Board, Terveystalo, UPM, Ambea, Cloetta, 
Pihlajalinna) the calculated Net Debt / comparable EBITDA was checked against 
the ratio the company reports itself, not only the EBITDA figure. The ✓ column 
in the Excel summary marks these companies.

## Limitations

- Altman Z-score was calibrated for US manufacturing companies. For 
  healthcare and retail the zones should be read with caution.
- IFRS 16 lease liabilities are included in debt. This weakens the ratios 
  for service companies with large lease portfolios, especially Ambea.
- SCA does not report a separate comparable EBITDA, so Refinitiv EBITDA is 
  used for it.
- Refinitiv standardises EBITDA, so its figure can differ from the EBITDA 
  the company reports. For Metsä Board, Refinitiv shows EUR 22.5 million, 
  while the EBITDA in the company's annual report was EUR −3.9 million and 
  comparable EBITDA EUR 29.6 million.
- DSCR is a simplified measure. It does not model refinancing of maturing loans.
- Some DPO values (SCA, Terveystalo) are high because of how Cost of Revenues 
  is classified in the data, not because of real differences in payment terms.

## Repository structure

```
nordic-risk-analysis/
├── notebooks/
│   ├── 02_data_import.ipynb          Reads the Refinitiv exports into one long table
│   ├── 03_credit_metrics.ipynb       Net Debt / EBITDA, DSCR, Altman Z
│   ├── 04_ebitda_adjustments.ipynb   Adjusted EBITDA, NWC, DSO, DPO
│   └── 05_excel_export.ipynb         Excel summary and charts
├── output/
│   ├── nordic_risk_analysis_summary.xlsx
│   └── figures/
└── data/                             Not included (Refinitiv licence)
```

Phase 1, the data pull from LSEG Refinitiv Workspace, was done manually and has no notebook.

## Data

Financial data is from LSEG Refinitiv Workspace (accessed through Aalto 
University) and covers fiscal years 2021 to 2025. The raw data is not 
included in this repository because of licence terms. Comparable EBITDA 
figures were collected manually from the companies' 2025 annual reports.

# ABC Amusement Parks | India market entry

**DATA 300 · Data Driven Decision Making**

ABC Ltd. operates amusement parks in Nepal, China and Singapore. This project uses six years of visitor records to assess whether ABC should open a park in India.

**Recommendation:** Test family demand near a major Indian city before committing to construction. Check whether paid bookings at the proposed prices can cover operating costs, then assess the return on the initial investment.

## Explore the project

| File | What it contains |
| --- | --- |
| [Cleaning notebook](clean_amusement_park_data.ipynb) | Inspection, cleaning decisions and Excel and CSV exports |
| [Analysis notebook](V2/ABC_v2.ipynb) | Data checks, plots, customer segments and forecasts |
| [Excel dashboard](V2/ABC_Excel_Dashboard.xlsx) | Interactive historical views, India research, scenarios and a sensitivity grid |
| [Analysis workbook](V2/ABC%20Analysis.xlsx) | Detailed tables, model comparisons and references |
| [PDF dashboard](V2/ABC%20Dashboard_v2.pdf) | Findings and source links for viewing without Excel |
| [Presentation](V2/ABC%20India_v2.pptx) | Six slides covering the decision, evidence and next steps |

In Excel, start on **Overview**. Use the yellow cells to filter a page or edit the assumptions on **Forecast**. Open **Sensitivity** to compare all nine price and attendance combinations. **Research** contains blank fields for additional evidence, and **Sources** lists the market references.

## Raw data and cleaning

The [raw Excel workbook](Amusement_Park_ABC_Data.xlsx) contains records from January 2018 through December 2023 on the `Amusement_Park_Data` sheet. Each row represents a visiting party. A group of six counts as one record and six admissions. Age and gender describe the person recorded for the group.

| Quality check | Raw workbook | Cleaned workbook |
| --- | ---: | ---: |
| Records | 70,523 | 70,523 |
| Columns | 20 | 24 |
| Unnamed columns | 3 | 0 |
| Missing cells | 211,567 | 0 |
| Duplicate rows | 0 | 0 |
| Distinct gender labels | 5 | 3 |

### What changed and why

1. **Inspected unnamed columns.** All 211,567 blank cells came from three unnamed columns. One was entirely empty. The other two contained just one value each, both on record `V149997`. Their meaning is unknown, so the analysis excludes these columns. The raw workbook preserves both values for review.
2. **Checked text labels.** The cleaning code trims surrounding spaces. The inspected categories had no extra spaces. Standardising capitalisation merged `male` with `Male` and `female` with `Female`, while preserving `Other`.
3. **Checked dates and times.** Excel already stored the dates correctly. The notebook parsed check-in and checkout times and calculated elapsed hours. No visits crossed midnight. It retained 282 visits shorter than 30 minutes because their duration alone does not establish an error.
4. **Reviewed unusual values.** The 1.5 × IQR rule flagged 10,955 ticket prices and 1,885 group revenue values. The prices matched the recorded tariffs, and group totals matched price times party size. These rows were retained.
5. **Added seven fields.** Removing the three unnamed columns left 17 original fields. The seven calculated fields below brought the cleaned total to 24.

| Added field | Calculation |
| --- | --- |
| `Total_Revenue` | `Ticket Price per Visitor` × `No of Visitors` |
| `Year`, `Month`, `Month_Name`, `Quarter` | Calendar values derived from `Date` |
| `Visit_Duration_Hours` | Checkout minus check-in, expressed in hours and rounded to two decimals |
| `Age_Group` | 19–24, 25–29 or 30–35 |

**Validation:** Rebuilding the data from the raw workbook reproduced all 24 columns in the [cleaned Excel file](Amusement_Park_ABC_Data_Cleaned.xlsx) after matching time formats. No rows were dropped and no missing values needed to be filled. A [CSV export](Amusement_Park_ABC_Data_Cleaned.csv) is also available.

## Historical findings

| Location | Admissions | Ticket revenue |
| --- | ---: | ---: |
| China | 134,459 | 288,165,700 |
| Singapore | 136,416 | 260,932,200 |
| Nepal | 136,107 | 214,144,700 |
| **Total** | **406,982** | **763,242,600** |

The workbook does not identify the currency. Historical revenue comparisons assume common units. Admissions may include repeat visits, and the file does not establish whether it captures every gate entry.

- **China led revenue.** Singapore led attendance by 309 visits over Nepal. China earned more per admission.
- **Prices explain most of the 2022 revenue jump.** Ticket prices increased by 33%–67% across locations and ticket types. Revenue rose about 65% while admissions rose 6.7%.
- **Seasonality was weak.** July averaged 192 daily admissions and February 186. Comparing daily averages accounts for February’s shorter length.
- **Groups with children accounted for 49.6% of admissions.** They averaged 6.06 people versus 5.51 for groups without children. Revenue per admission was similar, so group size explains the higher total per booking.

## India forecast

The analysis tested Holt-Winters against two simpler forecasts using 2023 as the test year. After refitting on all six years, the model projected about 112,090 admissions for ABC’s existing parks in 2024. This gives a growth benchmark of about 9.25%. The 2022 price change makes historical revenue a less reliable guide to demand.

India has no ABC sales history in the dataset. The scenarios use **102,604 admissions in 2023 ÷ 3 locations** as a starting point for a similar park operating for 12 months. The moderate case assumes 5% growth to allow for launch uncertainty.

| Scenario | Growth vs baseline | Ticket price | Year-one visits | Ticket revenue |
| --- | ---: | ---: | ---: | ---: |
| Pessimistic | −10% | ₹699 | 30,781 | ₹21,515,919 |
| Moderate | +5% | ₹899 | 35,911 | ₹32,283,989 |
| Optimistic | +15% | ₹1,099 | 39,332 | ₹43,225,868 |

Ticket revenue equals rounded admissions multiplied by the assumed ticket price. The INR prices use Indian competitor offers as benchmarks. No currency conversion was made. The optimistic case assumes strong demand despite a premium price. The sensitivity grid lets you change one assumption at a time.

## Run the notebooks

Use Python 3.12 and run these commands from the repository root.

```bash
python -m pip install jupyterlab pandas numpy openpyxl matplotlib statsmodels
python -m jupyterlab
```

1. To reproduce the cleaning, open `clean_amusement_park_data.ipynb` and run the cells in order. **The final export cell replaces the cleaned Excel and CSV files.** Skip it to inspect the results without rewriting them.
2. Open `V2/ABC_v2.ipynb`. The notebook reads both Excel files by filename. If the kernel starts in `V2`, run `%cd ..` once in a temporary first cell to switch to the repository root.
3. Run the analysis cells in order. Confirm the reconciliation reports 70,523 records, 406,982 admissions and 763,242,600 in ticket revenue.

The dashboard and presentation are separate deliverables. Running the analysis notebook does not refresh them automatically.



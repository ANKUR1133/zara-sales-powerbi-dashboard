
# Zara Sales Dashboard 2024 (Power BI)

An interactive two-page Power BI dashboard that analyses 2024 sales of 252 Zara product records. It shows what sells, when it sells, and whether promotions help revenue.

## Dashboard

**Page 1: Sales Overview**
![Sales Overview](Zara_Page1.png)

**Page 2: Promotion & Revenue**
![Promotion & Revenue](Zara_Page2.png)

## Questions the dashboard answers
- How much did Zara sell in 2024, and in which months?
- Which products and product types sell the most?
- How do men's and women's sections compare?
- Do promoted products earn more revenue than non-promoted ones?

## Key findings
- Total sales were $38.51M from 453,677 units.
- Men's items made 91.5% of sales.
- Promoted items made 50.8% of revenue.
- The best months were October ($5.2M), August ($5.1M) and November ($4.9M). The weakest was June ($1.8M).
- The top item was the Contrasting Patches Bomber Jacket at $889K.

## Data
- 252 product records, each with a price, units sold, section (Men/Women), product type, promotion (Yes/No) and date.
- Each product has one record and one date, so the monthly chart shows record dates, not a full sales history.


## Tools
Power BI, DAX, Power Query.

## What is in this repository
- `ZARA sales.pbix`: the Power BI file
- `Zara_Sales_Analysis_Cleaned_2024.csv`: the data
- `ZARA sales.pdf`: a PDF export of the dashboard
- `Zara_Page1.png` and `Zara_Page2.png`: screenshots

## How to open
Download `ZARA sales.pbix` and open it in Power BI Desktop. If the data does not load, click Transform data, then Data source settings, then Change source, and select the CSV from this repository.

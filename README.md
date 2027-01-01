# Superstore Profitability Dashboard

Interactive Power BI report on 9,994 US retail order lines (2014–2017): where the money is made, where it is lost, what gets returned and how fast it ships.

## Download

[**Download the report (.pbix)**](https://github.com/0100eng-ahmed/superstore-profitability-dashboard/raw/main/SuperstoreProfitability.pbix)

Open it in [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop). The data is stored inside the file, so no setup or refresh is needed. The KPI cards use the HTML Content visual from AppSource, so keep an internet connection when opening the report. In Desktop, use **Ctrl + Click** on the navigation buttons.

## Key findings

| Sales | Profit | Margin | Orders | Return rate |
|---|---|---|---|---|
| $2,297,201 | $286,397 | 12.5% | 5,009 | 5.9% |

- **Furniture** sells $742K but keeps only a 2.5% margin, against about 17% for the other categories.
- **Tables, Bookcases and Supplies** lose money; Tables alone is -$17.7K.
- **Discounts of 30% or more** have negative total profit at every level.
- **West** has both the highest margin (14.9%) and by far the highest return rate (11.7%).

## Report pages

### Overview
![Overview page](images/overview.png)

### Profitability
![Profitability page](images/profitability.png)

### Returns & Shipping
![Returns and Shipping page](images/returns-shipping.png)

### Customers & Products
![Customers and Products page](images/customers-products.png)

A welcome page links to the four pages, and each page has a side navigator and synced Year, Region, Segment and Category slicers.

| Page | Question it answers |
|---|---|
| Overview | How are sales and profit doing? |
| Profitability | Where do we lose money? |
| Returns & Shipping | What comes back, and how fast do we ship? |
| Customers & Products | Who buys, what sells, and what loses money? |

## Built with
- **Power BI Desktop** for the report and data model
- **Power Query** for data preparation
- **DAX** for the measures
- **HTML Content** visual (Daniel Marsh-Patrick) for the KPI cards

## Data model
`Orders` (one row per order line) is related to `Date`, `Customer`, `Product` and `Region`. A hidden `Returns` table flags returned orders.

## Data preparation

| Finding | Treatment |
|---|---|
| Ship Date stored as an `M0D0YYYY` number | Decoded to the only valid date 0–7 days after the order |
| 32 Product IDs with more than one name | Name taken from the lowest Row ID |
| 1 line repeated apart from Row ID | Kept |
| 1 postal code with two locations | Kept |
| 7 orders whose ID year differs from the order year | Kept |

Currency is assumed to be USD.

## Author
Ahmed Ashraf Mohamed · [LinkedIn](https://www.linkedin.com/in/ahmed-ashraf-mohamed-410236369)

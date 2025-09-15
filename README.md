# E-Commerce-Customer-Insights-CLV-Dashboard (Online Retail)
##Project summary

This Power BI project performs customer segmentation using RFM (Recency, Frequency, Monetary) and computes a simple 1-year CLV (Customer Lifetime Value). It uses an Online Retail dataset with transactional-level records and includes item-wise totals (sales & quantity), customer/item counts, and multiple DAX measures to build the dashboard visuals.

## Prerequisites
Power BI Desktop (Windows) — required to open .pbix
Excel/Text Editor for CSV inspection

## Quick Start — How to Run the Project

Download or clone this repository. (open Repo -> click on E-Commerce Customer Insights & CLV Dashboard file -> code ->  click on View raw to download)
Open Power BI Desktop to open file.
Ifdataset paths differ → update via Transform Data → Data Source Settings.

## Key DAX Measures


```DAX
ItemSales =
SUMX (
    'Online Retail',
    'Online Retail'[Quantity] * 'Online Retail'[UnitPrice]
)

Recency / Frequency / Monetary
LastPurchaseDate = CALCULATE(
    MAX('Online Retail'[InvoiceDate]),
    ALLEXCEPT('Online Retail', 'Online Retail'[CustomerID])
)

Recency = 
CALCULATE(
    DATEDIFF(
        MAX('Online Retail'[InvoiceDate]),
        DATE(2012,1,01),
        DAY
    ),
    ALLEXCEPT('Online Retail', 'Online Retail'[CustomerID])
)

Frequency = CALCULATE(
    DISTINCTCOUNT('Online Retail'[InvoiceNo]),
    ALLEXCEPT('Online Retail', 'Online Retail'[CustomerID])
)

Monetary = CALCULATE(
    SUM('Online Retail'[SalesAmount]),
    ALLEXCEPT('Online Retail', 'Online Retail'[CustomerID])
)

RFM Scores & Groups
RecencyScore =
IF(
    [Monetary] = 0, 0,
    SWITCH(
        TRUE(),
        [Recency] <= 30, 5,
        [Recency] <= 60, 4,
        [Recency] <= 90, 3,
        [Recency] <= 120, 2,
        1
    )
)

FrequencyScore =
IF(
    [Monetary] = 0, 0,
    SWITCH(
        TRUE(),
        [Frequency] >= 10, 5,
        [Frequency] >= 7, 4,
        [Frequency] >= 4, 3,
        [Frequency] >= 2, 2,
        1
    )
)

MonetaryScore =
IF(
    [Monetary] = 0, 0,
    SWITCH(
        TRUE(),
        [Monetary] >= 2500, 5,
        [Monetary] >= 1500, 4,
        [Monetary] >= 1000, 3,
        [Monetary] >= 500, 2,
        1
    )
)

RFM_Segment =
[RecencyScore]*100 + [FrequencyScore]*10 + [MonetaryScore]

RFM_Group =
SWITCH(
    TRUE(),
    [RecencyScore] >= 4 && [FrequencyScore] >= 4 && [MonetaryScore] >= 4, "Champions",
    [RecencyScore] >= 3 && [FrequencyScore] >= 3 && [MonetaryScore] >= 3, "Loyal",
    [RecencyScore] <= 2 && [FrequencyScore] >= 3 && [MonetaryScore] >= 2, "At Risk",
    [RecencyScore] >= 4 && [FrequencyScore] >= 2 && [MonetaryScore] >= 2, "Potential Loyalists",
    [RecencyScore] = 5 && [FrequencyScore] = 1 && [MonetaryScore] = 1, "New Customers",
    [RecencyScore] <= 2 && [FrequencyScore] >= 4 && [MonetaryScore] >= 4, "Can't Lose Them",
    [RecencyScore] <= 1 && [FrequencyScore] <= 1 && [MonetaryScore] <= 1, "Lost",
    "Lost"
)

CLV
PurchaseFrequencyForCLV =
DIVIDE(
    DISTINCTCOUNT('Online Retail'[InvoiceNo]),
    DISTINCTCOUNT('Online Retail'[CustomerID])
)

Average Order Value =
AVERAGEX(
    SUMMARIZE('Online Retail', 'Online Retail'[InvoiceNo], "InvoiceTotal", SUM('Online Retail'[SalesAmount])),
    [InvoiceTotal]
)

CustomerValue = [Average Order Value] * [PurchaseFrequencyForCLV]
CLV = [CustomerValue] * 1   // 1 year

TotalQuantity = SUM('Online Retail'[Quantity])
TotalCustomers = DISTINCTCOUNT('Online Retail'[CustomerID])
ItemCount = DISTINCTCOUNT('Online Retail'[Description])
```

 ### RFM Grouping Logic
Champions → High recency, frequency, and monetary
Loyal → Consistent customers
At Risk → Previously active, now less engaged
Potential Loyalists → New but promising
New Customers → First purchase, low value/frequency
Can’t Lose Them → High frequency & spend, but low recency
Lost → Inactive, low across all metrics

## Dashboard Screenshots for Reference
<img width="975" height="543" alt="image" src="https://github.com/user-attachments/assets/5bf1b2e3-5c04-493e-afc4-9c9d67cd7188" />
<img width="975" height="546" alt="image" src="https://github.com/user-attachments/assets/64d99252-bf71-46dd-ab77-2deaab3cffb9" />
<img width="975" height="553" alt="image" src="https://github.com/user-attachments/assets/96c8c5ee-4c96-4cdd-983e-0f4549726f8a" />
<img width="975" height="527" alt="image" src="https://github.com/user-attachments/assets/0d31fa12-4606-4ea4-9fda-2fdb38b732c0" />





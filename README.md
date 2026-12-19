# Profit and Sales Analysis Dashboard | Tableau

## Problem Statement

A retail business needs to understand how sales and profitability are distributed across regions, customer segments and individual customer-level groups. It must also examine how order quantities vary throughout the year and distinguish high sales from high profitability.

This Tableau dashboard brings together four analytical views to help stakeholders answer the following questions:

- How does aggregate sales relate to aggregate profit across customer names?
- Which customer segments contribute the greatest share of profit within each region?
- Which regions contribute the most to total sales?
- During which months of the year is total order quantity highest?
- How does performance change across different unit-price bands?

By combining calculated fields, percentage-of-total table calculations, interactive selection-based filters and a packaged Hyper extract, the project enables users to explore retail performance without manually examining individual order records.

## Tools & Technologies Used

- Tableau Desktop
- Microsoft Excel
- Tableau Hyper extract
- Tableau calculated fields and conditional IF logic
- SUM aggregations
- Percent of Total quick table calculations
- Date-part analysis
- Dashboard filter actions
- Shared categorical filters
- Scatter plots, stacked columns, pie charts and line charts

This project uses Tableau calculations and native aggregation rather than Power BI or DAX.

## Project Architecture

~~~text
Superstore Excel Workbook
        |
        v
Orders worksheet
        |
        v
Tableau data source + Hyper extract
        |
        v
Calculated Unit Price Group
        |
        v
Four analytical worksheets
        |
        v
Interactive Profit & Sales Analysis Dashboard
~~~

The packaged workbook contains a Tableau workbook definition and a Hyper extract. The original data connection uses the Orders worksheet in the Excel file. The Returns and Users worksheets are available in the Excel source but are not joined into the saved Tableau data model.

## Project Files

| File | Purpose |
|---|---|
| Profit and Sales Analysis Dashboard - 1.twbx | Interactive Tableau dashboard and embedded Hyper extract |
| Sample+-+Superstore+Sales+(Excel).xls | Original source Excel workbook |

The workbook is packaged with an extract, which supports portable analysis. An extract refresh may require updating the Excel source connection to the local file.

## Dataset Overview

The Excel source contains three worksheets; the dashboard uses Orders only.

| Worksheet | Data rows | Columns |
|---|---:|---:|
| Orders | 8,399 | 23 |
| Returns | 572 | 2 |
| Users | 8 | 2 |

### Orders Dataset Characteristics

| Attribute | Value |
|---|---:|
| Order-line records | 8,399 |
| Unique Row ID values | 8,399 |
| Distinct Order ID values | 5,496 |
| Distinct Customer Name values | 795 |
| Regions | 4 |
| Customer segments | 4 |
| Product categories | 3 |
| Product sub-categories | 17 |
| Shipping modes | 3 |
| Earliest order date | 1 January 2009 |
| Latest order date | 30 December 2012 |

Each Orders row represents an order line. Multiple lines can belong to the same order, and Customer Name is not a verified unique person identifier.

Currency is not established by the supplied files, so monetary amounts are presented in the source units without adding a currency symbol.

### Data Dictionary

| Field | Description |
|---|---|
| Row ID | Unique identifier for each order line |
| Order ID | Identifier for an order, which can contain multiple lines |
| Order Date | Date the order was placed |
| Order Priority | Recorded order priority |
| Order Quantity | Quantity ordered on the line |
| Sales | Recorded sales amount |
| Discount | Recorded discount |
| Ship Mode | Shipping method |
| Profit | Recorded profit or loss |
| Unit Price | Recorded product unit price |
| Shipping Cost | Recorded shipping cost |
| Customer Name | Customer-name dimension |
| City | City |
| Zip Code | Postal code |
| State | State |
| Region | Central, East, South or West |
| Customer Segment | Consumer, Corporate, Home Office or Small Business |
| Product Category | Furniture, Office Supplies or Technology |
| Product Sub-Category | Detailed product classification |
| Product Name | Product name |
| Product Container | Product packaging/container category |
| Product Base Margin | Recorded product base margin |
| Ship Date | Date of shipment |

The Tableau calculated field **Grouping based on Unit Price** is an additional field derived from Unit Price.

## Steps Followed

### Step 1: Connect the Excel Dataset to Tableau

- Connect using the Microsoft Excel data connector.
- Select Orders as the analytical source worksheet.
- Review the available numerical measures and categorical dimensions.
- Confirm Order Date is suitable for date-part grouping.

The saved data source references the Orders worksheet of the Excel file.

### Step 2: Inspect and Validate the Data

The supplied Excel Orders data was independently checked.

- There are 8,399 order-line records, with 8,399 distinct Row ID values.
- There are 5,496 distinct Order ID values.
- No exact duplicate rows were found.
- Product Base Margin contains 63 blank values; the other 22 source columns have no blank values.
- Negative Profit values were preserved as legitimate loss records.
- Unit Price ranges from 0.99 to 6,783.02.

None of the four original visualizations uses Product Base Margin, so its missing values do not enter the chart calculations.

These checks describe the supplied Excel file rather than an independently verified history of earlier data-cleaning steps.

### Step 3: Create the Tableau Hyper Extract

The saved workbook uses an enabled Hyper extract of the Orders data source. The extract file is included inside the TWBX.

This enables efficient analysis and makes the packaged workbook more portable. To update the extract with new data, the Excel connection may need to be refreshed or redirected.

The embedded extract could not be queried independently during documentation because a compatible Hyper query engine was unavailable. Numeric results below were calculated from the supplied Excel Orders data.

### Step 4: Configure Dimensions and Measures

The dashboard uses:

- **Dimensions:** Region, Customer Segment, Customer Name, Unit Price Group and Month of Order Date.
- **Measures:** Sales, Profit and Order Quantity.
- **Date field:** Order Date, used as a discrete MONTH date part.

All measures in the four charts are aggregated using SUM, with additional percentage-of-total table calculations on Profit and Sales.

### Step 5: Create the Unit Price Grouping Calculated Field

The original saved Tableau calculated field is named **Grouping based on Unit Price**.

~~~tableau
IF [Unit Price] <= 2500 THEN 'A'
ELSEIF [Unit Price] <= 5000 THEN 'B'
ELSE 'C'
END
~~~

The calculation creates three price groups:

| Group | Unit Price rule |
|---|---|
| A | Unit Price <= 2,500 |
| B | Unit Price > 2,500 and <= 5,000 |
| C | Unit Price > 5,000 |

The IF condition is evaluated first, so prices equal to 2,500 are in A and prices equal to 5,000 are in B.

This is a row-level calculated dimension based on the individual Unit Price, not on SUM(Sales), average price or order total.

The field is used as a shared categorical filter. The saved shared filter includes all members by default. A dropdown filter card is placed on the dashboard and associated with the Line Chart.

The source Unit Price field has no missing values. If future data can contain null Unit Price values, consider explicitly separating missing prices rather than allowing them to fall into the ELSE group.

### Step 6: Create the Profit vs Sales Scatter Plot

Create a scatter plot using SUM(Sales) on Columns and SUM(Profit) on Rows. Place Customer Name on Detail to produce marks at the customer-name aggregation level.

This allows the user to compare sales and profitability, including negative-profit groups.

### Step 7: Create the Profit Percentage Stacked Column Chart

Create a vertical stacked chart with Region on Columns and SUM(Profit) on Rows. Use Customer Segment as the color dimension.

Apply the Percent of Total quick table calculation to SUM(Profit) to compare the customer-segment distribution of profit within each region.

Add Customer Segment and percentage profit to the mark labels.

### Step 8: Create the Regional Sales Pie Chart

Use Pie marks, Region on Color, and SUM(Sales) on Angle.

Add region names, absolute sales and the Percent of Total Sales calculation to Labels.

### Step 9: Create the Monthly Order Quantity Line Chart

Place MONTH(Order Date) on Columns and SUM(Order Quantity) on Rows. Enable count labels and visible line markers.

The saved date part is discrete month-of-year (January through December), with no Year dimension. Therefore, all Januaries are grouped together, all Februaries are grouped together, and so on.

This is a month-of-year order quantity pattern across the source years 2009–2012, not a continuous 48-month chronological time series.

### Step 10: Assemble the Dashboard

The workbook contains one dashboard (Dashboard 1) and four worksheets.

The saved dashboard title is **SALES & PROFIT ANALYIS**, with a fixed canvas size of 1,200 × 800 pixels.

The saved layout contains:

- Top-left: Profit vs Sales scatter plot.
- Top-center: Profit % by Region & Customer Segments stacked columns.
- Top-right: Regional sales pie chart.
- Across the lower section: Unit Price Group dropdown and monthly order quantity line chart.

The charts use a coordinated green-toned palette, direct mark labels and a consistent presentation style.

### Step 11: Configure Filter Actions

The workbook defines four generated selection-based filter actions, with each dashboard worksheet serving as an action source. All target Dashboard 1 through Tableau's dashboard filter mechanism.

The worksheet definitions retain action filters for Customer Segment/Region, Region and Month of Order Date. A Customer Name action field is also defined in the data source.

This allows users to select a chart mark and explore matching data in related views. The saved action configuration enables automatic clearing.

The actions and filters were inspected in the workbook definition; their live behavior was not independently exercised in Tableau Desktop.

## Tableau Measures and Calculated Fields

### [1] Total Sales — Existing Aggregation

~~~tableau
SUM([Sales])
~~~

**Expected full-source result: 14,915,600.82**

Used as:

- Horizontal axis of the Profit vs Sales scatter plot.
- Angle and absolute value label in the regional sales pie chart.

The result is computed in the current filter context and level of detail.

### [2] Total Profit — Existing Aggregation

~~~tableau
SUM([Profit])
~~~

**Expected full-source result: 1,521,767.96**

Used as the vertical measure in the scatter plot and as the base aggregation for profit composition in the stacked chart.

The measure retains negative line-level Profit values.

### [3] Total Order Quantity — Existing Aggregation

~~~tableau
SUM([Order Quantity])
~~~

**Expected full-source result: 214,777 units**

This is the sum of ordered quantities across all order lines. It is not the number of distinct orders.

The line chart evaluates the aggregation at the month-of-year level.

### [4] Month of Order Date — Existing Date-Part Level

The chart uses Tableau's discrete month date part, equivalent to:

~~~tableau
MONTH([Order Date])
~~~

The result is a month number from 1 to 12. Tableau displays corresponding month names.

This grouping combines records with the same month across different years.

### [5] Profit Percentage — Existing Quick Table Calculation

Conceptual equivalent of Tableau's saved Percent of Total calculation:

~~~tableau
SUM([Profit]) / TOTAL(SUM([Profit]))
~~~

The stacked column worksheet stores a Percent of Total table calculation with Columns ordering.

For the intended regional composition view:

- Region defines the regional partition.
- Customer Segment contributes the individual marks in that region.
- Denominator is the summed profit of the relevant regional partition.
- Each segment is expressed as a percentage of the regional result.

For example, Central Corporate profit is 196,081.32, while total Central profit is 481,891.24.

~~~text
Central Corporate profit share
= 196,081.32 / 481,891.24
= 40.69%
~~~

The saved worksheet thumbnail confirms this within-region interpretation for the visible Central and East bars. When modifying the view, verify the Compute Using settings rather than assuming the same calculation partition.

Under filters, the denominator may change. If a region's total profit is zero or negative, percentage-of-profit interpretation requires additional care.

### [6] Sales Contribution Percentage — Existing Quick Table Calculation

Conceptual equivalent of the saved Percent of Total Sales calculation:

~~~tableau
SUM([Sales]) / TOTAL(SUM([Sales]))
~~~

The Pie Chart stores a Percent of Total table calculation with Rows ordering. Region is the categorical mark dimension.

For the full dataset, Central sales contribution is:

~~~text
4,699,167.25 / 14,915,600.82 = 31.51%
~~~

Format the measure as a percentage. When a filter restricts included regions or order lines, percentages describe the current visible calculation partition, not necessarily the original full-source total.

### [7] Grouping based on Unit Price — Original Calculated Field

~~~tableau
IF [Unit Price] <= 2500 THEN 'A'
ELSEIF [Unit Price] <= 5000 THEN 'B'
ELSE 'C'
END
~~~

The calculated dimension categorizes records for shared filtering. Its expected full-source group distribution is:

| Price group | Order lines | Sales | Profit |
|---|---:|---:|---:|
| A | 8,372 | 14,399,528.70 | 1,644,774.62 |
| B | 20 | 260,768.15 | -105,235.39 |
| C | 7 | 255,303.97 | -17,771.27 |
| **Total** | **8,399** | **14,915,600.82** | **1,521,767.96** |

Most records are in Group A. Groups B and C are net loss-making in the supplied sample, but have much smaller record counts. Differences do not prove that unit price alone explains profitability.

### Additional Tableau Calculations (Suggested Extensions)

The following expressions are useful additions for future KPI cards and analysis. They are not separately defined measures in the submitted workbook.

#### A. Overall Profit Margin

~~~tableau
IF SUM([Sales]) <> 0 THEN
    SUM([Profit]) / SUM([Sales])
END
~~~

**Expected full-source result: 10.20%**

This is the aggregate profit-to-sales ratio, not an unweighted average of row-level margins.

#### B. Distinct Order Count

~~~tableau
COUNTD([Order ID])
~~~

**Expected full-source result: 5,496**

#### C. Order-Line Count

~~~tableau
COUNT([Row ID])
~~~

**Expected full-source result: 8,399**

#### D. Distinct Customer Names

~~~tableau
COUNTD([Customer Name])
~~~

**Expected full-source result: 795**

This counts distinct recorded names rather than independently verified unique people.

#### E. Loss-Making Order-Line Count

~~~tableau
COUNT(IF [Profit] < 0 THEN [Row ID] END)
~~~

**Expected full-source result: 4,264**

This counts individual loss-making order lines, not distinct orders with a negative net profit.

#### F. Fixed Full-Dataset Sales Reference

~~~tableau
{ FIXED : SUM([Sales]) }
~~~

This is a suggested level-of-detail reference for comparisons to total sales. Tableau filter order matters: extract, data-source and context filters can affect a FIXED calculation. Ordinary dimension filters do not necessarily have the same effect. Use an explicitly intended denominator when displaying sales shares.

## Dashboard Visualizations

The four chart configurations below were verified from the submitted Tableau workbook. Numerical insights are derived from the supplied Excel source, assuming the original full data is included in the extract.

### [1] Profit vs Sales

**Worksheet:** Scatter Plot

**Visual type:** Scatter plot

| Tableau shelf / encoding | Field |
|---|---|
| Columns / X-axis | SUM(Sales) |
| Rows / Y-axis | SUM(Profit) |
| Detail | Customer Name |
| Marks | Automatic scatter marks |

Each mark represents the aggregate Sales and Profit of a recorded customer name within the current selection. Customer Segment and Region are not independent mark encodings in this chart, but can affect it through dashboard filter actions.

**Purpose:** Examine the association between sales and profitability and identify customer-name-level outliers.

**Key insights from the full dataset:**

- 795 distinct customer-name groups.
- 225 groups have negative aggregate profit.
- Highest aggregated sales among groups: 117,124.44.
- Highest aggregated profit among groups: 34,005.45.
- Lowest group profit: -14,154.29.

The highest-sales and highest-profit group need not be the same group. The dataset shows that higher sales do not guarantee higher profitability.

Selecting a mark is configured to initiate a Customer Name-based selection action. The action is defined in the workbook, but no persisted worksheet target filter for Action 1 was present in the inspected chart filters, so universal cross-filtering from this view is not claimed.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/85dc38ef-8cfa-4b32-a4d4-ac6e758977d3" />

### [2] Profit % by Region & Customer Segments

**Worksheet:** Bar Chart

**Visual type:** 100% stacked vertical column chart

| Tableau shelf / encoding | Field |
|---|---|
| Columns | Region |
| Rows | SUM(Profit), Percent of Total |
| Color | Customer Segment |
| Labels | Customer Segment and percentage profit |

The chart compares profit composition rather than absolute regional totals.

| Region | Consumer | Corporate | Home Office | Small Business |
|---|---:|---:|---:|---:|
| Central | 10.08% | 40.69% | 29.62% | 19.61% |
| East | 13.46% | 36.66% | 26.18% | 23.70% |
| South | 31.10% | 39.77% | 16.57% | 12.56% |
| West | 21.77% | 39.77% | 7.48% | 30.98% |

The values are each customer segment's share of the total profit within its region. Percentages may differ from exactly 100% because of rounding.

**Purpose:** Understand the relative contribution of customer segments to profit within each region.

**Key insights:**

- Corporate contributes the highest profit share within every region.
- Consumer contributes 31.10% of South's profit, compared with 10.08% in Central.
- Home Office contributes 29.62% of Central's profit but only 7.48% of West's profit.

The chart supports mark selection by Region and Customer Segment. Related views contain action filters for these fields.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a88a2191-bd9d-4f9a-aa4e-f23650e5ab1d" />

### [3] Sales and % Sales Contribution by Each Region

**Worksheet:** Pie Chart

**Visual type:** Pie chart

| Tableau shelf / encoding | Field |
|---|---|
| Marks | Pie |
| Color | Region |
| Angle | SUM(Sales) |
| Labels | Region, SUM(Sales), Percent of Total Sales |

| Region | Total sales | Sales contribution |
|---|---:|---:|
| Central | 4,699,167.25 | 31.51% |
| East | 3,416,466.47 | 22.91% |
| South | 3,150,219.36 | 21.12% |
| West | 3,649,747.75 | 24.47% |
| **Total** | **14,915,600.82** | **100.00%** |

**Purpose:** Identify how overall Sales is distributed across the four geographical regions.

**Key insight:** Central has the largest sales share, followed by West, East and South.

The percentage labels represent the current table-calculation result, while slice angles are driven by the absolute SUM(Sales). Independently rounded shares may sum to 100.01%.

Selecting a slice applies a Region-based filter action to related views.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ef2e07a5-7639-42ae-94ba-a3aaba53b2d7" />

### [4] Order Quantity by Month

**Worksheet:** Line Chart

**Visual type:** Line chart with markers

| Tableau shelf / encoding | Field |
|---|---|
| Columns / X-axis | MONTH(Order Date), discrete month-of-year |
| Rows / Y-axis | SUM(Order Quantity) |
| Labels | SUM(Order Quantity) |
| Interactivity | Unit Price Group filter and mark-selection action |

| Month | Total order quantity |
|---|---:|
| January | 17,952 |
| February | 16,602 |
| March | 17,264 |
| April | 17,270 |
| May | 21,273 |
| June | 16,534 |
| July | 17,929 |
| August | 18,067 |
| September | 19,116 |
| October | 18,278 |
| November | 16,251 |
| December | 18,241 |
| **Total** | **214,777** |

**Purpose:** Compare the accumulated order quantity associated with each calendar month across the four-year source period.

**Key insights:**

- May records the highest aggregated order quantity: 21,273 units.
- November records the lowest aggregated quantity: 16,251 units.
- September has the second-highest total quantity: 19,116 units.

The chart combines same-named months from 2009–2012. It can help explore month-of-year patterns, but does not independently establish recurring seasonality or a chronological trend over 48 months.

Selecting a month can apply a corresponding MONTH(Order Date) action filter to related charts.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ff1eda67-0ea3-4c44-b93a-6604f9336fb1" />

## Dashboard Interactivity

### 1. Shared Unit Price Group Filter

The dashboard contains a dropdown filter based on the original calculated field Grouping based on Unit Price. The saved shared view includes all groups by default.

The field offers A, B and C price classifications. The saved dashboard filter card references the Line Chart, while the data-source-level shared filter is represented in the workbook's shared-view metadata.

The dropdown is intended to allow filtered exploration by price band; actual refresh and target behavior should be checked directly in Tableau.

### 2. Selection-Based Filter Actions

| Action | Source worksheet | Selected fields |
|---|---|---|
| Filter 1 | Scatter Plot | Customer Name |
| Filter 2 | Bar Chart | Customer Segment and Region |
| Filter 3 | Pie Chart | Region |
| Filter 4 | Line Chart | Month of Order Date |

All four generated actions activate on selection, reference Dashboard 1 and use available source fields.

The persisted target-filter definitions indicate the following:

| Source action | Target worksheets with saved action filter |
|---|---|
| Bar Chart | Line Chart, Pie Chart, Scatter Plot |
| Pie Chart | Bar Chart, Line Chart, Scatter Plot |
| Line Chart | Bar Chart, Pie Chart, Scatter Plot |
| Scatter Plot | Customer Name action is defined; persisted target worksheet filters were not identified |

This distinction avoids overstating synchrony for the Scatter Plot's action. Live execution of all four actions should be verified when opening Tableau Desktop.

Example exploration:

1. Select the Central region on the pie chart.
2. Examine related profit composition, customer-name sales/profit and monthly order quantity.
3. Select a customer-segment/region mark or month to explore a narrower set.
4. Apply the unit-price grouping filter for additional segmentation.
5. Clear selections to restore a broader view.

## Dashboard Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/cd14ab26-7c19-4587-9c65-28f5f62c37bc" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3e9edb24-ff60-4e7b-bb26-fa86ccf044d8" />

## Insights

All following metrics describe the supplied source Orders records in their unfiltered state, rather than a direct query of the Hyper extract.

### [1] Key Sales and Profit Metrics

| Metric | Result |
|---|---:|
| Total Sales | 14,915,600.82 |
| Total Profit | 1,521,767.96 |
| Overall Profit Margin | 10.20% |
| Total Order Quantity | 214,777 |
| Distinct Orders | 5,496 |
| Order-Line Records | 8,399 |
| Distinct Customer Names | 795 |

The project compares positive aggregate profit with customer-name-level losses and individual negative-profit order lines.

### [2] Regional Performance

| Region | Sales | Profit | Profit margin |
|---|---:|---:|---:|
| Central | 4,699,167.25 | 481,891.24 | 10.25% |
| East | 3,416,466.47 | 317,852.04 | 9.30% |
| South | 3,150,219.36 | 422,507.11 | 13.41% |
| West | 3,649,747.75 | 299,517.56 | 8.21% |

Central leads total sales and total profit. South has the strongest aggregate profit margin, whereas West records the lowest margin despite ranking second in sales.

### [3] Customer Segment Performance

| Customer segment | Sales | Profit | Profit margin |
|---|---:|---:|---:|
| Consumer | 3,063,611.08 | 287,959.98 | 9.40% |
| Corporate | 5,498,904.88 | 599,745.92 | 10.91% |
| Home Office | 3,564,763.87 | 318,354.10 | 8.93% |
| Small Business | 2,788,320.99 | 315,707.96 | 11.32% |

Corporate contributes the highest total revenue and profit. Small Business has the strongest aggregate margin despite the lowest sales among the four segments.

### [4] Unit Price Performance

Group A accounts for 8,372 of the 8,399 order lines, or around 99.68%.

Groups B and C contain only 20 and seven order lines respectively. Both report negative aggregate profit.

Investigating product mix, discount, shipping cost and other fields would be needed to determine why higher-price groups are loss-making. The dashboard alone does not establish a cause.

### [5] Monthly Order Quantity

May has the highest observed aggregated month-of-year quantity. November has the lowest.

A future chronological view using YEAR(Order Date) and MONTH(Order Date), or a continuous month date axis, would allow year-specific comparisons and better investigation of changes over time.

## How to Use the Dashboard

1. Open the packaged workbook in Tableau Desktop.
2. Navigate to Dashboard 1.
3. Select one of the Unit Price Group dropdown values to explore that price range.
4. Click marks on the stacked chart, regional sales pie chart or quantity line chart to apply the configured filter actions.
5. Clear mark selections to restore broader data.
6. Navigate to individual worksheets to examine their dimensions, measures and table calculations.
7. If refreshing the data, update the Excel connection to the supplied source workbook and refresh the Hyper extract.
8. Verify that source totals, filter actions and percent-of-total addressing match the intended behavior.

## Skills Demonstrated

- Excel-to-Tableau data integration
- Hyper extract use
- Data profiling and source reconciliation
- Table calculations and percent-of-total analysis
- Row-level IF / ELSEIF / ELSE calculated fields
- Month-of-year aggregation
- Customer-level scatter-plot analysis
- Stacked column and pie visualizations
- Line chart creation and labeling
- Dashboard composition and formatting
- Shared filters and generated selection-based actions
- Sales, profitability and order-quantity interpretation

## Future Enhancements

- Add KPI cards for total sales, total profit, profit margin and distinct order count.
- Add a year filter and continuous chronological monthly trend.
- Verify the Scatter Plot filter-action target worksheets.
- Add product category and sub-category filters.
- Include sales and profit margin together when comparing price groups.
- Add tooltip explanations of the percentage denominator and order-line granularity.
- Correct the dashboard title spelling.
- Add return analysis only after relating Returns to the Orders data at a suitable order-level grain.

These are proposed improvements, not features already present in the submitted workbook.

## Repository Structure

~~~text
Profit-and-Sales-Analysis-Tableau/
├── README.md
├── Profit and Sales Analysis Dashboard - 1.twbx
├── Sample+-+Superstore+Sales+(Excel).xls
└── Screenshots/
    └── Profit_and_Sales_Analysis_Dashboard.png
~~~

## Conclusion

The Profit and Sales Analysis Dashboard demonstrates how Tableau can transform Superstore order-line data into an interactive business analytics report.

By combining four complementary views, a price-group calculated dimension, percent-of-total calculations, a Hyper extract and four generated filter actions, the dashboard supports analysis of regional sales, customer-segment profitability, customer-name-level sales/profit relationships and month-of-year order quantities.

The analysis distinguishes absolute values from percentages and supports exploratory comparisons across multiple business dimensions.

---

**Author:** Preetham Chinthakindi

**Tools:** Tableau | Microsoft Excel | Tableau Hyper | Calculated Fields | Interactive Dashboards

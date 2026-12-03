# Smart College Canteen Demand Forecasting

**Smart College Canteen Demand Forecasting and Food Inventory
Optimization Using Business Intelligence and Predictive Analytics**

A group capstone project for **Data Analysis with Power BI & KNIME
(SECSE001)**, MCA (CORE), Semester 1, K.R. Mangalam University.

## Project Team

  Team member          Roll number
  ------------------ -------------
  Aditya Kataria        2601560012
  Bharat Phalswal       2601560013
  Himanshu Chauhan      2601560020
  Navrang Sharma        2601560043

**Submitted to:** Dr Ritu Devi

## Project Overview

This project uses business intelligence and predictive analytics to
study food-demand patterns and demonstrate how historical demand
information can support canteen preparation and procurement planning.

The analysis is based on the public **Genpact Food Demand Forecasting**
dataset. The source data contains order records, meal information and
fulfilment-centre information. The three tables are integrated into an
analytical dataset containing **456,548 rows and 15 columns**.

The project uses:

-   **KNIME Analytics Platform** for data integration, data-quality
    checks, exploratory analysis, reusable workflow components, Decision
    Tree classification and k-Means clustering.
-   **Microsoft Power BI Desktop** for interactive dashboards, DAX
    measures and a 10-point weekly demand forecast.

> **Data limitation:** The public dataset is not a record of this team's
> actual college canteen. It does not contain inventory balances,
> ingredient quantities, food-waste measurements or stock-out records.
> Therefore, this project demonstrates demand-based planning insights;
> it does not claim measured inventory savings or food-waste reduction.
> The `week` field is a sequential week index, not a calendar date.

## Business Questions

1.  Which meals/categories and fulfilment centres have the highest
    demand, and what demand should be expected in upcoming weeks?
2.  How do checkout price, base price, email promotions and homepage
    featuring relate to demand?
3.  Can records be grouped into demand patterns that may support food
    preparation and procurement planning?

## Dataset

Source repository: https://github.com/vinay-jaju/Food-Demand-Forecasting

  Source file                         Rows   Columns Purpose
  ------------------------------ --------- --------- ------------------------------
  `train.csv`                      456,548         9 Historical order records
  `meal_info.csv`                       51         3 Meal category and cuisine
  `fulfilment_center_info.csv`          77         5 Fulfilment-centre attributes

The join keys are `center_id` (orders to fulfilment-centre information)
and `meal_id` (orders to meal information).

## Project Work and Results

### KNIME

-   Imported the three source CSV files.
-   Joined order records with fulfilment-centre and meal information.
-   Inspected missing values and NaNs; the inspected merged table showed
    zero missing values and zero NaNs.
-   Ran a duplicate-row check; the configured output retained 456,548
    rows.
-   Created weekly, category-level and meal-level aggregations.
-   Performed descriptive statistics and numeric correlation analysis.
-   Created a reusable component named **Weekly Demand Analysis**.
-   Built a Decision Tree classification workflow and evaluated it with
    the Scorer.
-   Applied normalisation and k-Means clustering with three clusters.
-   Exported the workflow as a `.knwf` file.

### Decision Tree evaluation

The recorded Scorer result showed:

-   **Accuracy:** 74.524%
-   **Error rate:** 25.476%
-   **Correct classifications:** 102,070
-   **Incorrect classifications:** 34,892
-   **Cohen's kappa:** 0.618

The confusion matrix and class-level statistics are included in the
project report/evidence. Interpret these results in the context of the
demand-class definition and selected predictor columns.

### k-Means clustering

  Cluster             Records      Share
  ------------- ------------- ----------
  `cluster_0`         148,171     32.45%
  `cluster_1`         252,004     55.20%
  `cluster_2`          56,373     12.35%
  **Total**       **456,548**   **100%**

The captured cluster summary showed mean **normalised** `num_orders`
values of `-0.374`, `-0.118` and `1.510` for `cluster_0`, `cluster_1`
and `cluster_2`, respectively. These are standardised relative values,
not raw order quantities.

### Power BI

The Power BI report contains two pages:

1.  **Food Demand Overview** --- demand KPIs, weekly demand trend,
    category, cuisine, fulfilment-centre type and promotion views, with
    slicers.
2.  **Pricing & Operational Insights** --- meal-level price/demand
    scatter plot, promotion comparison, KPI cards and slicers.

A 10-point forecast was applied to the weekly demand trend with
automatic seasonality and a 95% confidence interval. Since `week` is a
sequential index, the forecast represents the next ten weekly periods.

## DAX Measures

``` dax
Total Orders = SUM(FoodDemand_Clean[num_orders])

Average Orders = AVERAGE(FoodDemand_Clean[num_orders])

Total Meals = DISTINCTCOUNT(FoodDemand_Clean[meal_id])

Average Checkout Price = AVERAGE(FoodDemand_Clean[checkout_price])

Total Centres = DISTINCTCOUNT(FoodDemand_Clean[center_id])
```

## Repository Structure

Organise the repository using this structure:

``` text
Smart-College-Canteen-Demand-Forecasting/
│
├── README.md
├── PowerBI/
│   └── Food_Demand_Forecasting.pbix
├── KNIME/
│   └── Food_Demand_Analysis.knwf
├── Dataset/
│   ├── food_demand_cleaned.csv
│   └── README.md
├── Report/
│   └── Smart_College_Canteen_Capstone_Report_Final_Layout_Corrected.pdf
├── Documentation/
│   └── Smart_College_Canteen_Capstone_Report_Final_Layout_Corrected.docx
└── Evidence/
    ├── PowerBI/
    └── KNIME/
```

Add only the final, useful screenshots to `Evidence`; avoid uploading
duplicate or unrelated captures.

## How to Open the Project

### Power BI

1.  Install Microsoft Power BI Desktop.
2.  Open `PowerBI/Food_Demand_Forecasting.pbix`.
3.  If Power BI reports a missing source-file path, update the data
    source to the location of the cleaned dataset or original source
    files used by the report.
4.  Refresh the data if required.

### KNIME

1.  Install KNIME Analytics Platform.
2.  Import/open `KNIME/Food_Demand_Analysis.knwf`.
3.  Check that the CSV Reader nodes point to the dataset files on the
    local computer.
4.  Execute the workflow if the local input paths have been updated.

Local file paths are machine-specific and may need to be changed after
cloning this repository.

## Recommendations and Future Scope

-   Use category and meal-level demand patterns to guide menu monitoring
    and preparation planning.
-   Compare promotion-related demand carefully; association does not
    prove that a promotion caused a change in orders.
-   Collect actual campus point-of-sale transactions, stock-on-hand,
    ingredient recipes, purchase lead times, wastage and stock-out data.
-   Add academic calendars, campus events and weather data where
    available.
-   Re-evaluate forecast and classification performance as new
    campus-specific data becomes available.

## Team Contributions

The project was completed collaboratively by the four listed team
members. Add each member's specific contribution here before final
submission, based on the work each person actually completed.

## Academic Use

Prepared as a group capstone project for **Data Analysis with Power BI &
KNIME (SECSE001)**, MCA (CORE), Semester 1, K.R. Mangalam University.

## References

-   Genpact Food Demand Forecasting dataset:
    https://github.com/vinay-jaju/Food-Demand-Forecasting
-   KNIME Analytics Platform documentation: https://docs.knime.com/
-   Microsoft Power BI documentation:
    https://learn.microsoft.com/power-bi/
-   Microsoft DAX documentation: https://learn.microsoft.com/dax/

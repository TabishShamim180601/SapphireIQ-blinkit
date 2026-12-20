Blinkit sales dashboard
Student: Tabish Shamim | Tools used: PowerBi

1. Project overview
The dashboard is prepared from Blinkit sales data by Ram for the management team.

2. Dataset
The BlinkIT Grocery dataset consisted of 8,523 rows and 12 original columns, covering 1,559 unique products, 16 product categories, 10 outlets and 4 outlet types. Each record represented a product associated with a particular outlet and contained information about product characteristics, outlet characteristics, sales and customer ratings.

3. Data preparation
- Missing Values and Duplicates: A total of 1,463 missing item weight values were identified and retained to avoid introducing artificial data. No duplicate records were found, and all 8,523 records were preserved.

- Data Cleaning and Standardization: Appropriate data types were assigned to all columns, unnecessary spaces and non-printable characters were removed, and inconsistent fat content labels were standardized into Low Fat and Regular categories.

- Outlier Detection and Feature Creation: The Interquartile Range (IQR) method was applied to identify unusual values, while zero visibility values were flagged for further investigation. Additional fields, including Weight Status, Cleaned Fat Content, outlier indicators, Rating Category, Weight Category, Sales Category, Visibility Status, Sales (bins) and Index, were created to support data quality assessment and exploratory analysis.

4. KPI definitions
 - Total Sales =
SUM('BlinkIT'[Sales])


 - Average Sales =
AVERAGE('BlinkIT'[Sales])


 - Average Rating =
AVERAGE('BlinkIT'[Rating])


 - Total Records =
COUNTROWS('BlinkIT')


 - Total Products =
DISTINCTCOUNT('BlinkIT'[Item Identifier])


 - Total Outlets =
DISTINCTCOUNT('BlinkIT'[Outlet Identifier])


 - Total Categories =
DISTINCTCOUNT('BlinkIT'[Item Type])


 - Average Weight =
AVERAGE('BlinkIT'[Item Weight])


 - Average Visibility =
AVERAGE('BlinkIT'[Item Visibility])


 - Average Sales per Outlet =
DIVIDE(
    [Total Sales],
    [Total Outlets],
    0
)


 - Sales Contribution % =
DIVIDE(
    [Total Sales],
    CALCULATE(
        [Total Sales],
        ALLSELECTED('BlinkIT')
    ),
    0
)


 - Missing Weight Count =
COALESCE(
    COUNTBLANK('BlinkIT'[Item Weight]),
    0
)


 - Missing Weight % =
DIVIDE(
    [Missing Weight Count],
    [Total Records],
    0
)


 - Duplicate Records =
COUNTROWS('BlinkIT') -
COUNTROWS(
    SUMMARIZE(
        'BlinkIT',
        'BlinkIT'[Item Fat Content],
        'BlinkIT'[Item Identifier],
        'BlinkIT'[Item Type],
        'BlinkIT'[Outlet Establishment Year],
        'BlinkIT'[Outlet Identifier],
        'BlinkIT'[Outlet Location Type],
        'BlinkIT'[Outlet Size],
        'BlinkIT'[Outlet Type],
        'BlinkIT'[Item Visibility],
        'BlinkIT'[Item Weight],
        'BlinkIT'[Sales],
        'BlinkIT'[Rating]
    )
)


 - Zero Visibility Count =
COALESCE(
    CALCULATE(
        COUNTROWS('BlinkIT'),
        'BlinkIT'[Item Visibility] == 0
    ),
    0
)


 - Visibility Outlier Count =
COALESCE(
    CALCULATE(
        COUNTROWS('BlinkIT'),
        'BlinkIT'[Visibility Outlier] = "Outlier"
    ),
    0
)


 - Rating Outlier Count =
COALESCE(
    CALCULATE(
        COUNTROWS('BlinkIT'),
        'BlinkIT'[Rating Outlier] = "Outlier"
    ),
    0
)


 - Sales Outlier Count =
COALESCE(
    CALCULATE(
        COUNTROWS('BlinkIT'),
        'BlinkIT'[Sales Outlier] = "Outlier"
    ),
    0
)


 - Weight Outlier Count =
COALESCE(
    CALCULATE(
        COUNTROWS('BlinkIT'),
        'BlinkIT'[Weight Outlier] = "Outlier"
    ),
    0
)


 - Visibility Sales Correlation =
VAR T =
    FILTER(
        'BlinkIT',
        NOT ISBLANK('BlinkIT'[Item Visibility])
        && NOT ISBLANK('BlinkIT'[Sales])
    )
VAR MeanX =
    AVERAGEX(T, 'BlinkIT'[Item Visibility])
VAR MeanY =
    AVERAGEX(T, 'BlinkIT'[Sales])
VAR Numerator =
    SUMX(
        T,
        ('BlinkIT'[Item Visibility] - MeanX)
        * ('BlinkIT'[Sales] - MeanY)
    )
VAR Denominator =
    SQRT(
        SUMX(
            T,
            POWER('BlinkIT'[Item Visibility] - MeanX, 2)
        )
        *
        SUMX(
            T,
            POWER('BlinkIT'[Sales] - MeanY, 2)
        )
    )
RETURN
    DIVIDE(Numerator, Denominator)


 - Weight Sales Correlation =
VAR T =
    FILTER(
        'BlinkIT',
        NOT ISBLANK('BlinkIT'[Item Weight])
        && NOT ISBLANK('BlinkIT'[Sales])
    )
VAR MeanX =
    AVERAGEX(T, 'BlinkIT'[Item Weight])
VAR MeanY =
    AVERAGEX(T, 'BlinkIT'[Sales])
VAR Numerator =
    SUMX(
        T,
        ('BlinkIT'[Item Weight] - MeanX)
        * ('BlinkIT'[Sales] - MeanY)
    )
VAR Denominator =
    SQRT(
        SUMX(
            T,
            POWER('BlinkIT'[Item Weight] - MeanX, 2)
        )
        *
        SUMX(
            T,
            POWER('BlinkIT'[Sales] - MeanY, 2)
        )
    )
RETURN
    DIVIDE(Numerator, Denominator)


 - Rating Sales Correlation =
VAR T =
    FILTER(
        'BlinkIT',
        NOT ISBLANK('BlinkIT'[Rating])
        && NOT ISBLANK('BlinkIT'[Sales])
    )
VAR MeanX =
    AVERAGEX(T, 'BlinkIT'[Rating])
VAR MeanY =
    AVERAGEX(T, 'BlinkIT'[Sales])
VAR Numerator =
    SUMX(
        T,
        ('BlinkIT'[Rating] - MeanX)
        * ('BlinkIT'[Sales] - MeanY)
    )
VAR Denominator =
    SQRT(
        SUMX(
            T,
            POWER('BlinkIT'[Rating] - MeanX, 2)
        )
        *
        SUMX(
            T,
            POWER('BlinkIT'[Sales] - MeanY, 2)
        )
    )
RETURN
    DIVIDE(Numerator, Denominator)


 - Establishment Year Sales Correlation =
VAR T =
    FILTER(
        'BlinkIT',
        NOT ISBLANK('BlinkIT'[Outlet Establishment Year])
        && NOT ISBLANK('BlinkIT'[Sales])
    )
VAR MeanX =
    AVERAGEX(T, 'BlinkIT'[Outlet Establishment Year])
VAR MeanY =
    AVERAGEX(T, 'BlinkIT'[Sales])
VAR Numerator =
    SUMX(
        T,
        ('BlinkIT'[Outlet Establishment Year] - MeanX)
        * ('BlinkIT'[Sales] - MeanY)
    )
VAR Denominator =
    SQRT(
        SUMX(
            T,
            POWER(
                'BlinkIT'[Outlet Establishment Year] - MeanX,
                2
            )
        )
        *
        SUMX(
            T,
            POWER('BlinkIT'[Sales] - MeanY, 2)
        )
    )
RETURN
    DIVIDE(Numerator, Denominator)


 - Product Performance =
VAR Benchmark =
    CALCULATE(
        [Average Sales],
        ALLSELECTED('BlinkIT'[Item Identifier])
    )
RETURN
    IF(
        [Average Sales] >= Benchmark,
        "High Performing",
        "Low Performing"
    )


 - Outlet Performance =
VAR Benchmark =
    CALCULATE(
        [Average Sales],
        ALLSELECTED('BlinkIT'[Outlet Identifier])
    )
RETURN
    IF(
        [Average Sales] >= Benchmark,
        "High Performing",
        "Low Performing"
    )


 - Correlation Factors =
DATATABLE(
    "Factor", STRING,
    {
        {"Item Visibility"},
        {"Item Weight"},
        {"Rating"},
        {"Outlet Establishment Year"}
    }
)


 - Correlation Value =
SWITCH(
    SELECTEDVALUE('Correlation Factors'[Factor]),
    "Item Visibility",
        [Visibility Sales Correlation],
    "Item Weight",
        [Weight Sales Correlation],
    "Rating",
        [Rating Sales Correlation],
    "Outlet Establishment Year",
        [Establishment Year Sales Correlation],
    BLANK()
)

5. Dashboard preview
<img width="506" height="287" alt="dashboard1" src="https://github.com/user-attachments/assets/63235fef-b544-4401-90fb-821b9d547c5a" />

<img width="508" height="289" alt="dashboard2" src="https://github.com/user-attachments/assets/a7d859f9-b2d8-49ab-a720-3bdabfebebb7" />

<img width="508" height="286" alt="dashboard3" src="https://github.com/user-attachments/assets/ca29fbfe-3dcd-4dcc-88fd-40958015cdc0" />

<img width="506" height="287" alt="dashboard4" src="https://github.com/user-attachments/assets/d130b836-2a29-4997-8141-f2e5e64f978f" />

6. Key findings
- Overall Sales Performance: BlinkIT generated total sales of 1,201,681.49, with average sales of 140.99 per record and an average customer rating of 3.97 across 1,559 unique products and 10 outlets.

- Product and Outlet Performance: Fruits and Vegetables and Snack Foods generated the highest sales among product categories, while Tier 3 locations contributed the highest total sales among outlet location types.

- Factors Influencing Sales: Item visibility, item weight, customer ratings and outlet establishment year exhibited negligible linear correlations with sales. This indicated that these factors individually had limited linear association with sales performance, highlighting the need to investigate other potential sales drivers.
7. Recommendations
- Optimize Inventory and Product Assortment: The business should prioritize inventory availability, shelf space and promotional activities for Fruits and Vegetables and Snack Foods. This recommendation was supported by the finding that these categories generated the highest total sales.

- Prioritize Investment in Tier 3 Locations: The business should evaluate opportunities to expand operations, improve inventory availability and strengthen distribution in Tier 3 locations. This recommendation was supported by the finding that Tier 3 locations generated the highest total sales. Profitability and operating costs should be assessed before expansion.

- Investigate Additional Sales Drivers: The business should collect and analyze information on pricing, discounts, customer demand and purchasing behaviour to identify more effective sales strategies. This recommendation was supported by the finding that item visibility, item weight, customer ratings and outlet establishment year exhibited negligible linear correlations with sales.

8. How to use the dashboard
 - The dashboard consists of four interactive pages: Business Overview (answers tasks 1.1 to 1.4), Data Quality Analysis (answers tasks 2.1 to 2.4), Exploratory Data Analysis (answers tasks 3.1 to 3.4) and Business Insights (answers task 4.1 to 4.4). The slicers allow data to be filtered by product category, fat content, outlet type, outlet size and outlet location, enabling the relevant charts, KPI cards and tables to update dynamically. Individual charts can be selected to explore specific data segments, while hovering over visuals displays additional information through tooltips. The page navigation buttons allow movement between dashboard pages, and the reset filters button restores the default dashboard view.

9. Limitations
- Missing and Unusual Values: The dataset contained 1,463 missing item weight values, 526 zero visibility values and several statistical outliers, which could have affected the accuracy and reliability of certain analyses.

- Absence of Historical Sales Data: The dataset contained outlet establishment years but lacked actual sales transaction dates, preventing the analysis of monthly and yearly sales trends, seasonal patterns and sales growth over time.

- Limited Business Information: The dataset lacked information on costs, profits, quantities sold, discounts and customer demographics, restricting profitability analysis, customer segmentation and the identification of other potential sales drivers.

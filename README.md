# Bytha Mall Sales and Marketing Performance Analysis

## 📚 Table of Content
* [Project Overview](project-overview)
* [Tools & Technologies](tools--technologies)
* [Dataset Overview](dataset-overview)
* [Introduction](introduction)
* [Problem Statement](problem-statement)
* [Business Objectives](business-objectves)
* [Business Questions](business-questions)
* [Data Preparation & Cleaning](data-preparation--cleaning)
* [Exploratory Analysis](exploratory-analysis)
* [Data Modeling (Power BI)](data-modeling-(power-bi))
* [The Dashboards](the-dashboards)
* [Dashboard 1 (Revenue & Campaign Overview)](dashboard-1-(revenue--campaign-overview))
* [Dashboard 2 (Customer Engagement & Segmentation)](dashboard-2-(customer-engagement--segmentation))
* [Dashboard 3 (Product Pairing & Household Insights)](dashboard-3-(product-pairing--household-insights))
* [Recommendation](recommendation)
* [Conclusion](conclusion)
* [Interactive Dashboard](interactive-dashboard)

### Project Overview
This project analyze Bytha Mall sales data to uncover trends in purchase behavior, demographics, campaign responses, and web interactions.
Using SQL for data exploration and PowerBi for cleaning, transformation and interactive visualization, the project turns raw transaction records into actionable business insights.

### Tools & Technologies
* SQL - (Views, RFM, Market Basket Analysis)
* PowerBI (Data cleaning, Transformation, Modeling, Visualization)

### Dataset Overview
Columns:
ID,	Year_Birth,	Education,	Marital_Status,	Income,	Kidhome,	Teenhome,	Dt_Customer,	Recency,	MntWines,	MntFruits,	MntMeatProducts,	MntFishProducts,
MntSweetProducts,	MntGoldProds,	NumDealsPurchases,	NumWebPurchases,	NumCatalogPurchases,	NumStorePurchases,	NumWebVisitsMonth,	AcceptedCmp3,
AcceptedCmp4,	AcceptedCmp5,	AcceptedCmp1,	AcceptedCmp2,	Complain,	Z_CostContact,	Z_Revenue,	Response.

Sample Overview
<img width="929" height="293" alt="Sample" src="https://github.com/user-attachments/assets/8cd280dc-5dd5-4086-8451-a53df28242d8" />

### Introduction
Bytha Mall is a large retail and ecommerce company that provides a wide range of consumer products, including wines, meats, fish, fruits, gold products, and sweets. 
The company leverages both physical and online channels to reach diverse customers, creating a rich dataset that captures purchase behavior, demographics, campaign
responses, and web interactions. With a growing customer base and increasing competition, Bytha Mall seeks to enhance customer understanding,improve marketing effectiveness,
and drive higher profitability through data-driven decision-making. This project delivers a threepage Power BI dashboard that analyzes customer behavior, campaign performance
and product affinities to inform marketing and merchandising decisions. This analysis aims to provide comprehensive insights into customer behavior, purchasing patterns, and
marketing campaign effectiveness using a dataset from a retail company. The dataset encompasses detailed information on customer demographics, such as age, education level,
marital status, household composition, and annual income. The analysis focuses on understanding key factors that influence customer spending and identifying segments based on
purchasing behavior.

### Problem Statement
Bytha Mall lacked a consolidated and actionable view of customer purchase behavior, campaign effectiveness and household purchasing patterns. Data was originally provided 
as a denormalized CSV which made analysis slow and error-prone. The business required a repeatable process to transform the data, segment customers, measure campaign 
performance, and surface product cross-sell opportunities.

### Business Objectives
* Deliver an interactive Power BI dashboard to monitor revenue, customer segments and campaign outcomes.
* Understand overall business performance
* Perform RFM segmentation to identify high-value and at-risk customers.
*  Measure marketing campaign effectiveness
*  Run Market Basket Analysis to uncover commonly co-purchased items for bundling opportunities.
*  Provide household-level insights (family size, presence of children) to tailor offers.
* Recommend data-driven marketing actions to improve retention and increase basket size.

### Business Questions
* Who are Bytha Mall’s most valuable customers, and how do their demographics (age, marital status, education, and income) influence spending behavior?
* Which product categories and combinations contribute the most to total revenue, and what cross-selling opportunities exist among them?
* How effective are current marketing campaigns in driving customer responses and purchases, and which segments respond best?
* What is the distribution of customers across loyalty segments (Champions, Loyal, At Risk, Hibernating), and how can retention be improved for high-value but inactive customers?
* Through which channels (Store, Web, Catalog, Deals) do customers prefer to purchase, and how can digital engagement be strengthened?
* How do household size and family composition affect total income and purchasing patterns, and what offers or bundles best appeal to these groups?

### Data Preparation & Cleaning
Data Dictionary
| Column| Meaning |
|-------| --------|
|ID |	Unique customer identifier |
|Year_Birth |	Customer’s year of birth |
|Education |	Education level (Graduation, PhD, Master, etc.) |
|Marital_Status |	Customer’s marital status (Married, Single, etc.) |
|Income |Household annual income |
|Kidhome |Number of small children in household |
|Teenhome |	Number of teenagers in household |
|Dt_Customer |	Date when the customer enrolled |
|Recency |Number of days since the last purchase |
|MntWines |	Amount spent on wines |
|MntFruits |	Amount spent on fruits |
|MntMeatProducts |	Amount spent on meat products |
|MntFishProduct	| Amount spent on fish products |
|MntSweetProducts |	Amount spent on sweets |
|MntGoldProducts |	Amount spent on gold products |
|NumDealsPurchases |	Number of purchases made with a discount |
|NumWebPurchases |	Number of purchases made on the website |
|NumCatalogPurchases |	Number of purchases made via catalog |
|NumStorePurchases |	Number of purchases made in store |
|NumWebVisitsMonth | 	Number of website visits in the last month |
|AcceptedCmp1 - AcceptedCmp5 |	Indicates if customer accepted previous campaign |
|Response |	Indicates if customer accepted most recent campaign |
|Complain |	if customer complained in last 2 years |
|Z_CostContact |	Constant contact cost (same for all)|
|Z_Revenue |	Constant revenue field (same for all) |

### Work split between SQL Server and Power BI:
* SQL Server: created analytical views, ran RFM scoring CTEs, and generated Market Basket pair results (Top 10). 
* Power BI: all data cleaning, handling missing values, calculated columns, date table, and additional modeling.

### Exploratory Analysis ( performed in SQL Server)
Only the following were implemented in SQL Server before importing to Power BI: creating views for core entities, RFM analysis (NTILE scoring), 
and Market Basket pair generation. The SQL views created:

vCustomers:
```SQL
CREATE OR ALTER VIEW vCustomers AS (
SELECT ID AS CustomerID,
       TRY_CAST(Year_Birth AS INT) AS Year_Birth,
       Education,
       Marital_Status,
       TRY_CAST(Income AS INT) AS Income,
       TRY_CAST(Kidhome AS INT) AS Kidhome,
       TRY_CAST(Teenhome AS INT) AS Teenhome,
       TRY_CAST(Dt_Customer AS DATE) AS Dt_Customer
FROM cleanedmarketing
);
```
vFactCustomerPurchase: 
```SQL
CREATE OR ALTER VIEW vFactCustomerPurchase AS (
SELECT
    ID AS CustomerID,
    TRY_CAST(Recency AS INT) AS Recency,
    TRY_CAST(MntWines AS INT) AS MntWines,
    TRY_CAST(MntFruits AS INT) AS MntFruits,
    TRY_CAST(MntMeatProducts AS INT) AS MntMeatProducts,
    TRY_CAST(MntFishProducts AS INT) AS MntFishProducts,
    TRY_CAST(MntSweetProducts AS INT) AS MntSweetProducts,
    TRY_CAST(MntGoldProds AS INT) AS MntGoldProds,
    TRY_CAST(NumDealsPurchases AS INT) AS NumDealsPurchases,
    TRY_CAST(NumWebPurchases AS INT) AS NumWebPurchases,
    TRY_CAST(NumCatalogPurchases AS INT) AS NumCatalogPurchases,
    TRY_CAST(NumStorePurchases AS INT) AS NumStorePurchases,
    TRY_CAST(NumWebVisitsMonth AS INT) AS NumWebVisitsMonth
FROM cleanedmarketing
);

vFact_CampaignResponse:
```SQL
CREATE VIEW vFact_CampaignResponse AS (
SELECT 
    ID AS CustomerID,
    CampaignID,
    Accepted
FROM (
    SELECT 
        ID,
        AcceptedCmp1,
        AcceptedCmp2,
        AcceptedCmp3,
        AcceptedCmp4,
        AcceptedCmp5,
        Response
    FROM cleanedmarketing
) AS p
UNPIVOT (
    Accepted FOR CampaignName IN (AcceptedCmp1, AcceptedCmp2, AcceptedCmp3, AcceptedCmp4, AcceptedCmp5, Response)
) AS unp
CROSS APPLY (
    SELECT 
        CASE 
            WHEN CampaignName = 'AcceptedCmp1' THEN 1
            WHEN CampaignName = 'AcceptedCmp2' THEN 2
            WHEN CampaignName = 'AcceptedCmp3' THEN 3
            WHEN CampaignName = 'AcceptedCmp4' THEN 4
            WHEN CampaignName = 'AcceptedCmp5' THEN 5
            WHEN CampaignName = 'Response' THEN 6
        END AS CampaignID
) AS c
);
```

vCampaign Table
```SQL
CREATE VIEW vCampaign AS (
SELECT 1 AS CampaignID, 'Cmp1' AS CampaignName
UNION ALL
SELECT 2, 'Cmp2'
UNION ALL
SELECT 3, 'Cmp3'
UNION ALL
SELECT 4, 'Cmp4'
UNION ALL
SELECT 5, 'Cmp5'
UNION ALL
SELECT 6, 'Response'
);
```
<img width="442" height="253" alt="bythadb" src="https://github.com/user-attachments/assets/2d7f40ad-ecf8-453c-9cd6-be1366fa3722" />


RFM Analysis
```SQL
WITH RFM_Info AS (
     SELECT CustomerID,
     Recency,
     SUM(NumDealsPurchases + NumWebPurchases + NumCatalogPurchases
         +NumStorePurchases) AS Frequency,
     SUM(MntWines + MntFruits + MntMeatProducts + 
        MntFishProducts + MntSweetProducts + MntGoldProds) AS TotalRevenue
FROM vFactCustomerPurchase
GROUP BY CustomerID,Recency
),
RFM_Score AS (
SELECT RFM_Info.CustomerID,
       RFM_Info.Recency,
       RFM_Info.Frequency,
       RFM_Info.TotalRevenue,
       NTILE(5) OVER(ORDER BY RFM_Info.Recency DESC) AS R_Score,
       NTILE(5) OVER(ORDER BY RFM_Info.Frequency) AS F_Score,
       NTILE(5) OVER(ORDER BY RFM_Info.TotalRevenue) AS M_Score
FROM RFM_Info
),
RFM AS (
SELECT CustomerID,
       Recency,
       Frequency,
       TotalRevenue,
       R_Score,
       F_Score,
       M_Score,
       CONCAT(R_Score,F_Score,M_Score) AS Recency_Frequency_Monetary_Score
FROM RFM_Score
),
RFM_Segement AS(
SELECT CustomerID,
       Recency,
       Frequency,
       TotalRevenue,
       R_Score,
       F_Score,
       M_Score,
       Recency_Frequency_Monetary_Score,
       CASE
        -- 1. Champions
            WHEN Recency_Frequency_Monetary_Score
                IN ('555', '554', '544', '545', '454', '455', '445') THEN 'Champions'
            
            -- 2. Loyal
            WHEN Recency_Frequency_Monetary_Score
		    IN ('543', '444', '435', '355', '354', '345', '344', '335') THEN 'Loyal'
            
            -- 3. Potential Loyalist
            WHEN  Recency_Frequency_Monetary_Score
                IN ('553', '551', '552', '541', '542', '533', '532', '531', '452', '451', '442', '441', '431', '453', '433', '432', '423', '353', '352', '351', '342', '341', '333', '323') THEN 'Potential Loyalist'
            
            -- 4. New Customers
            WHEN  Recency_Frequency_Monetary_Score
                IN ('512', '511', '422', '421', '412', '411', '311') THEN 'New Customers'
            
            -- 5. Promising
            WHEN Recency_Frequency_Monetary_Score  IN ('525', '524', '523', '522', '521', '515', '514', '513', '425', '424', '413', '414', '415', '315', '314', '313') THEN 'Promising'
            
            -- 6. Need Attention
            WHEN Recency_Frequency_Monetary_Score IN ('535', '534', '443', '434', '343', '334', '325', '324') THEN 'Need Attention'
            
            -- 7. About to Sleep
            WHEN Recency_Frequency_Monetary_Score  IN ('331', '321', '312', '221', '213', '231', '241', '251') THEN 'About to Sleep'
            
            -- 8. Cannot Lose Them But Losing
            WHEN Recency_Frequency_Monetary_Score IN ('155', '154', '144', '214', '215', '115', '114', '113') THEN 'Cannot Lose Them But Losing'
            
            -- 9. At Risk
            WHEN Recency_Frequency_Monetary_Score   IN ('255', '254', '245', '244', '253', '252', '243', '242', '235', '234', '225', '224', '153', '152', '145', '143', '142', '135', '134', '133', '125', '124') THEN 'At Risk'
            
            -- 10. Hibernating Customers
            WHEN Recency_Frequency_Monetary_Score IN ('332', '322', '233', '232', '223', '222', '132', '123', '122', '212', '211') THEN 'Hibernating Customers'
            
            -- 11. Lost Customers
            WHEN Recency_Frequency_Monetary_Score  IN ('111', '112', '121', '131', '141', '151') THEN 'Lost Customers'
            
            -- Default case for any unmatched scores
            ELSE 'Unclassified'
        END AS Customer_Segment
FROM RFM
)
SELECT 
       rs.CustomerID,
       rs.Recency,
       rs.Frequency,
       rs.TotalRevenue,
       rs.R_Score,
       rs.F_Score,
       rs.M_Score,
       rs.Recency_Frequency_Monetary_Score,
       rs.Customer_Segment
FROM RFM_Segement AS rs
ORDER BY rs.TotalRevenue DESC;
```

Product Pairing Analysis:
```SQL
WITH pairs AS (
    SELECT 
        a.Product AS ProductA,
        b.Product AS ProductB
    FROM vTransactions a
    JOIN vTransactions b
        ON a.CustomerID = b.CustomerID
       AND a.Product < b.Product 
)
SELECT TOP 10
    ProductA,
    ProductB,
    COUNT(*) AS PairCount
FROM pairs
GROUP BY ProductA, ProductB
ORDER BY PairCount DESC;
```

### Data Modeling (Power BI)
A star schema was implemented in Power BI. Key relationships (primary joins):
* vCustomer[CustomerID] → vFactCustomerPurchase[CustomerID] (1-to-many)
* vFactCustomerPurchase[CustomerID] → RFM_Analysis[CustomerID] (many-to-1)
* vFactCustomerPurchase[CustomerID] → vProducts[CustomerID] (many-to-1)
* vFactCustomerPurchase[CustomerID] → vFactPurchases[CustomerID] (many-to-1)
* vFact_CampaignResponse[CampaignID] → vCampaign[CampaignID] (many-to-1)
* DateTable[Date] → vFactCustomerPurchase[Dt_Customer] (1-to-many)
  
Additional tables created inside Power BI: vFactProduct, vFactPurchases.
<img width="646" height="323" alt="Bythadbb" src="https://github.com/user-attachments/assets/8fedfa6a-677a-4df3-8967-7fd150465e5c" />

### The Dashboards
![1](https://github.com/user-attachments/assets/ad8a9891-c9fb-4b97-8f36-863b2feedf65)
![2](https://github.com/user-attachments/assets/990f4ecf-15c2-4012-b4c4-92d468936d0e)
![3](https://github.com/user-attachments/assets/e7b22de8-aab1-48f8-8168-b0e518d5628e)
![4](https://github.com/user-attachments/assets/6c442afc-fc34-411d-a67a-7d3fcf118896)

### Dashboard 1 (Revenue & Campaign Overview)
#### Key Insights
1. Overall Business Performance
Total Revenue: $1.36M with 2,240 customers, showing a healthy customer base.
Average Spending per Customer:  $605.80, indicating moderate customer value but with room for growth through loyalty or upselling.
Campaign Response Rate: 7.45%
2. Total Revenue by Month (based on Dt_Customer): There’s a noticeable dip around June–July, followed by a peak between August–October. This Suggests possible seasonal
    trends (mid-year slump, end-year recovery).
3.  Total Revenue by Year:  2013 recorded the highest revenue ($715K) — almost double 2012 and 2014 combined. This Indicates that 2013 strategies,
   customer engagement, or product focus were highly effective. Also the decline in 2014 ($273K) needs exploration — maybe reduced marketing, fewer campaigns,
   or customer churn.
4. Total Revenue by Age Group: The 41–55 and 56–70 groups dominate ($495K and $488K respectively). There is very low engagement from younger (29–40) and
   older (71+) customers. The mall appeals mostly to middle-aged customers — possible due to product pricing, marketing channels, or product relevance
5. Total Revenue by Product: The top Performers:
*	Wines leads with $680.82K 
*	Meat Product follows at $373.97K.
Least Performing:
*	MntFruits ($58.92K)  
*	MntSweetProducts ($60.62K)
6. Campaign Response Rate by Campaign Name: 
*	Response Campaign: 14.91% — highly successful.
*	Cmp1–Cmp4: Between 6% and 7%, which is decent.
*	Cmp2: Only 1.34% — poor performance.
7.  Total Revenue by Education Group: This shows that Graduates ($699K) and Postgraduates ($553K) are top spenders. Basic Education customers contribute only $105K.
 	  This Indicates a more educated and possibly higher-income customer base.

### Dashboard 2 (Customer Engagement & Segmentation)
#### Key Insights
1. Customer Overview
* Average Recency: 49 → Customers made their last purchase on average 49 days ago, which means engagement is moderate but can decline if not maintained.
* Average Frequency: 15 → Customers purchase fairly often, showing repeat purchase potential.
* Average Revenue: $606 → In line with the overview dashboard ($605.8), confirming customer value consistency.
* Active Customers: 724 → Roughly one-third of the total customer base (2,240 from overview), indicating that a large portion of customers are inactive or churned.
2. Frequency by Marital Status Group:  Married/Partnered customers dominate with 21.5K frequency, far higher than singles (6.9K) or divorced (3.5K).
   This indicates that family or household-oriented marketing resonates best with your audience.  Married customers tend to have higher purchase frequency compared to
   other customers.
3. Channels by Number of Purchases: 
*	Store (38.96%) → Physical store is the strongest channel.
*	Web (27.48%) and Catalog (17.91%) are performing decently, while Deals (15.64%) contribute the least.
4. Total Customers by Customer Segment: 
*	At Risk (363) – Largest group, signaling danger of churn.
*	Hibernating (337) and New Customers (334) also form a large part of the base.
*	Champions (256) and Loyal (226) are smaller but valuable.
*	Over 1,000 customers (≈46%) are inactive or at risk and this is a clear sign that retention needs urgent focus.
5. Total Revenue by Customer Segment: 
*	At Risk segment generates the highest revenue ($367K) — this means your top spenders are disengaging.
*	Champions ($325K) and Loyal ($257K) contribute significantly but are fewer in number.
*	New Customers ($16K) and Promising ($13K) segments are low contributors. 
*	Lost Customers ($6K) and About to Sleep ($3K) are the lowest contributor of revenue, showing limited early engagement.
*	Losing “At Risk” customers would mean a huge revenue drop — they must be prioritized in retention campaigns.

### Dashboard 3 (Product Pairing & Household Insights)
#### Key Insights
1. Household Overview
Total Income: $117M — a high total income across customers, showing strong purchasing potential.
Average Family Size: 3 — most households are small to medium-sized, indicating that product bundles should target nuclear families.
No. of Customers with Kids/Teens: 1,602 — a significant customer group (likely 70%+ of active customers).
Average Web Visits per Month: 5 — steady engagement online, indicating moderate digital touchpoints that can be expanded.
2. Top 10 Product Co-Purchase Matrix (Market Basket)
*	Wines and Meat Products frequently co-occur They are the core anchors in most co-purchases — they appear in almost every strong pairing.
*	Fish, Fruits, and Gold Products often attach to premium or essential baskets.
*	Cross-product buying behavior is strong — indicating customers like complementary purchases (luxury + food, or protein + drinks).
3. Total Revenue by Products and IsParent Group
*	Parents contribute heavily to revenue, especially in Wines and Gold Products categories.
*	Non-parents also contribute significantly, especially for categories like Meat, Fish, Sweet and Fruit.
*	Wines is consistently the revenue leader across all customer types.
4.  Total Income by Marital Status Group
*	Married/Partnered customers dominate income contribution (64.6%).
*	Singles: 21.1%
*	Divorced: 10.5%
*	Widowed: 3.7%
*	Other: 0.12%
*	Married couples and families are the financial backbone of Bytha Mall. Married households typically have higher incomes.
*	Singles contribute meaningfully but represent a different spending profile

### Recommendation
*	Investigate the 2014 revenue drop, reintroduce the 2023 wining strategies and address mid-year revenue dip with special campaign
*	Introduce digital/social campaigns for 29-40 group and offer health-related lines for 56+ customers.
*	Use personalized “win-back” offers, loyalty points or “We Miss You” emails on At Risk and hibernating customers.
*	Use incentivize re-engagement discount(e.g., 10% off next purchase) and reward repeat buyers with VIP perks, early access or referral rewards.
*	Offer exclusive online bundle and click-and-collect options and also promote web and catalog sales by linking them to store experience
*	Family size 2–3 are core customers — target them with family-size discounts and for larger families (4–5), introduce value packs or bulk deals to increase adoption.
  
Additional Recommendation
*	Since married customers dominate income share, create family-oriented events and loyalty offers. Also engage singles with quick-buy and lifestyle-focused ads.
*	Run family-oriented promotions (couple deals, back-to-school, grocery bundles) and introduce holiday or family celebration offers to strengthen loyalty.

### Conclusion
This analysis integrates revenue trends, customer engagement, and product pairing insights to provide a holistic view of Bytha Mall’s performance. By addressing these
This objectives and questions, the business can uncover key growth drivers, retain valuable customers, and strategically align marketing efforts with customer behavior 
and product demand.

### Interactive Dashboard
Interact with my dashboard here: (https://app.powerbi.com/view?r=eyJrIjoiMDcwMGQxMWQtOTAxZC00MjRiLTg1NjMtNDQ2ZjE3Y2EzNzliIiwidCI6IjE5NDlmNzRjLTQzY2UtNDRhZi1iYTdhLWJhYjRhYjYyNzljNiJ9)









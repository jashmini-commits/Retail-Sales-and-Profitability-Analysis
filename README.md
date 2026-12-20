# Retail-Sales-and-Profitability-Analysis
Retail sales and profitability analysis using Microsoft Excel and Power BI, covering sales trends, product performance, customer contributions and discount patterns.
# Retail Sales & Profitability Analysis (Power BI & Excel)

An end-to-end business intelligence case study analysing multi-region retail sales, profitability, customer contributions and promotional discount patterns using the Sample Superstore dataset (2014–2017).

The project uses Microsoft Excel for data cleaning and quality checks, followed by Microsoft Power BI for data analysis, DAX calculations and interactive dashboard development. The objective is to transform raw retail data into meaningful business insights and actionable recommendations.

## Project Highlights & Key Metrics

| Metric | Result |
|---|---:|
| Total Sales | **$2.30M** |
| Total Profit | **$286.41K** |
| Overall Profit Margin | **12.47%** |
| Raw Records | 9,994 |
| Cleaned Records | **9,993** |
| Product ID Inconsistencies | 32 IDs across 337 records |

**Tools & Technologies:** Microsoft Excel, Microsoft Power BI, Power Query, Data Modelling and DAX.

## Dashboard Preview

The project features an interactive three-page Power BI dashboard.

### 1. Sales Overview

Examines overall sales performance through monthly sales trends, regional contributions and category-wise sales distribution.

<img width="1123" height="632" alt="sales-overview" src="https://github.com/user-attachments/assets/25237dbe-05cd-40d2-afa1-20cfba3d30a1" />

### 2. Profitability Analysis

Evaluates profitability across categories, sub-categories and regions, along with the relationship between discount levels and average profit.

<img width="1122" height="632" alt="profitability-analysis" src="https://github.com/user-attachments/assets/1b7cf832-749c-471b-a147-9f74c3346228" />

### 3. Customer & Product Performance

Highlights sales contributions from customer segments, top-performing products, customers and sub-categories.

<img width="1126" height="635" alt="customer-product-performance" src="https://github.com/user-attachments/assets/61247309-3f6f-4c68-8525-997a166a8ae6" />

## Key Findings

### 1. Discount and Profit Relationship
- Transactions without discounts recorded an average profit of approximately **$67**.
- The 1–10% discount range recorded the highest average profit at approximately **$96**.
- Average profit declined to **$25** in the 11–20% range.
- Higher discount ranges recorded negative average profits: approximately **-$46** for 21–30% and **-$107** for discounts above 30%.

### 2. Category & Sub-Category Performance
- Technology generated the highest category-level profit at approximately **$145K**, followed by Office Supplies at **$122K**.
- Copiers and Phones were the leading profit-generating sub-categories, contributing approximately **$56K** and **$45K**, respectively.
- Furniture recorded approximately **$18K** in profit, with Tables and Bookcases recording losses of approximately **$18K** and **$3K**.

### 3. Regional Performance
- The West region recorded the highest sales at approximately **$0.73M** and the highest profit at approximately **$0.11M**.
- The Central region recorded the lowest regional profit at approximately **$0.04M**.
- All four regions generated positive overall profit.

### 4. Customer & Product Performance
- The Consumer segment contributed the highest sales at approximately **$1.2M**.
- Phones and Chairs jointly led sub-category sales at approximately **$0.33M** each.
- The Canon imageCLASS 2200 was the highest-selling product, generating approximately **$62K**.
- Sean Miller was the highest-revenue customer, contributing approximately **$25K** in sales.

## Business Recommendations

1. **Review Promotional Discount Policies:** Evaluate the profitability of higher discount ranges and consider stricter controls on promotional discounts, particularly where transactions are associated with negative average profits.

2. **Reassess Loss-Making Furniture Sub-Categories:** Review the pricing, discount structures and associated costs of Tables and Bookcases. Explore bundling strategies with complementary products to improve overall profitability.

3. **Focus on High-Profit Products:** Give greater attention to profitable sub-categories such as Copiers and Phones and examine opportunities to strengthen their sales performance.

4. **Study Regional Performance:** Examine the West region's performance to identify practices that could potentially improve profitability in other regions, particularly Central.

## Data Cleaning & Preparation

Microsoft Excel was used to perform initial data exploration, cleaning and validation.

Key activities included:
- Identifying and removing one exact duplicate record.
- Checking for missing values and duplicate Row IDs.
- Validating order and shipping dates.
- Examining Product ID and Product Name inconsistencies.
- Performing range checks on Sales, Quantity, Discount and Profit.

**Data Quality Note:** The analysis identified 32 Product IDs associated with multiple Product Names, affecting 337 transaction records. Seven IDs were manually examined and confirmed to represent different products sharing the same ID. Since the correct mapping could not be established for all cases, the original values were retained and the issue was documented for further review.

## Limitations

- The dataset covers historical transactions from 2014 to 2017 and may not reflect current market conditions.
- Product ID inconsistencies could not be fully resolved.
- Additional business information, such as marketing expenditure, operating expenses, inventory costs and competitor data, was unavailable.
- The project focuses on descriptive analysis and identifies patterns and associations; it does not establish causal relationships or predict future performance.

## Repository Files

- **Power BI Dashboard (.pbix):** Interactive three-page dashboard.
- **Dashboard Report (.pdf):** Exported dashboard containing all three report pages.
- **Project Documentation (.pdf):** Detailed explanation of objectives, methodology, findings, recommendations and limitations.
- **Cleaned Dataset (.xlsx):** Cleaned retail dataset, data quality audit and supporting analysis.

## Dataset Source

Vivek468, [Superstore Dataset Final – Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

## Author

**Teeda Jashmini**  
BBM (Hons.) – Marketing | XIM University, Bhubaneswar

[LinkedIn](https://www.linkedin.com/in/teedajashmini) | [jashmini2006@gmail.com](mailto:jashmini2006@gmail.com)



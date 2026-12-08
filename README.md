# Retail Sales & Profitability Analysis

An exploratory data analysis project focused on understanding retail sales performance, profitability, customer segments, and the impact of discounts using the Sample Superstore dataset.

## Project Overview

The purpose of this project is to analyse retail sales data and identify useful business insights through data cleaning, exploratory data analysis (EDA), and visualisation.

The analysis focuses on understanding which regions, product categories, and customer segments contribute most to sales and profit, as well as identifying factors associated with business losses.

## Business Questions

- Which regions generate the highest sales and profit?
- Which product categories perform best?
- Which customer segments contribute most to sales and profitability?
- How do discounts affect profit?
- Which product sub-categories generate the highest losses?

## Key Findings

- Sales and profitability vary across different regions.
- Technology is an important contributor to overall profitability.
- Higher discount levels are associated with reduced profitability.
- Some product sub-categories generate losses and may require further business analysis.

## Visual Insights

### 1. Impact of Discount on Profit

Examines the relationship between discount levels and profitability.

![Impact of Discount on Profit](screenshots/impact-of-discount-on-profit.jpeg)

### 2. Sales & Profit by Segment

Compares sales and profit across different customer segments.

![Sales & Profit by Segment](screenshots/sales-profit-by-segment.jpeg)

### 3. Top Loss-Making Sub-Categories

Highlights product sub-categories generating the highest losses.

![Top Loss-Making Sub-Categories](screenshots/top-loss-making-subcategories.jpeg)

## Project Workflow

1. **Data Loading:** Imported the Sample Superstore dataset using Pandas.
2. **Data Inspection:** Examined dataset structure, data types, missing values, and duplicates.
3. **Data Cleaning:** Checked and handled duplicate records and prepared the data for analysis.
4. **Exploratory Data Analysis:** Analysed sales, profit, discounts, regions, categories, and customer segments.
5. **Data Visualisation:** Created charts to communicate patterns and business insights.

## Technologies & Tools

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Repository Structure

```text
sales-data-analysis/
│
├── Sales Data Analysis.ipynb
├── SampleSuperstore.csv
├── screenshots/
│   ├── impact-of-discount-on-profit.jpeg
│   ├── sales-profit-by-segment.jpeg
│   └── top-loss-making-subcategories.jpeg
│
└── README.md
```

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/fawadulhaq12/sales-data-analysis.git
```

2. Navigate to the project directory:

```bash
cd sales-data-analysis
```

3. Install the required libraries:

```bash
pip install pandas matplotlib seaborn jupyter
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Sales Data Analysis.ipynb` and run the cells.

## Conclusion

This project demonstrates how exploratory data analysis and data visualisation can help identify sales trends, understand profitability, and highlight areas that may require business improvement.

It strengthened my practical understanding of data analysis using Python and helped me develop skills in extracting meaningful insights from real-world datasets.

## Author

**Mir Fawad Ul Haq**

GitHub: [fawadulhaq12](https://github.com/fawadulhaq12)

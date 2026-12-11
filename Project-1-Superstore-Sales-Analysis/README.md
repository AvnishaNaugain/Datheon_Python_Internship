# Superstore Sales Analysis

## Project Overview
An exploratory data analysis project using Python to examine retail sales data, identify profitability patterns, understand customer purchasing behaviour and evaluate the relationship between discounts and profit.

## Objectives
- Analyse overall sales and business profitability.
- Compare sales and profit across product categories.
- Evaluate regional performance.
- Understand customer segment purchasing behaviour.
- Identify monthly sales trends.
- Investigate the relationship between discounts and profitability.
- Identify profitable and loss-making product sub-categories.

## Tools and Technologies
- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset
The project uses a Superstore retail sales dataset containing 9,994 sales transactions and information about orders, customers, products, sales, discounts and profit.

## Key Business Findings

1. **Overall Performance:** Total sales were approximately $2.30 million, with a total profit of $286,397.02 and a profit margin of 12.47%.

2. **Category Performance:** Technology generated the highest sales and profit among the three product categories.

3. **Regional Performance:** The West region recorded the highest sales and profit. The Central region generated lower profit than the South despite having higher sales.

4. **Customer Segments:** Consumer customers contributed 50.56% of total sales.

5. **Sub-Category Profitability:** Tables recorded the largest loss of $17,725.48, followed by Bookcases and Supplies.

6. **Discount Impact:** Discount levels of 30% and above showed negative average profit in the analysed data.

7. **Product Opportunities:** Copiers generated the highest sub-category profit of $55,617.82.

## Project Structure

```text
Superstore-Sales-EDA/
│
├── data/
│   └── superstore_sales.csv
│
├── notebooks/
│   └── 01_data_loading_exploration.ipynb
│
├── outputs/
│
└── README.md
```

## How to Run the Project

1. Clone or download the repository.
2. Install the required Python libraries:

```bash
pip install pandas matplotlib seaborn jupyter
```

3. Open the project in VS Code.
4. Open the notebook:
   `notebooks/01_data_loading_exploration.ipynb`
5. Run the notebook cells to reproduce the analysis and visualisations.

## Conclusion
This project demonstrates the use of Python for exploratory data analysis, data cleaning, business performance evaluation and data visualisation. The findings highlight differences in product profitability, customer purchasing patterns, regional performance and discount-related losses.
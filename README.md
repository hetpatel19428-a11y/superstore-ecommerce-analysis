# E-commerce of the Future: Sustainable Shopping

## 1. Project Overview

This project analyses the Superstore dataset using Python, Pandas and Matplotlib. The aim is to understand sales performance, product categories, customer segments, regional sales and profitability.

The project uses data analysis and visualisations to identify patterns and provide useful business recommendations.

## 2. Project Objectives

### Overall Objective
To investigate sales patterns, product performance and profitability using the Superstore dataset.

### Specific Objectives
1. Examine sales and profitability across product categories and sub-categories.
2. Investigate sales across geographical regions and customer segments.
3. Analyse the relationship between discounts, sales and profitability.

## 3. Research Questions

1. Which product categories generate the highest sales?
2. Which product categories and sub-categories generate the highest profits?
3. Which geographical regions contribute the most to sales?
4. How do discounts relate to profitability?
5. How do sales change over time?
6. Which customer segments contribute the most to sales?

## 4. Dataset Information

- **Dataset:** Sample Superstore Dataset
- **Source:** [Kaggle – Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- **Original records:** 9,994 rows
- **Columns:** 21
- **Observation period:** 2014–2017
- **File format:** CSV and Excel

The dataset contains information about orders, customers, products, sales, quantities, discounts, regions and profits.

**Important dataset limitation:** The original dataset contains 9,994 rows, which is below the assignment requirement of 15,000 rows. It also does not contain direct sustainability or product-return measurements.

## 5. Tools and Technologies

- Python
- Pandas
- Matplotlib
- Jupyter Notebook
- GitHub
- OpenPyXL

## 6. Project Folder Structure

```text
Superstore_Ecommerce_Project/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── docs/
│   ├── dataset_source.md
│   ├── data_dictionary.md
│   └── cleaning_log.md
│
├── notebooks/
│   ├── 01_foundations.ipynb
│   ├── 02_data_loading_and_inspection.ipynb
│   ├── 03_data_cleaning_and_analysis.ipynb
│   └── 04_data_visualisation.ipynb
│
├── visuals/
│
├── report/
│
├── presentation/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## 7. Data Analysis Process

The project follows these main stages:

1. **Data loading:** Importing the original dataset into Python.
2. **Data inspection:** Checking the dataset structure, columns, data types and quality.
3. **Data cleaning:** Preparing the data for analysis and checking for errors.
4. **Data analysis:** Using Pandas to calculate sales, profits and other useful statistics.
5. **Data visualisation:** Creating charts using Matplotlib.
6. **Interpretation:** Explaining the findings and providing recommendations.

## 8. Key Findings

The analysis identified the following findings:

- Technology generated the highest total sales among the three product categories.
- Technology also generated the highest total profit.
- The West region recorded the highest total sales.
- Consumer customers contributed the largest share of sales.
- Sales increased from 2015 to 2017.
- Higher discount levels were generally associated with lower average profits in this dataset.

These findings describe patterns in the dataset and do not prove that discounts directly cause lower profits.

## 9. Recommendations

1. Focus on products and categories that generate strong sales and profits.
2. Review discount strategies, especially where average profits are negative.
3. Investigate regional sales performance to identify opportunities for improvement.
4. Continue monitoring customer segments and sales trends.

## 10. Limitations

- The dataset contains 9,994 records, below the required 15,000-row minimum.
- The dataset does not contain a sustainability label.
- The dataset does not provide direct environmental impact measurements.
- The dataset does not contain a dedicated product-return status.
- The dataset covers the period 2014–2017, so it may not represent current shopping trends.
- The dataset's licence has not yet been independently verified.

Therefore, this project focuses on sales and profitability analysis rather than making unsupported claims about sustainability.

## 11. Group Members and Contributions

| Group Member | GitHub Username | Contribution |
|---|---|---|
| Het Patel | hetpatel19428-a11y | 
| Alvin | Alvin859-afk |
| Nevin | neville688 | 
*Each member's contribution should reflect the work they actually completed.*

## 12. How to Run the Project

1. Download or clone this repository.
2. Install the required Python libraries.
3. Open Jupyter Notebook or JupyterLab.
4. Open the notebooks in the `notebooks/` folder.
5. Run the notebooks in numerical order.

Install the required libraries using:

```bash
pip install -r requirements.txt
```

## 13. Conclusion

This project uses Python-based data analysis to explore Superstore sales and profitability. The analysis identifies useful patterns across products, regions, customers and discounts.

The findings provide a starting point for understanding business performance and making data-informed decisions.

## 14. Project Files

- **Dataset:** `data/`
- **Python notebooks:** `notebooks/`
- **Visualisations:** `visuals/`
- **Documentation:** `docs/`
- **Final report:** `report/`
- **Presentation:** `presentation/`

---

**Project:** DSA1080A – Programming for Data Science  
**Topic:** E-commerce of the Future: Sustainable Shopping

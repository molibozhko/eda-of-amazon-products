# README

# Exploratory Data Analysis of Amazon Products

**Project Overview**

This project focuses on Exploratory Data Analysis (EDA) of *Amazon Product’s Ratings and Reviews*.

The objective of this project is to perform an EDA of the Amazon product ratings and reviews dataset to gain insights into product pricing, discounts, customer ratings, and review activity across different product categories.

**Dataset**

Dataset is having the data of 1K+ Amazon Product’s Ratings and Reviews as per their details listed on the official website of Amazon.

The dataset contains following columns:

- **product_id** - Product ID[¶](https://www.kaggle.com/code/mehakiftikhar/amazon-sales-dataset-eda/notebook#product_id---Product-ID)
- **product_name** - Name of the Product
- **category** - Category of the Product
- **discounted_price** - Discounted Price of the Product
- **actual_price** - Actual Price of the Product
- **discount_percentage** - Percentage of Discount for the Product
- **rating** - Rating of the Product
- **rating_count** - Number of people who voted for the Amazon rating
- **about_product** - Description about the Product
- **user_id** - ID of the user who wrote review for the Product
- **user_name** - Name of the user who wrote review for the Product
- **review_id** - ID of the user review
- **review_title** - Short review
- **review_content** - Long review
- **img_link** - Image Link of the Product
- **product_link** - Official Website Link of the Product

The dataset contains 1465 rows and 16 columns.

**Data Source:** [https://www.kaggle.com/code/mehakiftikhar/amazon-sales-dataset-eda/notebook](https://www.kaggle.com/code/mehakiftikhar/amazon-sales-dataset-eda/notebook)

**Tools & Technologies**

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

**Project Steps:**

**1). Introduction**

- Defining project goals.

**2). Data Loading**

- Imported the dataset into Pandas.

**3). Data Overview**

- Examined the dataset structure and data types.

**4). Data Quality Assessment and Cleaning**

- Checked for missing values and duplicates.
- Identified incorrect data types and inconsistent values.
- Data types validation.
- Examined invalid numerical values.
- Performed data cleaning where necessary.
- Reviewed descriptive statistics.

**5). Exploratory Data Analysis**

- Analyzed the distribution of products across categories and identified the most represented product categories.
- Defined the key project KPIs: Average Product Rating, Average Discount Percentage, and Average Actual Price.
- Examined the distributions of product ratings, actual prices, and discount percentages.
- Analyzed the relationship between actual product prices and customer ratings using correlation analysis.
- Compared average product ratings across categories to identify the highest- and lowest-rated product categories.
- Analyzed the total number of rating count across product categories to identify the most reviewed categories.
- Analyzed products with ratings below 4 to identify the categories with the highest number of low-rated products.

**Dashboard**

The dashboard represent the key findings of this EDA project.

**Conclusion**

The analysis provided an overview of Amazon products across different categories, highlighting patterns in product ratings, pricing, and discounts. It also revealed differences in the number of customer ratings across categories and helped identify product categories with comparatively lower-rated products. Overall, the findings provide insights into product distribution, pricing patterns, and customer feedback.

**Project Files**

- `python-eda-project\notebooks`
    - `EDA_Amazon.ipynb` - complete EDA process, including Python code, analysis, and visualizations.
- `python-eda-project\dashboard`
    - `EDA_Amazon.pbix` - dashboard with EDA findings.
    - `EDA_Amazon.png` - screenshot of the dashboard.
- `python-eda-project\data`
    - `README.md` - dataset source, link, and description.
- `README.md` - project overview, objectives, findings, and structure.
- `requirements.txt` - list of Python libraries which have been used.

     # NYC Airbnb Data Analysis

## Project Overview

This project analyzes Airbnb listings in New York City using Python and data analytics techniques.

The objective is to understand listing distribution, room-type preferences, pricing patterns, customer reviews, and availability across NYC neighbourhoods and boroughs.

The analysis uses data cleaning, exploratory data analysis (EDA), statistical analysis, and data visualization to generate meaningful business insights.

## Business Objectives

- Identify boroughs with the highest number of Airbnb listings.
- Understand the distribution of different room types.
- Analyze average listing prices across boroughs.
- Identify the most reviewed listings.
- Explore the relationship between price and availability.
- Discover pricing patterns across neighbourhoods.

## Dataset

- **Dataset:** AB_NYC_2019.csv
- **Source:** Kaggle – New York City Airbnb Open Data
- **Original records:** 48,895
- **Columns:** 16
- **Records after cleaning:** 48,884

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Git and GitHub

## Project Structure

```text
NYC_Airbnb_Analysis/
│
├── data/
│   ├── raw/
│   │   └── AB_NYC_2019.csv
│   └── processed/
│       └── NYC_Airbnb_Cleaned.csv
│
├── notebooks/
│   ├── 01_Data_Exploration.ipynb
│   ├── 02_Data_Cleaning.ipynb
│   ├── 03_Data_Analysis.ipynb
│   └── 04_Data_Visualization.ipynb
│
├── visualizations/
│
├── reports/
│   └── NYC_Airbnb_Project_Report.md
│
└── README.md
```

## Data Cleaning

The following data cleaning operations were performed:

- Identified missing values.
- Removed 11 listings with zero prices.
- Replaced missing listing names and host names with "Unknown".
- Replaced missing `reviews_per_month` values with 0 for listings with no reviews.
- Converted `last_review` into datetime format.
- Checked duplicate records.
- Investigated price outliers using the IQR method.

The final cleaned dataset contains **48,884 records and 16 columns**.

## Key Business Insights

1. **Listing Distribution:** Manhattan has the highest number of listings, with 21,660.

2. **Room Type:** Entire home/apartment listings account for approximately 52% of all listings.

3. **Average Price:** The average listing price is approximately $152.76, while the median is $106.

4. **Borough Pricing:** Manhattan has the highest average listing price at approximately $196.88.

5. **Room Type Pricing:** Entire home/apartment listings have the highest average price.

6. **Customer Reviews:** Nine of the ten most-reviewed listings are private rooms.

7. **Price and Availability:** Price and availability have a very weak positive correlation of approximately 0.082.

## Visualizations

The project includes visualizations covering:

- Airbnb listings by borough.
- Room type distribution.
- Average price by borough.
- Average availability by borough.
- Price versus availability.

Charts are saved in the `visualizations/` directory.
### NYC Airbnb Analysis Dashboard

![NYC Airbnb Dashboard](visualizations/NYC_Airbnb_Complete_Dashboard.png)

## How to Run This Project

1. Clone or download this repository.
2. Open the project folder in VS Code.
3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

4. Open the notebooks in the following order:

   - `01_Data_Exploration.ipynb`
   - `02_Data_Cleaning.ipynb`
   - `03_Data_Analysis.ipynb`
   - `04_Data_Visualization.ipynb`

5. Run the notebook cells sequentially.

## Limitations

- The dataset represents Airbnb listings from 2019 and may not reflect current market conditions.
- Listing prices do not necessarily represent actual booking prices.
- Reviews are not a direct measure of occupancy or revenue.
- Extreme prices may influence average-price calculations.

## Future Improvements

- Build an interactive Power BI dashboard.
- Perform deeper neighbourhood-level pricing analysis.
- Develop a machine learning model to estimate listing prices.
- Explore additional factors influencing Airbnb pricing.

## Conclusion

This project demonstrates an end-to-end data analysis workflow, including data exploration, cleaning, analysis, and visualization.

It provides insights into NYC Airbnb listing patterns and demonstrates practical use of Python libraries for data analytics.

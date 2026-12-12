# NYC Airbnb Data Analysis Project

## 1. Project Overview

This project analyzes Airbnb listings in New York City using Python and data analysis libraries.

The objective is to understand listing distribution, room-type preferences, pricing patterns, neighbourhood differences and listing availability.

## 2. Business Objectives

- Identify boroughs with the highest number of Airbnb listings.
- Analyze the distribution of room types.
- Compare average prices across boroughs.
- Identify expensive and highly reviewed listings.
- Investigate the relationship between price and availability.
- Generate meaningful business insights through visualizations.

## 3. Dataset Information

- Dataset: AB_NYC_2019.csv
- Original records: 48,895
- Original columns: 16
- Source: Kaggle – New York City Airbnb Open Data

## 4. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 5. Data Cleaning

The following cleaning operations were performed:

- Created a working copy of the original dataset.
- Removed 11 listings with zero prices.
- Replaced missing listing names and host names with "Unknown".
- Replaced missing reviews_per_month values with 0 after verifying that those listings had no reviews.
- Converted last_review into datetime format.
- Retained potential price outliers for further investigation.

Final cleaned dataset: 48,884 records and 16 columns.

## 6. Key Business Findings

### Listing Distribution
Manhattan has the highest number of Airbnb listings, with 21,660 listings.

### Room Type Distribution
Entire homes/apartments account for approximately 52% of listings, followed by private rooms at approximately 45.7%.

### Pricing Analysis
The average nightly listing price is approximately $152.76, while the median is $106.

### Borough Pricing
Manhattan has the highest average listing price at approximately $196.88. The Bronx has the lowest average at approximately $87.58.

### Room Type Pricing
Entire homes/apartments have the highest average price across all five boroughs.

### Highly Reviewed Listings
The most reviewed listing has 629 reviews. Nine of the top ten most-reviewed listings are private rooms.

### Price and Availability
The Pearson correlation between price and availability is 0.082, indicating a very weak positive linear relationship.

## 7. Visualizations

The project includes five planned visualizations:

1. Airbnb listings by borough.
2. Room type distribution.
3. Average price by borough.
4. Average availability by borough.
5. Price versus availability.

## 8. Conclusion

The analysis shows that Manhattan has the largest Airbnb listing supply and the highest average listing prices. Entire homes/apartments dominate the listing distribution and have higher average prices than private and shared rooms.

The weak correlation between price and availability suggests that these two variables have little linear association in this dataset.

This project demonstrates practical skills in data cleaning, exploratory data analysis, Pandas operations, data visualization and business insight generation.

## 9. Future Improvements

- Build an interactive dashboard using Power BI or Streamlit.
- Perform deeper neighbourhood-level pricing analysis.
- Investigate price outliers.
- Explore additional factors associated with listing prices.
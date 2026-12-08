# Data-Analysis-Using-Python
A Python-based Social Media Engagement Analytics project that uses Pandas, NumPy, Matplotlib, Seaborn, and Plotly to clean, analyze, and visualize social media data. Explores engagement trends, content performance, user behavior, sentiment analysis, and key insights to support data-driven decisions.
# Social Media Engagement Analytics Using Python

## Step 1: Importing Required Libraries and Loading the Dataset
- Import Pandas, NumPy, Matplotlib, Seaborn, Plotly and other required libraries.
- Load the social media engagement CSV dataset.
- Display the first 10 records.

## Step 2: Checking Dataset Shape
- Identify the number of rows and columns using `shape`.

## Step 3: Displaying Column Names
- Retrieve all column names using `columns`.

## Step 4: Understanding Dataset Information
- Examine dataset structure using `info()`.

## Step 5: Checking Data Types
- Identify the data types of all columns using `dtypes`.

## Step 6: Identifying Missing Values and Duplicates
- Detect missing values using `isnull()`.
- Calculate missing value percentages.
- Identify duplicate records.
- Remove duplicate rows.

## Step 7: Handling Missing Values
- Separate numerical and categorical columns.
- Fill numerical missing values using median.
- Fill categorical missing values using mode.
- Verify the cleaning results.

## Step 8: Data Type Conversion
- Convert `posted_at` into datetime format.
- Convert likes, comments and shares into integer data types.

## Step 9: Standardizing Gender Categories
- Remove unnecessary spaces.
- Standardize gender labels using title case.
- Check unique gender values and their distribution.

## Step 10: Handling Unrealistic Negative Values
- Identify negative values in likes, comments and shares.
- Replace invalid negative values with missing values.
- Fill invalid values using median.
- Convert columns back to integer format.

## Step 11: Feature Cleaning and Hashtag Extraction
- Create a function to count hashtags.
- Extract hashtag counts from the dataset.
- Standardize sentiment labels.
- Display cleaned results.

## Step 12: Exploratory Data Analysis (EDA) Using Pandas
- Display the first and last records.
- Check dataset shape and column names.
- Examine information and data types.
- Generate descriptive statistics using `describe()`.
- Analyze categorical distributions using `value_counts()`.
- Identify unique values using `unique()` and `nunique()`.
- Generate a correlation matrix for numerical columns.

## Step 13: GroupBy Analysis
- Calculate average likes, comments and shares by post type.
- Analyze average impressions by country.

## Step 14: Data Wrangling and Feature Engineering
- Create a weighted engagement score.
- Generate log-transformed metrics using `log1p()`.
- Perform groupby summaries by post type, country and sentiment.
- Create a lookup DataFrame.
- Merge DataFrames using `merge()`.

## Step 15: Statistical Analysis
Calculate the following statistics for likes, comments, shares, watch time, engagement rate and follower count:
- Mean
- Median
- Mode
- Standard deviation
- Variance
- Minimum and maximum
- 25th, 50th and 75th percentiles
- Skewness
- Kurtosis

## Step 16: Data Visualization Using Matplotlib
Create the following six visualizations:
1. Scatter Plot – Likes vs Impressions.
2. Line Chart – Daily Engagement Trend.
3. Bar Chart – Number of Posts by Category.
4. Pie Chart – Gender Distribution.
5. Histogram – Age Distribution.
6. Box Plot – Engagement Rate Distribution.

## Step 17: Data Visualization Using Seaborn
Create the following six visualizations:
1. Count Plot – Posts by Post Type.
2. Bar Plot – Average Likes by Category.
3. Violin Plot – Followers vs Sentiment.
4. Pair Plot – Numerical Features.
5. Heatmap – Correlation Matrix.
6. Swarm Plot – Engagement Score vs Device Type.

## Step 18: Interactive Data Visualization Using Plotly
Create three interactive visualizations:
1. Interactive Line Chart – Daily Average Engagement Rate.
2. Interactive Bar Chart – Average Likes by Post Type.
3. Interactive Bubble Chart – Impressions vs Likes, with Shares and Post Type.

## Step 19: Final Insights and Business Analysis
### 19.1 Content Performance
- Identify the highest-performing post type.
- Identify the best-performing content category.
- Compare average engagement rates across countries.

### 19.2 User Trends
- Analyze engagement across different age groups.
- Compare verified and non-verified accounts.

### 19.3 Behavioral Insights
- Examine daily impressions.
- Explain the limitation of identifying the best posting hour because the dataset contains dates without specific times.
- Compare device types based on average watch time.

### 19.4 Sentiment Analysis
- Identify the best-performing sentiment.
- Compare negative and neutral sentiment posts.
- Analyze likes, comments, shares and engagement rates.

## Step 20: Final Summary and Recommendations
- Generate an automated summary of key findings.
- Identify the best-performing post type, category, country, sentiment and device.
- Highlight the age group with the highest engagement.
- Compare verified and non-verified accounts.
- Provide data-driven recommendations for improving social media engagement.

## Project Conclusion
This project demonstrates the use of Python for data cleaning, data exploration, statistical analysis, data wrangling and visualization. It provides insights into social media engagement patterns, content performance, audience behavior and sentiment trends.

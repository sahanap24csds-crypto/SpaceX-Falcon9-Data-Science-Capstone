
# SpaceX Falcon 9 First Stage Landing Prediction 🚀

## Project Overview

This project focuses on predicting whether the first stage of a SpaceX Falcon 9 rocket will land successfully after launch.

SpaceX's reusable rocket technology significantly reduces launch costs. Predicting the success of first-stage landings can help estimate launch costs and support better decision-making for future missions.

The project follows the **IBM Applied Data Science Capstone** workflow, covering data collection, data wrangling, exploratory data analysis, SQL, interactive visualizations, and predictive analysis.

## Objectives

- Collect and explore historical SpaceX launch data.
- Clean and preprocess the dataset.
- Analyze launch patterns and landing outcomes.
- Perform SQL-based analysis to extract meaningful insights.
- Visualize launch sites and mission-related information.
- Build interactive dashboards.
- Develop machine learning models to predict landing outcomes.

## Dataset

The dataset contains historical SpaceX launch information, including:

- Flight number and launch date
- Booster version and payload mass
- Orbit type and launch site
- Landing outcome
- Booster reuse information
- Launch site latitude and longitude

**Dataset details:**
- Initial records: 182
- Initial features: 17
- Recorded landing attempts used for classification: 156
- Successful landings: 143
- Unsuccessful landings: 13

**Data source:** [SpaceX Capstone Dataset – GitHub](https://raw.githubusercontent.com/savio-kenneth-myers/SpaceX-Capstone-Project/main/dataset_part_1.csv)

*Note: The dataset was obtained from a public GitHub mirror. It was not downloaded directly from the SpaceX API during this project.*

## Technologies Used

| Category | Tools and Technologies |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn, Plotly |
| Database | SQLite, SQL |
| Interactive Maps | Folium |
| Dashboard | Plotly Dash |
| Machine Learning | Scikit-learn |
| Environment | Google Colab, Jupyter Notebook |

## Project Workflow

### 1. Data Collection
- Retrieved historical SpaceX launch data.
- Loaded the dataset using Pandas.
- Explored the available features and data structure.

### 2. Data Wrangling
- Handled missing values.
- Checked for duplicate records.
- Converted date columns into appropriate formats.
- Created additional features such as year and month.
- Prepared landing outcome labels for classification.

### 3. Exploratory Data Analysis (EDA)
- Analyzed launch trends over the years.
- Examined landing success and failure distributions.
- Compared payload mass with landing outcomes.
- Investigated landing success across different launch sites and orbit types.

### 4. SQL Analysis
Used SQLite to perform queries and extract insights, including:
- Total number of launches.
- Launches by launch site.
- Distribution of landing outcomes.
- Average payload mass.
- Year-wise launch statistics.
- Landing success rates by launch site.
- Maximum payload mass by orbit type.

### 5. Interactive Visualizations
- Created geographical maps of SpaceX launch sites using Folium.
- Visualized launch statistics and landing outcomes.
- Built interactive dashboards using Plotly Dash.

### 6. Machine Learning
- Prepared the classification dataset.
- Split data into training and testing sets.
- Applied classification algorithms.
- Evaluated model performance to assess landing prediction capability.

## Key Findings

- The dataset contains 182 historical launch records.
- There are 156 launches with explicitly recorded landing attempts.
- Of these recorded attempts, 143 were successful and 13 were unsuccessful.
- Landing outcomes can be explored in relation to launch sites, payload mass, and orbit type.
- Interactive visualizations help identify patterns in historical launch activity.

## Conclusion

This project demonstrates an end-to-end data science workflow using real-world aerospace launch data. By combining data analysis, SQL, interactive visualization, and machine learning, it explores the factors associated with successful Falcon 9 first-stage landings and demonstrates how data-driven methods can support launch cost estimation and decision-making.

## Acknowledgement

This project was completed as part of the **IBM Applied Data Science Capstone**.

Special thanks to IBM and the course instructors for providing the learning resources and project framework.

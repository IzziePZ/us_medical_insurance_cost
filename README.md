# U.S. Medical Insurance Costs Analysis

Welcome to this project on U.S. medical insurance costs. The analysis explores key factors influencing insurance premiums, including age, smoking status, BMI, and demographic variables. Using Python and data science techniques, the project provides insights into healthcare economics through exploratory data analysis, visualizations, an interactive tool, and predictive modeling.

## Project Overview

This analysis uses a dataset of over 1,300 insurance records to identify patterns in medical charges. The primary objective is to understand how personal and lifestyle factors affect insurance costs. The project includes data inspection, comprehensive visualizations, an interactive filtering tool, and a linear regression model for prediction.

## Key Features

- **Data Inspection**: Initial data loading, integrity checks (no missing values), and summary statistics, including age ranges (18-64) and charge distributions ($1,122 to $63,770).

- **Visualizations**: A suite of plots including scatter plots (age and BMI vs. charges by smoking and sex), box plots (regions and children), histograms (age group distributions), and a correlation heatmap, all created with Seaborn for clarity.

- **Interactive Slider Tool**: A dynamic widget allowing users to filter data by age range, number of children, smoking status, sex, and BMI range. It computes and displays average charges for matching profiles in real-time, enabling scenario analysis.

- **Predictive Modeling**: A linear regression model trained on all features (with categorical encoding). The model achieves an R² of 0.78, explaining 78% of charge variance. Key findings include smoking increasing costs by approximately $23,651.

## Key Insights

- **Smoking Impact**: Smoking status is the strongest predictor, with non-smokers incurring significantly lower charges, as evidenced by scatter plot separations.
- **Age Influence**: Charges increase with age, reflecting higher healthcare needs.
- **BMI and Family Size**: Both factors contribute positively to costs, though less dominantly than smoking.
- **Regional and Gender Variations**: Observable differences exist, but with smaller overall effects.

The interactive tool facilitates exploration of these dynamics.

## How to Run

1. **Clone the Repository**: Download the project files.
2. **Install Dependencies**: Ensure Python is installed with the following libraries:
   - pandas
   - matplotlib
   - seaborn
   - scikit-learn
   - ipywidgets
   
   Install via: `pip install pandas matplotlib seaborn scikit-learn ipywidgets`.

3. **Open the Notebook**: Use Jupyter Notebook or VS Code to open `us-medical-insurance-costs.ipynb`.
4. **Execute Cells**: Run sequentially. Data loads, visualizations render, and the interactive slider activates.


## Preview of the Interactive Slider

The interface features intuitive controls:

- **Age Range Slider**: Select from 18 to 65 (default: full range).
- **Children Dropdown**: Options from 0 to 5.
- **Smoker Radio Buttons**: 'Yes' or 'No'.
- **Sex Radio Buttons**: 'Male' or 'Female'.
- **BMI Range Slider**: Range from ~16 to 53.

Adjustments update results instantly, e.g.:  
"Filtered results: 127 entries  
Average Charges: $12,345.67"

This tool demonstrates how parameter changes affect costs.

## Motivation

Data science reveals insights from data. This project illustrates how lifestyle choices, such as quitting smoking, can reduce insurance expenses.

## Future Improvements

- Explore advanced models for non-linear relationships.
- Incorporate additional variables if available.
- Enhance the interactive tool with integrated charts.

For questions or feedback, feel free to reach out.

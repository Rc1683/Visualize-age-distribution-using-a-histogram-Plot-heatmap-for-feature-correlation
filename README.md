# Exploratory Data Analysis on Titanic-like Dataset

This project performs basic **data exploration and visualization** on a dataset (CSV format) such as the Titanic dataset.

## Steps Performed

1. **Load Dataset**
   - Loads the dataset from `/content/test.csv` into a Pandas DataFrame.

2. **Data Inspection**
   - Prints dataset information using:
     - `df.info()` → column details, data types, null values.
     - `df.describe()` → summary statistics.

3. **Visualizations**
   - **Age Distribution**
     - Plots a histogram of the `Age` column.
   - **Gender vs Survival**
     - Creates a barplot showing survival rates grouped by `Sex`.
   - **Feature Correlation**
     - Displays a heatmap of correlations among numeric features.

## Requirements

Install the following Python libraries if not already installed:

```bash
pip install pandas matplotlib seaborn
Usage
Run the Python script:

bash
Copy code
python analysis.py
Replace analysis.py with your script filename. Make sure the dataset exists at:

bash
Copy code
/content/test.csv
Output
Console output of dataset info and summary statistics.

Histogram of age distribution.

Barplot of gender vs survival rate.

Heatmap of feature correlations.

yaml
Copy code

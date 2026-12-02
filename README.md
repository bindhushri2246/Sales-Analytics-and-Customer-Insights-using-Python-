# Retail Sales Analytics and Customer Insights (DAV Mini Project)

## Project objective
Analyze retail transactions to understand sales trends, customer purchasing patterns, category performance and payment preferences. The project includes data cleaning, descriptive statistics, probability, correlation/covariance, hypothesis testing, visualization and a basic linear regression model.

## Files
- `Retail_Sales_Analytics_DAV_Project.ipynb` — complete Google Colab/Jupyter notebook with code and explanations.
- `retail_sales.csv` — synthetic transaction dataset (1,500 rows) used by the notebook.

## Run in Google Colab
1. Download and unzip this project.
2. Open https://colab.research.google.com/
3. Select **File → Upload notebook** and upload `Retail_Sales_Analytics_DAV_Project.ipynb`.
4. In Colab, use the Files panel (folder icon) to upload `retail_sales.csv` into the session.
5. Run the notebook cells from top to bottom. If a library is missing, run `!pip install numpy pandas matplotlib seaborn scipy scikit-learn` in a cell.

Alternative: Upload both files to a GitHub repository, open the notebook on GitHub, and choose **Open in Colab** if available.

## Push to GitHub
1. Create a new empty repository on GitHub, for example `retail-sales-analytics-dav`.
2. Open a terminal in this unzipped project folder.
3. Run:

```bash
git init
git add .
git commit -m "Add retail sales analytics DAV mini project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/retail-sales-analytics-dav.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. If Git asks you to sign in, complete GitHub authentication.

## DAV syllabus mapping
- Data analytics lifecycle, types of analytics and data types: project introduction and dataset description.
- NumPy/Pandas, filtering, grouping and aggregation: data preparation and groupby sections.
- Mean, median, mode, variance, standard deviation and percentiles: descriptive statistics section.
- Normal/skewed distributions: histogram, box plot, skewness and kurtosis.
- Probability: empirical probability section.
- Correlation and covariance: correlation matrices, heatmap and scatter plot.
- Hypothesis testing: independent samples t-test and chi-square test.
- Visualization: histogram, box plot, bar chart, line chart, scatter plot and heatmaps.
- Univariate, bivariate and multivariate analysis: dedicated sections.
- Big Data: 5 Vs explained in the dataset context.

## Important note
The dataset is synthetic and created for academic practice. It is not actual customer or company data. The prediction model is a basic demonstration, not a production sales forecasting system.

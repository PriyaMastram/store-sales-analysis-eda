# Store Sales Analysis: Identifying Retail Growth Drivers

## 📌 Project Overview
This project analyzes store-level sales data to understand the impact of seasonal trends, holidays, and economic indicators. The goal is to provide actionable insights for retail inventory management and promotional strategy.

## 📊 Key Insights from EDA
* **The Holiday Effect:** Sales significantly spike during holiday weeks, confirming that retail performance is highly seasonal.
* **Markdown Correlation:** Analysis revealed that certain Markdowns (specifically 1 and 4) often move together, suggesting a "combined discount" strategy.
* **The Temperature Myth:** Using Simple Linear Regression, I found that temperature has almost zero influence ($R^2 \approx -0.0036$) on total sales volume, proving that weather might change *what* people buy, but not *how much* they spend in total.

## 🛠️ Tech Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
* **Analysis:** Exploratory Data Analysis (EDA), Correlation Analysis, Simple Linear Regression

* ## 📂 Project Structure
* `Store_Sales_Analysis.ipynb`: The complete data cleaning, visualization, and modeling workflow.
* `data/`: (Optional) Dataset used for the analysis.

* ## 🚀 How to Run
1. Clone the repo: `git clone https://github.com/your-username/store-sales-analysis-eda.git`
2. Install dependencies: `pip install pandas numpy matplotlib seaborn scikit-learn`
3. Run the Jupyter Notebook to view the visualizations.

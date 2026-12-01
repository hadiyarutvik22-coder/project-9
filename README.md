[README (9).md](https://github.com/user-attachments/files/35656065/README.9.md)
# 📊 Sales Data Analyzer

A menu-driven Python project for loading, exploring, cleaning, analyzing, and visualizing sales data stored in CSV files. It uses **Pandas**, **NumPy**, **Matplotlib**, and **Seaborn** to perform data operations and generate charts.

## ✨ Features

- 📥 Load CSV data and preview records.
- 🔎 Explore rows, columns, data types, DataFrame information, and descriptive statistics.
- 🧹 Handle missing data by filling numeric values with the mean, dropping incomplete rows, or replacing missing values.
- 🧮 Perform DataFrame operations:
  - Add, subtract, multiply, and divide values in a numeric column.
  - Combine two CSV files.
  - Split data into separate CSV files by a selected column.
  - Search, sort, and filter records.
- 📈 Calculate aggregate statistics and regional sales totals.
- 📊 Generate six visualizations: bar chart, pie chart, line chart, scatter plot, histogram, and correlation heatmap.
- 💾 Save generated charts in a `Visualizations` folder.
- 📄 Save processed data as a CSV file.
- 🧾 Create a sales pivot table by region and product.
- 🔢 Demonstrate NumPy array conversion, indexing, slicing, splitting, and concatenation.

## 🛠️ Technologies Used

- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 📦 Installation

Install Python 3, open a terminal in the project folder, and install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn
```

## ▶️ How to Run

```bash
python "project 9.py"
```

When prompted, enter the path to your CSV file, for example:

```text
sample_sales_data.csv
```

The screenshots show a dataset with columns such as `Date`, `Product`, `Sales`, `Region`, and `Profit`. Some menu operations require particular columns to be present.

## 📋 Main Menu

| Option | Operation |
|---|---|
| 1 | Load Data |
| 2 | Explore Data |
| 3 | DataFrame Operations |
| 4 | Clean Data |
| 5 | Statistics |
| 6 | Visualization |
| 7 | Save Charts |
| 8 | Save Results |
| 9 | Pivot Table |
| 10 | NumPy Operations |
| 11 | Exit |

## 🖼️ Screenshots

### 📊 Charts and Visualizations

**1. Sales by Product**

![Sales by Product](screenshots/01_sales_by_product.webp)

**2. Sales by Region**

![Sales by Region](screenshots/02_sales_by_region.webp)

**3. Sales Over Time**

![Sales Over Time](screenshots/03_sales_over_time.webp)

**4. Sales vs Profit**

![Sales vs Profit](screenshots/04_sales_vs_profit.webp)

**5. Sales Distribution**

![Sales Distribution](screenshots/05_sales_distribution.webp)

**6. Correlation Heatmap**

![Correlation Heatmap](screenshots/06_correlation_heatmap.webp)

### 💻 Program Output

**7. Load Data**

![Load Data](screenshots/07_load_data.webp)

**8. Explore Data**

![Explore Data](screenshots/08_explore_data.webp)

**9. DataFrame Operations**

![DataFrame Operations](screenshots/09_dataframe_operations.webp)

**10. Statistics**

![Statistics](screenshots/10_statistics.webp)

**11. Pivot Table**

![Pivot Table](screenshots/11_pivot_table.webp)

**12. Exit Program**

![Exit Program](screenshots/12_exit.webp)

## 📁 Project Structure

```text
Sales_Data_Analyzer_Project/
├── project 9.py
├── README.md
└── screenshots/
    ├── 01_sales_by_product.webp
    ├── 02_sales_by_region.webp
    ├── 03_sales_over_time.webp
    ├── 04_sales_vs_profit.webp
    ├── 05_sales_distribution.webp
    ├── 06_correlation_heatmap.webp
    ├── 07_load_data.webp
    ├── 08_explore_data.webp
    ├── 09_dataframe_operations.webp
    ├── 10_statistics.webp
    ├── 11_pivot_table.webp
    └── 12_exit.webp
```

## 📝 Notes

- Load a suitable CSV file before choosing data operations.
- Charts are generated only when the required columns are available.
- Choose **Save Charts** after running **Visualization**.
- Split CSV files are written to `Split_Data/`; saved charts are written to `Visualizations/`.

## 👨‍💻 Author

Created as a Python data analysis project.

---

⭐ **Thank you for checking out the Sales Data Analyzer!**

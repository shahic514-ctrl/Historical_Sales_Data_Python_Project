# Historical Sales Data Analysis Using Python

## Project Overview
A beginner-friendly data analytics project that loads historical sales CSV data, cleans it, explores key metrics, creates reports, and generates visualizations.

## Tools
- Python
- Pandas and NumPy
- Matplotlib and Seaborn

## Setup
1. Install Python.
2. Open Command Prompt in this project folder.
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Open `main.py` and confirm the `DATA_PATH` points to your CSV file.
5. Run:
   ```bash
   python main.py
   ```

## Outputs
The script creates:
- `Output/Cleaned_Sales_Data.csv`
- `Output/Missing_Values_Report.csv`
- `Output/Descriptive_Statistics.csv`
- Monthly, category and top-product reports when matching columns are detected
- Charts in `Visualizations/`
- `Output/Business_Insights.txt`

## Note
The script tries to detect common date, sales, quantity, product and category column names automatically. If your dataset uses unusual column names, update the detected column variables in `main.py`.

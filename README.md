# Retail Sales Forecasting and Promotion Optimization

## Project Overview

This project implements a comprehensive machine learning solution for retail sales forecasting and promotional optimization. It analyzes historical sales data from 45 stores across multiple departments to predict sales, evaluate promotional effectiveness, and provide strategic business recommendations.

## Project Structure

```
IITM_Project1/
├── sales data-set.csv          # Historical weekly sales data
├── Features data set.csv       # Promotional and economic features
├── stores data-set.csv         # Store characteristics
├── retail_sales_forecasting.ipynb  # Main Jupyter notebook
├── Business_Report.md          # Business report (can be converted to PDF)
├── requirements.txt            # Python dependencies
└── README.md                   # This file
```

## Features

### 1. Sales Prediction
- Predicts weekly department-level sales using multiple regression models
- Models include: Linear Regression, Random Forest, and Gradient Boosting
- Evaluates model performance using MAE, RMSE, and R² metrics

### 2. Promotional Analysis
- Analyzes effectiveness of 5 markdown campaigns (MarkDown1-5)
- Evaluates markdown impact by store type and holiday periods
- Identifies departments with highest promotional ROI

### 3. Store/Department Segmentation
- K-Means clustering to identify distinct segments
- Segments based on sales behavior and promotional sensitivity
- Enables targeted marketing strategies

### 4. Economic Impact Assessment
- Analyzes CPI and unemployment rate effects on sales
- Examines seasonal patterns and holiday impacts
- Provides insights for economic condition-based planning

### 5. Anomaly Detection
- Identifies underperforming store-department combinations
- Uses residual analysis from predictive models
- Benchmarks performance across store types

### 6. Strategic Recommendations
- Data-driven recommendations for promotional budget allocation
- Store type-specific strategies
- Seasonal and holiday planning guidance

## Installation

### Prerequisites
- Python 3.8 or higher
- Jupyter Notebook or JupyterLab

### Setup

1. **Create and activate virtual environment** (if not already done):
```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
# On macOS/Linux:
source venv/bin/activate
# On Windows:
# venv\Scripts\activate
```

2. **Install required packages**:
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

3. **Launch Jupyter Notebook**:
```bash
jupyter notebook
```

4. **Open `retail_sales_forecasting.ipynb`** and run all cells

### Quick Start

If the environment is already set up:
```bash
# Activate the virtual environment
source venv/bin/activate  # macOS/Linux
# or
venv\Scripts\activate     # Windows

# Launch Jupyter
jupyter notebook
```

## Usage

### Running the Notebook

1. **Data Loading**: The notebook automatically loads the three CSV files
2. **Data Preparation**: Merges datasets, handles missing values, and performs feature engineering
3. **Exploratory Analysis**: Generates visualizations and statistical summaries
4. **Modeling**: Trains and evaluates multiple regression models
5. **Clustering**: Performs store-department segmentation
6. **Business Insights**: Generates actionable recommendations

### Key Sections

- **Section 1**: Problem Understanding & Setup
- **Section 2**: Data Preparation and Feature Engineering
- **Section 3**: Exploratory Data Analysis (EDA)
- **Section 4**: Modeling (Linear Regression, Random Forest, Gradient Boosting)
- **Section 5**: Model Evaluation and Comparison
- **Section 6**: Clustering Analysis
- **Section 7**: Business Insights and Analysis
- **Section 8**: Final Summary and Strategic Recommendations

## Business Report

The `Business_Report.md` file contains a comprehensive business report suitable for management review. To convert to PDF:

1. Use a markdown-to-PDF converter (e.g., Pandoc, Markdown PDF extension in VS Code)
2. Or use online tools like Dillinger.io or Markdown to PDF

### Converting to PDF using Pandoc:
```bash
pandoc Business_Report.md -o Business_Report.pdf
```

## Key Findings

### Model Performance
- **Best Model**: Random Forest Regressor
- High predictive accuracy with strong R² scores
- Reliable forecasts for weekly sales planning

### Promotional Insights
- **Store Type A** shows highest ROI for markdowns
- **Holiday periods** demonstrate 2-3x sales lift
- **Department-specific** analysis reveals optimal allocation strategies

### Strategic Recommendations
1. Optimize promotional budget allocation by store type
2. Increase holiday period markdown spending
3. Implement segmentation-based marketing
4. Monitor economic indicators for adaptive planning
5. Focus resources on high-ROI segments

## Expected Outcomes

After running the notebook, you will have:

1. **Predictive Models**: Trained models for sales forecasting
2. **Performance Metrics**: MAE, RMSE, R² scores for model comparison
3. **Feature Importance**: Understanding of key sales drivers
4. **Segmentation**: Clustered store-department groups
5. **Business Insights**: Actionable recommendations for optimization
6. **Visualizations**: Comprehensive charts and graphs for presentation

## Technical Details

### Models Implemented
- **Linear Regression**: Baseline model with interpretable coefficients
- **Random Forest Regressor**: Ensemble method capturing non-linear relationships
- **Gradient Boosting Regressor**: Sequential learning for complex patterns

### Evaluation Metrics
- **MAE (Mean Absolute Error)**: Average prediction error in dollars
- **RMSE (Root Mean Squared Error)**: Penalizes larger errors more
- **R² Score**: Proportion of variance explained by the model

### Clustering Method
- **K-Means Clustering**: Identifies 4 distinct segments
- Features: Sales, markdowns, store characteristics, economic indicators

## Data Description

### sales data-set.csv
- **Store**: Store number (1-45)
- **Dept**: Department number
- **Date**: Week-ending date
- **Weekly_Sales**: Target variable (sales in dollars)
- **IsHoliday**: Boolean indicating holiday week

### Features data set.csv
- **Store**: Store number
- **Date**: Week-ending date
- **Temperature**: Average regional temperature (°F)
- **Fuel_Price**: Regional fuel cost
- **MarkDown1-5**: Promotional markdown spending (5 campaigns)
- **CPI**: Consumer Price Index
- **Unemployment**: Regional unemployment rate
- **IsHoliday**: Boolean indicating holiday week

### stores data-set.csv
- **Store**: Store number
- **Type**: Store type (A, B, or C)
- **Size**: Store size in square feet

## Limitations and Future Work

### Current Limitations
- Some markdown data missing (filled with 0)
- Limited temporal patterns in historical data
- External factors (competition, local events) not captured

### Future Enhancements
- Time series models (ARIMA, LSTM) for temporal forecasting
- Additional feature engineering (lag features, rolling averages)
- Real-time model deployment and monitoring
- A/B testing framework for promotional strategies
- Price optimization models

## Contact and Support

For questions or issues:
- Review the notebook comments and markdown cells
- Check the Business Report for detailed insights
- Ensure all dependencies are installed correctly

## License

This project is for educational and business analysis purposes.

---

**Project Status**: ✅ Complete  
**Last Updated**: December 2024  
**Version**: 1.0

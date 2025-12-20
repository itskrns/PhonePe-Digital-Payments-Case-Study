<h2>PhonePe Digital Payments Case Study – Python Project</h2>

PROJECT OVERVIEW
This project analyzes PhonePe digital payment transactions and user demographics across Indian states and districts using Python. The analysis focuses on transaction trends, user adoption, device usage, and regional patterns, with a detailed drill-down on the state of Haryana. The complete analysis is implemented in a Jupyter Notebook.

ROLE AND TOOLS

- Role: Data Analyst (Project Owner)
- Tools: Python, Pandas, NumPy, Matplotlib, Seaborn

BUSINESS OBJECTIVE

- Understand drivers of digital payment adoption across regions
- Analyze transaction growth and user behavior patterns
- Validate data consistency between state-level and district-level reports

DATA SOURCES
File: phonepe_transactions.xlsx

Data includes:

- State-level transactions, transaction amount, registered users, app opens
- Transaction type split (P2P, Recharge & Bills, Merchant Payments, etc.)
- District-level transactions and users
- District demographics such as population, area, and density
- Device brand usage by state, year, and quarter

DATA UNDERSTANDING AND QUALITY CHECKS

- Verified dataset structure using head, tail, and sample records
- Reviewed data types and summary statistics
- Calculated missing value percentages and flagged high-missing columns
- Counted unique states and districts and identified states with highest district coverage

EXPLORATORY DATA ANALYSIS

- Analyzed year-wise transaction and amount trends by state
- Identified top 5 and bottom 5 states by transaction volume
- Determined dominant transaction type for each state and year
- Identified most-used device brands based on registered users
- Calculated average transaction value by state
- Created a Year–Quarter period variable for time-series analysis
- Analyzed app usage and transaction type distribution for Haryana

DATA VALIDATION AND CONSISTENCY

- Aggregated district-level transactions, amounts, and users
- Merged district aggregates with state-level data on State–Year–Quarter
- Computed differences to identify mismatches between district and state totals
- Flagged inconsistent records for validation

ADVANCED ANALYSIS

- Computed users-to-population ratio by merging user data with demographics
- Analyzed relationship between population density and transaction volume
- Calculated average transaction amount per registered user by state
- Computed device-brand user share within each state
- Performed Haryana-specific deep-dive analysis

VISUALIZATIONS

- Time-series line charts for transactions and transaction amounts
- Bar charts for transaction types, device brands, and state comparisons
- Scatter plots for population density versus transaction volume

KEY INSIGHTS

- Transaction value growth in Haryana outpaces transaction count growth, indicating rising ticket sizes
- Peer-to-peer payments form the largest share of transactions
- Population density shows weak correlation with transaction volume, indicating widespread digital adoption
- States such as Telangana, Karnataka, Andhra Pradesh, Rajasthan, and Delhi show higher average transaction values
- Android devices dominate PhonePe usage, with Xiaomi and Samsung leading in Haryana

HOW TO USE

- Open the Jupyter Notebook
- Ensure the dataset is available in the same directory
- Run cells sequentially to reproduce the analysis

FUTURE IMPROVEMENTS

- Extend analysis to newer PhonePe data releases
- Add predictive modeling for transaction growth
- Build an interactive dashboard for business users

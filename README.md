PhonePe Digital Payments Case Study – Python Project

Project Overview
This project analyzes PhonePe digital payment transactions and user demographics across Indian states and districts using Python. The analysis focuses on understanding transaction trends, user behavior, device usage, and regional adoption patterns, with a deeper drill-down into the state of Haryana. The entire analysis is performed in a Jupyter Notebook using Python-based data analysis and visualization libraries.

Role: Data Analyst (Project Owner)
Tools Used: Python, Pandas, NumPy, Matplotlib, Seaborn

Business Objective
The objective of this case study is to help digital payments stakeholders understand how transaction volumes, transaction value, device usage, and population factors influence adoption of UPI-based payments across regions. The project also validates data consistency between state-level and district-level aggregates to ensure reporting accuracy.

Datasets and Structure
The analysis uses multiple sheets from the file phonepe_transactions.xlsx, each loaded into separate DataFrames.

State-level Data
Includes transactions count, transaction amount, average transaction value, registered users, app opens, and transaction-type split.

District-level Data
Includes district-wise transactions, amount, registered users, app opens, and demographic attributes such as population, area, and density.

Device Data
Contains device brand usage by state, year, quarter, and registered users.

Initial Data Checks
Verified data structure using head, tail, and mid-sample views
Reviewed data types and summary statistics
Calculated missing value percentages and identified columns with highest missingness
Counted unique states and districts and identified the state with the highest number of districts

Exploratory Data Analysis
Computed year-wise transaction and amount trends by state
Identified top 5 and bottom 5 states by transaction volume
Determined the most frequent transaction type per state and year
Identified the most popular device brand in each state based on registered users
Extracted the most populated district per state and visualized population distribution
Calculated average transaction value by state and ranked states accordingly
Created a Year–Quarter period variable to analyze app opens over time
Analyzed transaction type distribution for the latest period in Haryana

Data Consistency and Validation
Aggregated district-level totals for transactions, amount, and users
Merged aggregated district data with state-level data
Computed differences to identify mismatches between district and state totals
Flagged and listed inconsistent records for further validation

Advanced Analysis
Merged state users data with aggregated population to compute users-to-population ratio by state
Analyzed the relationship between population density and transaction volume using correlation and scatter plots
Calculated average transaction amount per registered user for each state
Computed device-brand user share within each state and visualized brand-wise distribution for Haryana

Visualizations
Time-series line chart showing transactions and transaction amount for Haryana across Year–Quarter
Pie chart showing transaction type share in Haryana for a selected period
Bar chart displaying district-wise population density for Haryana
Additional bar and scatter plots supporting state-level and district-level insights

Key Insights
Transaction amounts in Haryana are growing faster than transaction counts, indicating increasing ticket sizes and deeper adoption after Covid
Peer-to-peer payments dominate Haryana transactions, followed by recharge and merchant payments
Population density shows a weak correlation with transaction volume, indicating widespread digital adoption beyond dense urban areas
States such as Telangana, Karnataka, Andhra Pradesh, Rajasthan, and Delhi show higher average transaction values
Android devices dominate PhonePe usage, with Xiaomi and Samsung being the most used brands in Haryana

How to Use the Notebook
Open the Jupyter Notebook and run cells sequentially
Ensure the Excel dataset is present in the same directory or update file paths accordingly
Use generated plots and tables to explore state-wise and district-wise payment behavior

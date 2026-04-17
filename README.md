🚦 Urban Mobility & Economic Productivity in Latin America (2024)
Analyzing the relationship between urban congestion and economic output across major Latin American cities using real-world data from TomTom and the OECD.

📋 Overview
This project explores whether cities with higher traffic congestion also tend to have higher or lower economic productivity (GDP per capita). By combining mobility indicators with macroeconomic data, the analysis identifies cities where transport infrastructure investment could improve both productivity and quality of life.

📊 Data Sources
SourceDescriptionKey VariablesTomTom Traffic IndexReal-time and historical congestion metricsJams delay, traffic index, jam length (km), travel time per 10 kmOECD Cities DatabaseSocioeconomic indicators for metropolitan areasGDP per capita, unemployment rate, population, air pollution (PM2.5)

🔧 Methodology

Data loading & exploration — Inspected structure, types, and missing values in both datasets.
Cleaning & standardization — Renamed columns to snake_case, fixed numeric formats (European-style decimals), and parsed datetime fields.
Filtering — Kept only 2024 records for both datasets.
Aggregation — Calculated city-level annual averages for all traffic metrics.
Merging — Inner join on city and year to combine mobility and economic indicators.
Visualization & analysis — Boxplots, histograms, and bar charts to explore distributions and relationships.
Export — Clean merged dataset exported as CSV for further use.

🛠️ Tech Stack

Python 3 — pandas, NumPy, Matplotlib, Seaborn
Jupyter Notebook

📁 Repository Structure
├── S5_ladb_mobility_economy_project_student.ipynb   # Main analysis notebook
├── ladb_mobility_economy_2024_clean.csv             # Cleaned output dataset
└── README.md

📌 Key Findings

Traffic congestion and GDP per capita do not show a simple linear relationship — some high-GDP cities manage congestion well, while others do not.
Latin American cities exhibit wide variation in travel delay and jam duration, suggesting different infrastructure maturity levels.
The analysis highlights specific cities where targeted mobility investment could yield the greatest economic returns.

👤 Author
Daniel Villamil
Data Analytics | International Development | Bogotá, Colombia
GitHub
📄 License
This project is for educational purposes as part of the TripleTen Data Analytics Bootcamp.

# Global Fossil CO₂ Emissions Analysis (1750–2021)

## Overview
This project performs an exploratory data analysis (EDA) of global CO₂ emissions using 
country-level data from 1750 to 2021. The analysis examines global trends over time, identifies 
top-emitting countries, compares emissions by source, and evaluates the relationship between total and 
per-capita emissions.

## Dataset
The data used in this project is obtained from:

Andrew, R. M. (2022). *Global fossil CO₂ emissions by country (2002–2022)* [Data set]. Zenodo.  
https://doi.org/10.5281/zenodo.7215364

## Tools and Libraries
- Python  
- pandas  
- matplotlib
- Jupyter Notebook  

## Analysis Performed
- Data cleaning and preprocessing  
- Aggregation of emissions by year and country
- Visualisation of global emission trends
- Comparison of emission sources (coal, oil, gas, etc.)
- Analysis of per-capita versus total emissions

## Key Insights
- Global CO₂ emissions increased exponentially from 1750-2021.
- A small number of highly-populated countries dominate the contribution to carbon footprint
- Coal is the most dominant source of carbon footprint worldwide
- Per-capita emissions show a very different result from total emissions, with some much smaller, oil-rich countries having disproportionately higher share of carbon footprint.
- Both total and per-capita emissions are key to deciphering the root causes of carbon footprint, and proposing solutions to it.

## Corrections
- Source totals in section 6 were roughly double-counted, since it initially included Global and International Transport in the 'Country' column; the shares (percentage) for contribution by each source were unaffected, but not their absolute values. 

## How to Run
1. Clone this repository  
2. Install required libraries (`pandas`, `matplotlib`)  
3. Open `CO2_Emissions_EDA.ipynb` in Jupyter Notebook

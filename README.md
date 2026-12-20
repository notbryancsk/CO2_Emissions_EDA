# Global Fossil CO₂ Emissions Analysis (1750–2021)
An exploratory data analysis of country-level and global fossil CO2 emissions from 1750-2021, using Python, pandas and matplotlib.


## Questions
1. How have global emissions changed over time, and has growth been constant, exponential, or neither?
2. Which countries emit the most from 2000-2021?
3. Which fuel type contributes most?
4. How do per-capita emissions relate/compare to total emissions?


## Dataset
The data used in this project is obtained from:

Andrew, R. M., & Peters, G. P. (2022). The Global Carbon Project's fossil CO₂ emissions dataset (Version 2022v27) [Data set]. Zenodo.
https://doi.org/10.5281/zenodo.7215364


## Key Insights
- **Growth has not been constant**. On a log plot, the annual growth rate rose through the 19th century, peaking at roughly 4.9% per year in 1850-1874, and has stayed lower than 2% since mid-1970s. The largest single-year drop came in 2020 (about a 1.8Gt reduction, likely due to COVID-19). Emissions were back to the 2019 level in 2021.
- **Two countries dominate total emissions**. China and the USA together emitted about 300,000Mt in 2000-2021, way ahead of the following countries of India, Russia, and Japan.
- **Coal is the most dominant source of carbon footprint worldwide**, at about 47% of all fossil CO₂ emissions, followed by oil (33%) and gas (15%).
- **Total and per-capita emissions are only moderately associated.** Pearson r value is a weak 0.14 since a few very large emitters dominate it; whereas Spearman rank correlation is a stronger 0.40. Small oil-producing countries in the Middle East such as Qatar and Kuwait have the highest per-capita emissions despite much smaller total emissions.


## Corrections
- **Mean imputation removed**. Missing values were initially filled with each column's mean, and that gave many early-year records modern values. They are now left as NaN, which pandas skips. Most missing values are before 1900.
- **Double counting in source totals**. Source totals in section 6 initially summed every row, including the Global (and International Transport) aggregate rows, so each country's emissions were counted twice; the shares (percentage) for contribution by each source were unaffected, but not their absolute values. A check cell now confirms that the country sum is within 2.5% of the Global total; this remaining gap is international shipping and aviation.
- **Exponential growth of total emissions claim tested**. The hypothesis before was that growth in emission between 1750-2021 is exponential. A log-scale plot and a growth-rate table every 25-year period show that the rate changes substantially, and now the conclusion correctly describes that.
- **Outlier handling**. The six extremely large emitters were initially dropped to zoom into the bulk of the scatter plot. Now all countries are kept in the plot as the log-log scale is used. Spearman coefficient is obtained as well as Pearson. 11 entities that had no data in 2000-2021 are removed, as they show 0 instead of 'no data' after using `groupby().sum()`.
- **Units**: all totals are now in Mt instead of tonnes; per-capita values are now in tonnes per person, instead of a mix of tonnes and Mt.


## How to Run
```bash
git clone https://github.com/notbryancsk/CO2_Emissions_EDA.git
cd CO2_Emissions_EDA
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook CO2_emissions_EDA.ipynb
```
On macOS/Linux, use `source .venv/bin/activate` instead.


## Possible extensions
- Time-series forecasting of emissions
- Regional clustering of countries
- Linking emissions to GDP and population
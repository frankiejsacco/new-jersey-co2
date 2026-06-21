# New Jersey Municipality & County CO2 Emissions
Analyzing 2023 data at the county and municipality levels in New Jersey on CO2 emissions and CO2 per capita

--

This project takes a look at emissions data for the state of New Jersey during the 2023 calendar year in an effort to determine which areas are the highest and lowest emitters, which sectors produce the most emissions state-wide, and what impact population and land area have on emissions release. Findings will help identify highest-emitting municipalities and areas to target in order to most effectively mitigate carbon release in the future.

## Dataset
- **Source:** [Municipal Energy Use in New Jersey](https://gisdata-njdep.opendata.arcgis.com/datasets/njdep::municipal-energy-use-in-new-jersey/explore?location=40.141599%2C-74.738755%2C7)
- **Size:** 564 rows, 40 columns

--

## Research Questions

Q1: What municipalities are the top emitters in each county, and what are their averages?

Q2: Is there a correlation between higher emissions and larger land area?

Q3: Does population size have a correlation with higher total CO2 emissions?

Q4: Which municipalities emit the most CO2 per capita, and what do they have in common?

Q5: What sector is the largest average emitter of CO2 state-wide?

--

## Hypotheses

- Top emitters are likely municipalities with high population density and major ccities/event hubs
- Higher emissions are more influenced by factors such as population or vehicle usage
- Population size likely has an impact on CO2 emissions per metric tons
- Highest-emitting municipalities are more likely to be large cities than more rural areas
- Commercial & Industrial Electricity is likely the most consistently high-emitting sector statewide

--

## Methodology

- Loaded and queried database into MySQL Workbench to extract data and key insights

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

- Top emitters are likely municipalities with high population density and major cities/event hubs
- Population size likely has an impact on CO2 emissions per metric tons
- Highest-emitting municipalities are more likely to be large cities than more rural areas
- Commercial & Industrial Electricity is likely the most consistently high-emitting sector statewide

--

## Methodology

- Loaded and queried database into MySQL Workbench to extract data and key insights
- Utilized window functions such as ROW_NUMBER and NTILE in SQL to determine highest-emitting counties and municipalities
- Developed multiple Tableau dashboards, using visuals such as scatterplots and bar charts to display primary factors of emissions

## Key Insights
- The highest-emitting municipality is Linden City, which has a notably high population density and is a major historical industrial hub
- Population size does have a correlation with rising CO2 emissions; the highest-emitting counties have a populace of well over 800,000
- Large cities dominated among the highest-emitters; the lowest were consistently found in rural counties, such as Sussex
- Commercial & Industrial Electricity did indeed make up the largest share of emissions, with the natural gas sector not far behind

## Visualizations

Tableau dashboards were utilized to tell a comprehensive story:

![Dashboard 1](dashboard1.png)  
- This dashboard provides an overview of located-based CO2 data. We can see the highest emitters at both the municipality and county level, as well as county emissions placed into quartiles, and what percentage of overall statewide emissions they produce.

![Dashboard 2](dashboard2.png)  
- Dashboard 2 pivots from asking "where are emissions higher?" to "why are emissions higher?" Here, we look at potential leading factors for statewide emissions. Trend lines are key here -- on top, we see that there is generally no correlation with county size, as the largest emitters tend to be counties that are smaller by mileage. By contrast, on the bottom, we see that larger population size may play a role; the highest two emitters also happen to have the largest populations in the state.

![Dashboard 3](dashboard3.png)  
- We've answered the "where", and we've answered the "why" - now, dashboard 3 seeks to answer the "what". Specifically, "what energy sectors lead the way in emissions statewide?" We can see that, as hypothesized, Commercial and Industrial emissions are dominant, specifically from electricity. In fact, together with natural gas, Commercial and Industrial dominate the overall share of statewide emissions, responsible for a whopping 72.6%. Overall, the natural gas sector edges out electricity as the highest-emitting sector, responsible for just over 50% of emissions statewide.

## Conclusions & Recommendations
- Focus emission reduction efforts specifically in highest-emitting counties initially; place emphasis on curtailing their most reliant sectors
- Encourage sustainability practices in areas with higher population, such as public transportation usage, solar panel installation, and reduction of wasteful home energy use
-  Importantly, do not place all emissions reduction responsibility at the hands of the citizens and hold corporations accountable; with the highest-emitting sector being Commercial & Industrial, contact and share findings and recommendations with businesses statewide, especially those in high-emitting municipalities
- Continue to closely monitor emission levels going forward; identify municipalities/counties making marked progress in their reduction efforts and aim to replicate their strategies in other regions

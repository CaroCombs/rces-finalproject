# Final Project for GR6901, Research Computing for Earth Sciences

## Scientific Question
This projects looks at emissions of nitrous oxide ($N_{2}O$) from agricultural soil in the United States.

## Dataset
This project examines the publicly-available meta dataset ["Soil Nitrous Oxide Emissions Data for Estimating soil N2O emissions induced by organic and inorganic fertilizer inputs using a Tier-2, regression-based meta-analytic approach for U.S. agricultural lands"](https://doi.org/10.13012/B2IDB-9808669_V1).

To complete my analysis, some other data files are also used:

- A csv of US counties and their coordinates posted on [GitHub](https://gist.github.com/russellsamora/12be4f9f574e92413ea3f92ce1bc58e6)
- A GeoTIFF of the 33 simplified global Agro-Ecosystem Zones (AEZs) at 5 arc-minute resolution from the
[FAO Data Viewer](https://gaez.fao.org/pages/data-viewer)
- A shapefile of the United States from the [US Census Bureau](https://www.census.gov/geographies/mapping-files/time-series/geo/carto-boundary-file.html)

## Analysis
First I look at what kind of data is included in the meta-dataset. I plot the study locations on a map of agro-ecosystem zones (AEZs) to recreate a figure from the meta-analysis paper, and then make other plots to see the types of crops and the spread of several soil variables among observations in the dataset.

Then I use the data itself to look at drivers of agricultural soil $N_{2}O$ emissions, such as tillage practices, soil texture, and fertilizer type. 

## Outcomes
The code in this notebook produces 8 figures. 
1) A map of study locations and AEZs
2) A bar chart of the number of studies within each AEZ
3) A pie chart of the crops measured in the dataset
4) A bar chart of the crops measured in the dataset
5) Histograms of Soil Organic Carbon and topsoil Total Nitrogen observations within the dataset
6) A histogram and Q-Q plot of $N_{2}O$ emission observations in the dataset, to determine whether they are normally distributed
7) Bar charts of the 95% Confidence Intervals (CIs) of $N_{2}O$ emissions between site characteristics 
8) Bar charts of the 95% Confidence Intervals (CIs) of $N_{2}O$ emissions between management practices
# Data Visualization: Bias Detection and Sensitivity Analysis

**Author:** Holly Lam  
**Program:** Master of Business Administration (MBA)  
**University:** Utica University  
**Completed:** December 2026

## Project Overview

This project revisits three previous data visualizations to improve analytical accuracy, readability, and transparency using Python and Seaborn.

The objective is to demonstrate how visualization techniques, filtering assumptions, and data validation influence interpretation and decision-making.

## Project Objectives

- Improve visualization clarity and accessibility.
- Identify potential selection bias.
- Evaluate data distributions and purchasing patterns.
- Conduct sensitivity analysis.
- Validate analytical assumptions and results.
- Communicate data limitations responsibly.

## Tools and Technologies

- Python
- Seaborn
- Statistical Data Visualization
- Exploratory Data Analysis (EDA)
- Geospatial Data Validation
- Sensitivity Analysis

## Visualization 1: Revenue Distribution

Replaced a dot plot with a violin plot to reveal revenue distributions, variability, medians, and quartiles across five countries.

A signed logarithmic transformation was applied to retain negative, zero, and positive revenue values.

### Key Findings

- The Netherlands had the highest average revenue per invoice line at £120.06.
- The United Kingdom had an average revenue of £16.53.
- Averages alone may conceal important purchasing patterns.

## Visualization 2: Purchasing Concentration

Replaced an overlapping scatter plot with a two-dimensional histogram to improve the interpretation of purchasing patterns.

### Key Findings

- Analyzed 492,128 invoice lines within selected markets and transaction ranges.
- Approximately 29.44% of observations fell within a single histogram bin.
- Density-based visualization improved the visibility of purchasing concentrations.

## Visualization 3: Potential Selection Bias

Developed an annotated heatmap to evaluate how different filtering assumptions affect recorded campsite capacity in Great Smoky Mountains National Park.

### Key Findings

- Boundary filtering reduced Deep Creek's recorded capacity by 2.97%.
- Access filtering reduced Cataloochee's recorded capacity by 40.74%.
- Filtering decisions can significantly influence analytical conclusions and management priorities.

## Data Validation and Sensitivity Analysis

Verified coordinate reference systems and spatial datums before conducting boundary sensitivity tests.

| Boundary Tolerance | Included Sites | Capacity |
|---|---:|---:|
| 0 meters | 87 | 933 |
| 25 meters | 87 | 933 |
| 50 meters | 87 | 933 |
| 100 meters | 87 | 933 |
| 150 meters | 88 | 939 |
| 250 meters | 89 | 945 |

These results demonstrate the importance of validating assumptions before excluding records. Boundary tolerance testing does not establish a corrected legal boundary.

## Limitations

- Unequal sample sizes across countries.
- Sensitivity to histogram bin sizes.
- Selected markets and transaction ranges.
- Potential geospatial measurement uncertainty.
- Filtering assumptions may influence interpretation.

## Dataset Sources

- [UCI Online Retail Dataset](https://doi.org/10.24432/C5BW33)
- [National Park Service Backcountry Campsites](https://public-nps.opendata.arcgis.com/datasets/ccf397e574844ee99aa77041533c6379/explore)

## AI Disclosure

AI-assisted tools were used to support coding and visualization development.

## Conclusion

Effective data visualization goes beyond creating visually appealing charts. It requires questioning assumptions, validating results, identifying potential biases, and communicating limitations responsibly to support informed decision-making.

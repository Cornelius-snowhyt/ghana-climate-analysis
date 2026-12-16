# ghana-climate-analysis
A preliminary time-series analysis of Ghana's monthly temperature data from 1901 to 2025 using Python.
# Ghana Climate Analysis: Exploring Temperature Trends (1901–2025)

**Author:** Cornelius Appia-Kubi  
**GitHub:** [Cornelius-Snowhyt](https://github.com/cornelius-snowhyt)

## 1. Project Overview

Climate change is one of the major environmental challenges facing the world today. Understanding long-term temperature patterns is important for identifying changes in climate conditions and informing environmental discussions and decision-making.

This project explores historical monthly temperature data for Ghana covering the period **1901–2025**. Using Python and data analysis techniques, the project examines temperature patterns, annual averages, decadal variations and the long-term direction of temperature change.

This is a preliminary time-series analysis that provides a foundation for more advanced climate research.

## 2. Problem Statement

How have temperature patterns in Ghana changed over the period 1901–2025, and what trends can be observed from the historical temperature records?

## 3. Project Objectives

The main objectives are to:

- Explore historical monthly temperature records for Ghana.
- Examine the overall distribution of temperature values.
- Investigate annual average temperature patterns.
- Identify long-term temperature trends using linear regression.
- Compare temperature variations across decades.
- Communicate findings through appropriate data visualisations.

## 4. Dataset Description

The dataset contains monthly temperature observations for Ghana spanning January 1901 to December 2025.

- **Country:** Ghana
- **Time coverage:** 1901–2025
- **Frequency:** Monthly
- **Number of observations:** 1,500
- **Main variable:** Temperature (°C)

## 5. Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- SciPy

## 6. Methodology

The analysis followed these stages:

1. Data loading and inspection.
2. Reshaping the dataset into a time-series structure.
3. Descriptive statistical analysis.
4. Monthly temperature visualisation.
5. Calculation of annual average temperatures.
6. Application of a 12-month centred rolling average.
7. Linear regression to examine the long-term trend.
8. Decadal temperature aggregation and comparison.

## 7. Key Findings

The preliminary analysis produced the following findings:

- The average monthly temperature across the full dataset was approximately **27.35°C**.
- The annual temperature series shows considerable variation over time.
- Linear regression produced a positive temperature trend of approximately **0.069°C per decade**.
- The regression model had an R-squared value of approximately **0.325**.
- The 2020–2025 period had the highest average temperature among the calculated decadal groups.

These findings suggest an overall upward temperature trend in the historical records examined.

## 8. Conclusion

The analysis provides an initial understanding of Ghana's historical temperature patterns over more than a century.

The positive regression trend and higher recent decadal averages indicate an upward movement in recorded temperatures. However, further statistical investigation is necessary to establish the robustness of this trend and examine seasonal patterns and other climate-related factors.

This preliminary project serves as a starting point for a more comprehensive investigation into climate change in Ghana.

## 9. Limitations and Future Work

This project focuses primarily on exploratory analysis and linear trend estimation.

Future work will include:

- Temperature anomaly analysis.
- Seasonal temperature comparisons.
- More advanced statistical trend tests.
- Investigation of possible autocorrelation.
- Examination of climate patterns using additional environmental variables.

## 10. Author

**Cornelius Appia-Kubi (Cornelius-Snowhyt)**

An aspiring data scientist with a background in mathematics education and a growing interest in using data science to investigate real-world problems, particularly climate change.

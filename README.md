
# Hotel Booking Cancellation Analysis

### Statistical Analysis | Exploratory Data Analysis | Python

## Project Overview

Hotel booking cancellations can affect revenue, occupancy forecasting, and operational planning. When a reservation is canceled, a room may remain unoccupied, making it difficult for hotels to estimate actual occupancy and schedule staff efficiently.

This project investigates the patterns and characteristics associated with hotel booking cancellations using exploratory data analysis and statistical methods. The objective is to understand how booking lead time, hotel type, seasonality, and customer characteristics relate to cancellation behavior.

## Research Question

**What factors are associated with hotel booking cancellations, and how do booking and customer characteristics relate to cancellation likelihood?**

## Dataset

The project uses the [Hotel Booking Demand Dataset](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand/data), which contains booking records from a City Hotel and a Resort Hotel in Portugal.

- **Records:** 119,390 hotel bookings
- **Hotels:** City Hotel and Resort Hotel
- **Time Period:** July 2015 – August 2017
- **Target Variable:** `is_canceled` (1 = Canceled, 0 = Not Canceled)

The dataset includes booking details, arrival dates, lead time, customer characteristics, previous booking history, room information, and cancellation status.

## Exploratory Data Analysis

The exploratory analysis examines:

- Overall booking and cancellation distributions.
- Booking lead time and cancellation patterns.
- Cancellation rates by hotel type, season, and customer type.
- Repeat guest behavior.
- Missing values, duplicate records, and data quality.
- Seasonal variation in Average Daily Rate (ADR).

## Findings

Overall, the exploratory analysis and statistical tests (**Welch's ANOVA, Multiple Logistic Regression, Chi-Square Test of Independence**) provide evidence that hotel booking cancellations are associated with several booking and customer characteristics. Past customer behavior and membership in certain market segments were strong indicators that a reservation will be cancelled. Hotel type and season were also found to be significantly associated with cancellation status through chi-square tests of independence.
The seasonal ADR analysis further demonstrated significant differences in average room rates across seasons, with Summer having the highest rates and Winter the lowest. The comparison of ADR and cancellation rates showed a similar seasonal pattern, although no causal relationship can be established from these results.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels
- Jupyter Notebook

## Project Limitations

-	The dataset contains exact duplicate records, and the absence of a unique booking identifier makes it difficult to determine whether these represent distinct bookings. Consequently, the independence of observations cannot be fully verified. 
-	The data cover a specific historical period, July 2015–August 2017. Booking patterns and cancellation behavior may have changed since then.
-	The data cover only two hotel properties in Portugal, which limits the extent to which the findings can be generalized to other hotels.
-	The seasonal ADR distributions showed departures from normality and unequal variances. Welch's ANOVA addresses unequal variances, but its robustness to non-normality does not completely eliminate the limitation of extreme observations.

## Future Work

-	More Detailed Seasonal Analysis: The seasonal analysis could be extended by examining individual arrival months and comparing seasonal patterns separately for City Hotels and Resort Hotels. This may help identify more specific periods associated with higher cancellation rates.
-	Incorporating Additional Variables: Future studies could investigate additional booking characteristics, such as deposit type, market segment, previous cancellations, booking changes, and special requests, to develop a more comprehensive understanding of cancellation behavior.
-	Using More Recent and Diverse Data: The current dataset covers two hotels in Portugal between 2015 and 2017. Extending the analysis to more recent data, additional hotel properties, and different geographical locations would help assess whether the observed patterns hold across different markets and time periods.


## Repository Contents

- `Data608_Project_Code_EDA_Overall_Findings.ipynb` – Data Cleaning, EDA and Overall Findings.
- `Data608_Project_Code_Chi_Square.ipynb` – Chi-Square Test of Independence
- `Data608_Project_Code_LogisticRegression.ipynb` – Multiple Logistic Regression
- `Data608_Project_Code_ANOVA.ipynb`– ANOVA
- `Data608_Project_Presentation_Group6.pptx` – Project Presentation
- `Data608_Project_Report_Group6.docx`– Project Report
- `README.md`

## Academic Project

**DATA 608 – Data Science Project**  
University of Maryland, Baltimore County (UMBC)
Group Project by Jayesh Sharma, Madhurima Mukhopadhyay, and Joseph Carrigan


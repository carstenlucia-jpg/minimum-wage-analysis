# Minimum Wage and Restaurant Employment

Carsten Lucia  
ECON 3015A | Programming for Economics and Analytics  
Cal Poly | Fall 2026

## Project Overview

Did the 1992 minimum wage increase in New Jersey reduce employment at fast food restaurants compared with Pennsylvania?

On April 1, 1992, New Jersey increased its minimum wage from $4.25 to $5.05 per hour. Pennsylvania kept its minimum wage at $4.25. Higher wages increase labor costs, but the effect on employment is not always clear. This project investigates how restaurant employment responded to the policy.

## Data and Methodology

The original study by David Card and Alan Krueger (1994) surveyed 410 restaurants from Burger King, KFC, Roy Rogers and Wendy's in 1992. Of these, 331 were in New Jersey and 79 were in eastern Pennsylvania. The baseline analysis uses 384 restaurants with employment data from both surveys.

I used Python and pandas to calculate full time equivalent employment (FTE). Full time employees and managers count as one each, while part time employees count as 0.5 in the baseline.

FTE = full time employees + 0.5 × part time employees + managers

I used difference in differences to compare the average employment change in New Jersey with the average change in Pennsylvania. Pennsylvania serves as a comparison for what might have happened in New Jersey without the wage increase.

Difference in differences = New Jersey employment change − Pennsylvania employment change

## My Contribution

The classroom starter notebook adapts part of Anthony Puggs' Python replication of the original study. I retained the baseline, alternative part time weight and manual restaurant check from the earlier milestones. The final analysis adds missing data tests, comparisons by restaurant chain, approximate confidence intervals and additional validation.

I tested a part time weight of 0.4, examined two assumptions about missing follow up employment and compared the four restaurant chains. The temporary closure test reproduces a check from the original study. I also checked the calculations using restaurant 46, sample and data checks, regression and the published results. Both the baseline and temporary closure estimates match Table 3 of Card and Krueger's paper when rounded to two decimal places. AI assistance is documented in the notebook.

## Results

### Baseline employment comparison

| State | Restaurants | Before | After | Change |
|:---|---:|---:|---:|---:|
| New Jersey | 309 | 20.431 | 20.897 | +0.467 |
| Pennsylvania | 75 | 23.380 | 21.097 | −2.283 |

Employment is measured in FTE workers per restaurant. New Jersey had a small increase in average employment, while Pennsylvania had a decrease. The difference in differences estimate is 2.750 FTE workers per restaurant. This is a relative employment gain, not the actual number of jobs added in New Jersey.

![Average restaurant employment before and after the wage increase](employment_before_after.png)

### Testing different assumptions

| Analysis | Estimated effect | Approximate 95% confidence interval |
|:---|---:|:---|
| Baseline | 2.750 | 0.119 to 5.381 |
| Part time weight of 0.4 | 2.818 | 0.150 to 5.485 |
| Temporary closures set to zero | 2.509 | −0.129 to 5.147 |
| Missing follow up set to zero when starting employment is known | 2.459 | −0.229 to 5.147 |

All four estimates remain positive. Changing the part time weight has little effect. Both missing data tests produce smaller estimates, and their confidence intervals include zero. Assigning zero employment to missing follow up data is a sensitivity test, not a claim about actual employment.

![Estimated employment effects under different assumptions with approximate 95 percent confidence intervals](employment_sensitivity.png)

### Restaurant chain comparison

| Restaurant chain | PA sample | NJ sample | Estimated effect | Approximate 95% confidence interval |
|:---|---:|---:|---:|:---|
| Burger King | 33 | 126 | 4.390 | −0.605 to 9.385 |
| KFC | 12 | 67 | −1.594 | −3.699 to 0.512 |
| Roy Rogers | 17 | 77 | 2.488 | −1.761 to 6.737 |
| Wendy's | 13 | 39 | 3.417 | −2.798 to 9.631 |

Burger King had the largest positive estimate, while KFC was the only chain with a negative estimate. All four confidence intervals include zero. Small samples and uncertainty make it difficult to conclude that the policy affected each chain differently.

![Estimated employment effects by restaurant chain with approximate 95 percent confidence intervals](employment_by_chain.png)

## Conclusions and Limitations

The results do not show a decline in restaurant employment in New Jersey relative to Pennsylvania after the wage increase. The estimates remain positive under the assumptions tested, but the evidence is less certain when missing employment is handled differently. The results do not prove that higher minimum wages always increase employment.

The method assumes employment in both states would have followed similar trends without the policy. Since there is only one survey before the wage increase, earlier trends cannot be tested. The confidence intervals assume independent restaurant observations and do not account for shared state level economic changes. Missing data, survey errors, small samples and the assumed part time weight also limit the analysis.

Additional employment data before the policy, actual hours worked and payroll records could improve the analysis. Data from other industries and states could help determine whether these results apply more broadly.

## Project Resources

[Jupyter Notebook (download)](ECON_3015A_Final_Project.ipynb)

[Original research by Card and Krueger (1994)](https://davidcard.berkeley.edu/papers/njmin-aer.pdf)

[Original Python replication by Anthony Puggs](https://github.com/AnthonyPuggs/CardKrueger1994Replication)

[Original survey data and documentation](https://davidcard.berkeley.edu/data_sets)

To run the notebook, download the survey archive from the original data source, extract `public.dat` and place it in the same folder as the notebook. The program uses Python 3, pandas, NumPy, Matplotlib and Statsmodels.

This project was completed as part of ECON 3015A at California Polytechnic State University.

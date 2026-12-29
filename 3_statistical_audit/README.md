# Maji Ndogo Statistical Audit

## 1. Executive Summary

This statistical audit examines the quality and consistency of agricultural and weather data collected across the Maji Ndogo region. The analysis uses 5,654 agricultural field records to explore rainfall, crop production, temperature patterns and the reliability of weather measurements.

The audit found differences in average rainfall across provinces and identified statistical differences between published and recorded rainfall values at four out of five weather stations. A separate analysis using Welch's t-tests found no statistically significant differences in the 15 comparisons between the field and weather datasets.

Overall, the results suggest that some data values require further investigation before the dataset can be considered fully reliable.

## 2. Background

Reliable agricultural data is important for making decisions about farming, crop production and resource allocation.

The purpose of this audit is to examine the Maji Ndogo agricultural dataset and determine whether its information is consistent and suitable for analysis.

The audit focuses on three main questions:

- Are the agricultural and weather records properly prepared and consistent?
- Do the recorded weather measurements agree with the published reference values?
- Are the field and weather datasets statistically consistent?

## 3. Method

The audit was completed using Python, pandas, NumPy, Matplotlib, SciPy and SQLite.

The analysis followed these steps:

1. **Data preparation:** Combined the relevant database tables, corrected column names, fixed crop spelling errors and prepared the data for analysis.
2. **Exploratory analysis:** Examined rainfall across provinces, crop distribution, crop yields and temperature patterns across elevation groups.
3. **Statistical validation:** Used sample statistics, the Central Limit Theorem, 95% confidence intervals and one-sample t-tests to investigate the consistency of recorded measurements with published reference values.
4. **Data pipeline:** Developed reusable functions to process field and weather data and perform Welch's independent two-sample t-tests.

A significance level of 0.05 was used for hypothesis testing.

## 4. Findings

### F-1: Average rainfall varies across provinces

Average rainfall differs considerably across the five provinces. Rural_Amanzi recorded the lowest average rainfall at approximately 723.63 mm, while Rural_Sokoto recorded the highest at approximately 1,705.08 mm.

<img width="1781" height="831" alt="F1_rainfall_by_province" src="https://github.com/user-attachments/assets/78414cdd-08fa-4d7c-911c-769bc2227768" />


These differences show that rainfall is not evenly distributed across the study areas. This is important when interpreting agricultural conditions and comparing farming outcomes between provinces.

### F-2: Crop representation is uneven

Wheat was the most frequently recorded crop, with 1,342 records, while rice had the fewest records among the listed crops, with 265. Potato, rice and tea had the highest average yields in the comparison of the three leading crops by mean yield.

<img width="1664" height="800" alt="F2_crop_distribution" src="https://github.com/user-attachments/assets/4465f877-7d9c-4dc8-b3ff-25dccc231acd" />


The differences in crop representation should be considered when comparing crop performance. In particular, the smaller number of rice records means that its average yield should be interpreted carefully.

### F-3: Temperature patterns change with elevation

The analysis shows that average maximum temperature generally decreases as elevation increases, while average minimum temperature becomes less cold.

<img width="1783" height="808" alt="F3_temperature_by_elevation" src="https://github.com/user-attachments/assets/053dd05d-422f-42f0-92e8-ee6a20308236" />


However, the highest elevation group contained only 17 field records, compared with 2,832 records in the 500–750 elevation group. The smaller sample size limits how confidently the highest elevation group's results can be interpreted.

### F-4: Published rainfall values differ from recorded values at four stations

One-sample t-tests were used to compare recorded rainfall measurements with published reference values. At a 0.05 significance level, four out of five stations showed statistically significant differences. Station 1 did not show a statistically significant difference (p = 0.06741).

<img width="1302" height="837" alt="F4_rainfall_hypothesis_test" src="https://github.com/user-attachments/assets/e13e2aac-034c-4cd8-bdc5-1f3000dd3329" />


These results indicate that the recorded rainfall measurements do not fully agree with the published reference values. The differences should be investigated to determine whether they are related to measurement methods, data collection periods, station information or recording errors.

### F-5: Welch's tests found no statistically significant differences in 15 comparisons

Welch's independent two-sample t-test was used to compare field measurements with weather dataset measurements across five weather stations and three measurements.

All 15 comparisons returned p-values greater than 0.05. Therefore, the analysis did not find statistically significant differences between the compared sample means.

<img width="1421" height="826" alt="F5_welch_test_results" src="https://github.com/user-attachments/assets/bd56cd23-d541-4962-8469-53255a79e18f" />


This does not prove that the datasets are identical or completely accurate. It only means that the tests did not find sufficient evidence of a difference in the compared means.

## 5. Limitations

Several limitations should be considered when interpreting the results:

- The source, collection period and methodology behind the published reference values have not been independently verified.
- Some crop and elevation groups contain fewer records than others, which may affect comparisons.
- Statistical significance does not automatically explain why measurements differ.
- Multiple hypothesis tests increase the possibility of false-positive results.
- Differences in measurement periods, locations or collection methods may affect comparisons between datasets.
- The analysis identifies patterns and associations but does not establish that one factor causes another.

Further investigation is needed before making final decisions based on these results.

## 6. Verdict

The Maji Ndogo dataset provides useful information for agricultural analysis, but the audit has identified areas that require further validation.

The rainfall differences found at four weather stations should be investigated by checking the published reference values, station mapping, measurement periods and possible recording errors. The results of the Welch's tests are encouraging, but they do not establish that the datasets are completely accurate.

**Final judgement:** The dataset is useful for exploratory analysis, but further checks are necessary before it can be treated as fully validated for important agricultural decisions.

**Published report:**[https://github.com/Aura-Joyce/maji-ndogo-analytics-portfolio.git]

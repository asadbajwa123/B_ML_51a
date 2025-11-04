# UC Berkeley Professional Certificate in Machine Learning & AI, Module 5


Given [the dataset](data/coupons.csv) we can conclude the following findings.
Full research can be found in [the notebook](prompt_New.ipynb)


# Coupon Acceptance Analysis

## Overview
This project analyzes customer behavior to answer the question: **"Will a customer accept the coupon?"**  
The dataset comes from the UCI Machine Learning Repository and includes driving scenarios, demographics, and coupon details.

## Dataset
- **Rows:** 12,684
- **Features:** Destination, time, weather, passenger, coupon type, expiration, demographics, and more.
- **Target:** `Y` (1 = Accepted, 0 = Not Accepted)

## Key Findings (Summary)
- **Overall Acceptance Rate:** ~57% of customers accepted coupons.
- **Coupon Type Matters:**
  - Coffee House and Restaurant (<$20) coupons had higher acceptance rates.
  - Bar coupons were less frequently accepted.
- **Time of Day:**
  - Afternoon and evening times showed higher acceptance compared to early morning.
- **Passenger Influence:**
  - Customers traveling with friends or partners were more likely to accept coupons than those traveling alone.
- **Income and Age:**
  - Middle-income groups and younger customers tended to accept coupons more often.
- **Weather and Temperature:**
  - Minimal impact on acceptance behavior.

## Visualizations
- Distribution of coupon acceptance.
- Heatmap of numeric feature correlations.
- Acceptance rates by coupon type and time of day.

## Recommendations
- Target coffee house and inexpensive restaurant coupons for marketing campaigns.
- Focus on customers traveling with companions during afternoon/evening hours.
- Consider demographic factors like age and income for personalized offers.

## Conclusions

The dataset provides a fairly balanced representation of genders. However, other dimensions reveal sampling bias toward specific groups. For example, age distribution is skewed toward younger individuals in their 20s, who are more likely to visit coffee houses.
While the most common customer group consists of young people frequenting coffee houses, there is no strong evidence that any single factor significantly influences coupon acceptance overall. Acceptance rates hover around 56% vs. 44%, suggesting limited ROI for broad targeting.
However, certain coupon categories show stronger correlations:

Cheap Restaurant Coupons: Acceptance rates nearly double under sunny weather conditions, indicating a clear dependency worth leveraging.
Bar Coupons: Although underrepresented in the dataset, a notable pattern emerges—drivers without a high school diploma exhibit a significantly higher acceptance rate. Additionally, there is a subtle link to driving destination: Home destinations slightly increase acceptance, while Work destinations slightly decrease it.

These insights suggest that targeted strategies—such as focusing on weather conditions for restaurant coupons and education level for bar coupons—may yield better results than generalized campaigns.
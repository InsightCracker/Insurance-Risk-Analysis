# Insurance Risk Dashboard Analysis Report

## 📊 Executive Summary

The Insurance Risk Dashboard provides a comprehensive analysis of insurance policy risk exposure, claims behavior, and customer risk patterns across regions and demographic segments. The dashboard analyzes 50,000 policies generating $3.67M in premium, with an overall average risk score of 40.96 and a loss ratio of 1.75.

The analysis reveals that high-risk policyholders represent over half of the portfolio (52.1%), with the West region showing the highest concentration of high-risk exposure. Age group, income band, smoking status, and driving experience were identified as key drivers influencing risk levels and claims performance.

The dashboard enables insurers to identify high-risk segments, optimize premium strategies, and improve underwriting decisions through data-driven insights.

## 📝 Business Problem

Insurance companies face several key challenges:

1. Identifying high-risk policyholders before claims escalate.

2. Understanding regional risk exposure and how it impacts profitability.

3. Balancing premium pricing with claim payouts to maintain a healthy loss ratio.

4. Analyzing customer behavioral factors (age, driving experience, smoking status) affecting insurance risk.

Without clear insights, insurers risk:

* Underpricing high-risk customers

* Increased claims payouts

* Reduced underwriting efficiency

* Poor risk portfolio management

The goal of this dashboard is to provide a centralized analytical view of insurance risk drivers and claims behavior to support better decision-making.

## 🔍 Key Insights
### High-Risk Policies Dominate the Portfolio

* 52.1% of all policies fall into the high-risk category.

* High-risk customers significantly influence overall loss ratio and claim payouts.

### West Region Has the Highest Risk Exposure

* The West region recorded the highest high-risk exposure (~12K policies).

* It also shows the highest loss ratio (~3.1) compared to other regions.

### Age Group 61–70 Shows Highest Risk Score

* Risk scores steadily increase with age.

* The 61 - 70 age band records the highest risk exposure, suggesting increased claim likelihood among older policyholders.

### Income Band Influences Risk Score

* Medium income customers have the highest average risk score (45.76).

* High-income customers show lower risk scores, suggesting lower claim probability.

### Driving Experience Impacts Risk

* Intermediate and experienced drivers show the lowest average risk scores.

* Veteran drivers show slightly increasing risk, possibly due to age-related factors.

### High-Risk Customers Drive Claims Severity

* High-risk customers contribute the largest claim severity (~0.37M).

* This group significantly affects profitability.

### Smoking Behavior Contributes to Risk Exposure

* Smokers show higher loss ratios compared to non-smokers, suggesting increased claim risk.

## 🎯 Methodology
### Data Preparation

The dataset was cleaned and transformed using the following steps:

* Removed duplicates

* Handled missing values

* Standardized categorical fields (region, gender, income band)

* Created calculated measures for:

    * Risk Score

    * Loss Ratio

    * High Risk Ratio
    * Policy Count
    * Risk Score Color

### Data Modeling

A structured data model was built connecting:

* Policy Data

* Customer Data

* Claims Data

* Regional Information

* Health Information

This ensured accurate cross-filtering across dashboard visuals.

### Dashboard Design

The dashboard was divided into three analytical pages:

* Overview Dashboard

    Provides a high-level view including:

    * Total policies

    * Total premium

    * Average risk score

    * Loss ratio

    * Risk category distribution

    * Risk by age band

    * Regional loss ratio

* Risk Driver & Behavioral Insights

    Focuses on identifying risk factors influencing claims, including:

    * Risk exposure by gender and region

    * Claims severity by risk category

    * Premium vs claim comparison

    * Regional risk score distribution

* Risk Exposure Analysis

    Provides detailed operational insights:

    * Age group vs smokers analysis

    * Driving experience vs risk score

    * Policy-level claim records

    * Detailed underwriting data table

## 🛠️ Skills Demonstrated
### Data Analysis

* Risk segmentation

* Claims severity analysis

* Customer demographic analysis

* Regional risk exposure analysis

### Power BI Development

* Interactive dashboard design

* Multi-page report navigation

* Slicers for dynamic filtering

* Matrix tables with drill-down capability

* Advanced chart visualizations

### Data Modeling

* Relationship modeling

* Calculated measures using DAX

* Aggregated KPI metrics

### Data Storytelling

* Converting complex insurance data into actionable insights

* Building executive-friendly dashboards

## 💡 Recommendations
### Adjust Premium Pricing for High-Risk Segments

Given that 52% of customers fall under high-risk, insurers should:

* Implement risk-based pricing models

* Increase premium rates for high-risk categories

### Improve Risk Screening in the West Region

The West region shows the highest loss ratio and risk exposure.

Recommended actions:

* Strengthen underwriting policies

* Introduce stricter risk assessment criteria

### Introduce Preventive Insurance Programs

Target programs for:

* Older drivers (60+)

* High-risk customers

* Smokers

This could include:

* Health monitoring incentives

* Driver safety programs

### Use Behavioral Data in Underwriting

Incorporate variables such as:

* Driving experience

* Smoking behavior

* Age risk patterns

to build predictive risk models.

### Monitor Claim Severity Trends

High-risk customers contribute the largest claim severity, so insurers should:

* Implement claim fraud detection

* Improve claim verification processes

## 🏁 Conclusion

The Insurance Risk Dashboard provides a powerful analytical tool for understanding insurance portfolio performance. The analysis highlights that risk exposure is heavily influenced by region, age, income band, and behavioral factors.

By leveraging these insights, insurance companies can:

* Improve underwriting decisions

* Optimize premium pricing strategies

* Reduce claim losses

* Enhance overall risk management.

Ultimately, this dashboard transforms raw insurance data into strategic insights that support better business decisions and sustainable profitability.
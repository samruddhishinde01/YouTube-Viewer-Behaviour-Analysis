# YouTube Viewer Behaviour Analysis

An end-to-end data analytics project focused on understanding YouTube viewing patterns, content preferences, and viewer behaviour.

## Project Overview

This project analyzes YouTube viewing history to understand how viewing activity varies across content categories, channels, hours, days, and months.

The analysis focuses on identifying popular content categories, top channels, peak viewing hours, and differences in weekday and weekend viewing patterns to support data-driven content strategy decisions.

## Business Problem

**How can a digital content platform improve its content strategy by understanding viewer behaviour?**

The objective was to analyze viewing history, identify important audience activity patterns, and generate insights that can help improve content planning and publishing strategies.

## Tools & Technologies

- **Excel** – Data cleaning, validation, and initial data preparation
- **Python** – Data analysis using Pandas and NumPy
- **Matplotlib** – Data visualization and exploratory analysis
- **Tableau** – Interactive dashboards and business insights

## Data Source

The project uses a YouTube viewing history dataset containing 30,000 viewing records and 14 columns.

The dataset covers the period from January 1, 2026, to October 10, 2026.

Key data fields include:
- History_ID
- Video_Title
- Channel_Name
- Category
- Date_Watched
- Time_Watched
- Day_of_Week
- Hour
- Time_Period
- Video_Duration_Minutes
- Year
- Month
- Is_Weekend
- Video_URL

## Analysis Highlights

- Analyzed viewing activity across different content categories.
- Identified the top 10 channels based on viewing records.
- Examined hourly viewing activity to identify peak viewing hours.
- Compared viewing activity across different months.
- Analyzed weekday versus weekend viewing patterns.
- Evaluated viewing activity across Morning, Afternoon, Evening, and Night.
- Explored the relationship between video duration and viewing hour.

## Key Business Findings

- Identified the most popular content categories based on viewing records.
- Analyzed channels with the highest viewing activity.
- Examined changes in viewing activity throughout the day.
- Compared viewing patterns across weekdays and weekends.
- Identified monthly variations in viewing activity.
- Explored category preferences across different time periods.

## Recommendations

- Use popular content categories to guide future content planning.
- Analyze peak viewing hours to make informed content publishing decisions.
- Monitor top-performing channels to understand content preferences.
- Consider weekday and weekend viewing patterns when planning content schedules.
- Review monthly viewing trends to identify changes in audience activity.
- Use category and time-period analysis to support content scheduling strategies.

## Tableau Dashboard

The Tableau dashboard contains two pages:

1. **Viewer Activity Overview** – Total viewing records, categories, channels, average video duration, category-wise activity, hourly trends, top 10 channels, and monthly viewing activity.
2. **Content & Viewer Behaviour Analysis** – Weekday and weekend activity, peak time period, time-period analysis, category by time period, and video duration versus viewing hour.

### Page 1 – Viewer Activity Overview

[Viewer Activity Overview Dashboard]( Dashboard_Screenshots/Dashboard_page_1.png)

### Page 2 – Content & Viewer Behaviour Analysis

[Content & Viewer Behaviour Analysis Dashboard](Dashboard_Screenshots/Dashboard_page_2.png)

## Conclusion

This project demonstrates an end-to-end data analytics workflow, from data cleaning and exploratory analysis to interactive dashboard development.

The analysis provides insights into viewing patterns, popular content categories, channel activity, and audience behaviour across different time periods. These insights can help digital content platforms make more informed content planning and scheduling decisions.

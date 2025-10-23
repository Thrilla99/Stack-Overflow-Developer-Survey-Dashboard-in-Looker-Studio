# Stack Overflow Developer Survey Dashboard (Google Looker Studio)

This project presents data visualizations created in Google Looker Studio using the 2024 Stack Overflow Developer Survey dataset. It provides an overview of current technology usage, future trends, and demographic insights among developers.

## Objective
The objective of this project was to build an interactive multi-page dashboard that summarizes key findings from the survey data. The dashboard is designed to highlight how developers use and plan to use different technologies, as well as to show demographic patterns across respondents.

## Dataset
The dataset used in this project is a modified subset of the Stack Overflow Developer Survey:
- Source: [survey_results_updated.csv](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/HLOosvsPgIwt5dgOOh1RSg/survey-data-updated.csv)
- Includes data on technology usage, desired tools, country, age, education level, and related variables

## Dashboard Overview

The dashboard includes three main sections:

### 1. Current Technology Usage
- Top 10 Languages Used (Stacked Bar Chart)
- Top 10 Databases Used (Stacked Column Chart)
- Top 10 Platforms Used (Word Cloud created with Vega/Vega-Lite)
- Top 10 Web Frameworks Used (Bubble Chart)

### 2. Future Technology Trends
- Top 10 Desired Languages for Next Year (Stacked Bar Chart)
- Top 10 Desired Databases for Next Year (Stacked Column Chart)
- Top 10 Desired Platforms (Tree Map)
- Top 10 Desired Web Frameworks (Bubble Chart)

### 3. Demographics
- Respondents by Age (Pie Chart)
- Respondent Count by Country (Map Chart)
- Distribution by Education Level (Line Bar Chart)
- Respondent Count by Age and Education Level (Stacked Bar Chart)

## Data Preparation
- Null values were removed where needed
- Data was filtered and cleaned for accurate representation
- Field names were standardized for readability

## Tools Used
- Google Looker Studio for dashboard creation and analysis
- Google Sheets for data staging and organization
- Vega/Vega-Lite for the word cloud visualization

## Live Dashboard
You can view the interactive dashboard here:  
[View Looker Studio Dashboard](https://lookerstudio.google.com/reporting/f7152ec6-60ac-4905-94fc-3a2e46786372)

## Summary
This dashboard offers an overview of how developers use and plan to adopt different technologies, as well as how age, education, and country factors influence these patterns. It provides an accessible and interactive way to explore trends from the 2024 Stack Overflow Developer Survey.

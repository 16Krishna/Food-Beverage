# Food-Beverage
Food &amp; Beverage – Business Insights Report

1. Project Introduction

This project is part of the Codebasics Resume Project Challenge.

The objective is to analyse survey data collected by CodeX, a German beverage company entering the Indian energy drink market, and transform raw survey responses into meaningful business insights.

The project uses MySQL and Power BI to explore consumer behaviour, brand preferences, purchasing patterns, marketing channels and opportunities for product development.

2. Business Problem Statement

CodeX is a German beverage company aiming to establish its presence in the Indian market. A few months ago, the company launched its energy drink across 10 Indian cities.

The marketing team is responsible for increasing brand awareness, improving market share and identifying opportunities for product development.

To understand consumer preferences and market trends, the company conducted a survey across these 10 cities and received responses from approximately 10,000 participants.

Peter Pandey, a Marketing Data Analyst, is tasked with analysing the survey results and presenting actionable insights that can help the marketing team make informed business decisions.

Project Objectives

Understand consumer demographics and energy drink consumption patterns.

Identify preferred ingredients, packaging and product attributes.

Analyse competitor brands and consumer preferences.

Evaluate brand awareness and marketing channel reach.

Understand purchasing behaviour and price preferences.

Identify opportunities for CodeX's brand growth and geographic expansion.

3. Tools & Technologies Used

Tool

Purpose

MySQL

Data exploration, querying and KPI validation

Power BI

Interactive dashboards and business insights

Power Query

Data transformation and preparation

DAX

Measures, KPI calculations and dynamic filtering

Excel

Source dataset

4. Data Architecture

The project follows a Star Schema data model in Power BI to organise the survey data and support efficient reporting and analysis.

Tables Used

1. dim_cities

City_ID

City

Tier

Email (added for Dynamic Row-Level Security)

2. dim_respondents

Respondent_ID

Age

Gender

Other respondent demographic attributes

3. fact_survey_responses

Response_ID

Respondent_ID

City_ID

Consumption frequency and preferences

Brand perception and awareness

Purchase behaviour

Marketing channel preferences

Product improvement preferences

The dimension tables provide descriptive information, while the fact table stores survey responses.

An additional Email column was introduced in dim_cities to implement location-based Dynamic Row-Level Security.

5. Power BI – DAX Measures

The following DAX measures were created to calculate important KPIs and support dashboard analysis.

Average Taste Rating

Avg_Rating =
AVERAGE(fact_survey_responses[Taste_experience])

Calculates the average consumer taste experience rating.

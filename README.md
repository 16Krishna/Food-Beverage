# Food-Beverage
Food &amp; Beverage – Business Insights Report

# CodeX – Market Analysis & Brand Strategy | Power BI Project

## 1. Project Introduction

This project is part of the **Codebasics Resume Project Challenge**.

The objective is to analyse survey data collected by CodeX, a German beverage company entering the Indian energy drink market, and transform raw survey responses into meaningful business insights.

The analysis focuses on consumer preferences, brand awareness, market positioning, purchasing behaviour and opportunities for product development.

## 2. Business Problem Statement

CodeX is a German beverage company aiming to establish its presence in the Indian market. A few months ago, the company launched its energy drink in 10 Indian cities.

The Marketing team is responsible for:

- Increasing brand awareness.
- Improving market share.
- Understanding consumer preferences.
- Identifying opportunities for product development.
- Developing effective marketing strategies.

To understand the Indian market, the company conducted a survey across 10 cities and collected responses from approximately 10,000 participants.

Peter Pandey, a Marketing Data Analyst, was assigned the task of analysing the survey results and converting them into actionable business insights that would help the marketing team make informed decisions.

## 3. Tools & Technologies

The following tools and technologies were used:

- **MySQL:** Data exploration, SQL queries and KPI validation.
- **Power BI:** Interactive dashboards and data visualisation.
- **Power Query:** Data cleaning and transformation.
- **DAX:** Calculated measures, KPI development and business calculations.
- **Power BI Row-Level Security (RLS):** Location-based access control.

## 4. Data Architecture

The project follows a **Star Schema data model** in Power BI to organise the data and support efficient reporting and analysis.

### Data Model

The model consists of three primary tables:

**Dimension Tables**

- `dim_cities`
  - City_ID
  - City
  - Tier
  - Email (added for Dynamic RLS)

- `dim_respondents`
  - Respondent_ID
  - Gender
  - Age
  - Other respondent demographic attributes

**Fact Table**

- `fact_survey_responses`
  - Response_ID
  - Respondent_ID
  - City_ID
  - Consumer preferences
  - Brand preferences
  - Consumption behaviour
  - Purchase behaviour
  - Product feedback

The dimension tables provide descriptive information, while the fact table contains survey response data used for analysis.

### Dynamic Row-Level Security (RLS)

Dynamic RLS was implemented to restrict report access based on the logged-in user's location.

- An `Email` column was added to the `dim_cities` table.
- Each city was mapped to its respective location manager's email address.
- `USERPRINCIPALNAME()` was used to identify the logged-in user.
- A DAX role filter compares the logged-in email with the email stored in the city dimension.

**RLS DAX Expression:**

```DAX
LOWER(dim_cities[Email]) = LOWER(USERPRINCIPALNAME())
```

**Outcome:**

Location managers can access survey insights for their assigned cities instead of viewing data from all locations.

## 5. Key DAX Measures

The following DAX measures were created to calculate important business KPIs.

### Average Taste Rating

```DAX
Avg_Rating =
AVERAGE(fact_survey_responses[Taste_experience])
```

Calculates the average consumer taste experience rating.

### CodeX Respondent Count

```DAX
Codex Respondent Count =
CALCULATE(
    [Total_Respondant],
    REMOVEFILTERS(fact_survey_responses[Current_brands]),
    fact_survey_responses[Current_brands] = "CodeX"
)
```

Calculates the number of respondents associated with CodeX while removing the existing brand filter.

### CodeX Respondent Percentage

```DAX
Codex Respondent % =
DIVIDE(
    [Codex Respondent Count],
    CALCULATE(
        [Total_Respondant],
        REMOVEFILTERS(fact_survey_responses[Current_brands])
    )
)
```

Calculates CodeX respondents as a percentage of respondents across all current brands, within the remaining filter context.

### Frequent Consumer Count

```DAX
Frequent_Consumers =
CALCULATE(
    COUNT(dim_repondents[Respondent_ID]),
    fact_survey_responses[Consume_frequency] IN {
        "Daily",
        "2-3 times a week",
        "Once a week",
        "2-3 times a month",
        "Rarely"
    }
)
```

Counts respondents belonging to the selected consumption-frequency categories.

### Frequent Consumer Percentage

```DAX
Frequent_Consumer% =
DIVIDE(
    [Frequent_Consumers],
    [Total_Respondant],
    0
)
```

Calculates the percentage of respondents belonging to the selected consumption-frequency categories.

### Total Respondents

```DAX
Total_Respondant =
COUNT(dim_repondents[Respondent_ID])
```

Calculates the total respondent count.

### Youth Respondents

```DAX
Youth_Age =
CALCULATE(
    COUNT(dim_repondents[Age]),
    FILTER(
        dim_repondents,
        dim_repondents[Age] IN {"15-18", "19-30"}
    )
)
```

Calculates the number of respondents belonging to the 15–30 age groups.

## 6. MySQL – Data Exploration & KPI Validation

MySQL was used to explore the survey dataset and validate important KPIs independently of Power BI.

### Database Creation

```sql
CREATE DATABASE codex_analysis;

USE codex_analysis;
```

### Data Exploration

```sql
SELECT * FROM dim_cities;

SELECT * FROM dim_repondents;

SELECT * FROM fact_survey_responses;
```

### KPI 1: Average Taste Experience

```sql
SELECT AVG(Taste_experience)
FROM fact_survey_responses;
```

**Result:** 3.2819

### KPI 2: Total Survey Responses

```sql
SELECT COUNT(Respondent_ID)
FROM fact_survey_responses;
```

**Result:** 10,000

### KPI 3: CodeX Respondents

```sql
SELECT COUNT(*)
FROM fact_survey_responses
WHERE Current_brands = 'CodeX';
```

**Result:** 980

### KPI 4: Respondents by Consumption Frequency

```sql
SELECT COUNT(*)
FROM fact_survey_responses
WHERE Consume_frequency IN (
    'Daily',
    '2-3 times a week',
    'Once a week',
    '2-3 times a month',
    'Rarely'
);
```

**Result:** 10,000

### KPI 5: Youth Respondents (Age 15–30)

```sql
SELECT COUNT(*)
FROM dim_repondents
WHERE Age IN ('15-18', '19-30');
```

**Result:** 7,008

## 7. Dashboard Overview

The Power BI report is organised into three pages:

### Page 1: Market Level Analysis

Focuses on the overall energy drink market and consumer behaviour.

Key analysis areas:

- Consumer taste experience.
- Packaging preferences.
- Brand preferences across age groups.
- Preferred ingredients.
- Energy drink consumption by gender.
- Factors influencing brand selection.
- Consumption patterns across age groups.
- Preferred marketing channels among young consumers.

### Page 2: CodeX Brand Analysis

Focuses specifically on CodeX consumers and brand performance.

Key analysis areas:

- Total CodeX consumers and consumer share.
- CodeX consumers by marketing channel.
- City-wise CodeX consumer distribution.
- Preferred consumption occasions.
- Preferred purchase locations.
- Consumer perception of CodeX.
- Preferred price ranges.
- Desired product improvements.
- Marketing channel reach versus CodeX consumers.
- Factors influencing purchase decisions.

### 8. Strategic Recommendations for codex

Based on the survey analysis, the following recommendations are proposed to strengthen codex's position in the Indian market.

1. Product Improvement – Focus on Healthier Ingredients and Taste

Reduce sugar content to address consumer concerns about excessive sweetness.

Introduce more natural ingredients and healthier alternatives.

Improve taste and flavour options based on consumer preferences.

Introduce refreshing seasonal flavours, especially during summer.

Expected Business Impact: A healthier product with improved taste can attract health-conscious consumers, fitness enthusiasts and new customers.

2. Competitive Pricing Strategy – Target ₹120–₹150

Position the product within the ₹120–₹150 price range initially.

Maintain an attractive price point to encourage first-time purchases.

Introduce introductory offers, combo packs and limited-period discounts.

Evaluate customer response before making major pricing changes.

Expected Business Impact: Competitive pricing can encourage trial purchases and help codex compete with established brands.

3. Strengthen Distribution and Product Availability

Increase product availability in supermarkets and local retail stores.

Explore partnerships with gyms, fitness centres and sports facilities.

Make the product accessible to everyday consumers, not just fitness enthusiasts.

Expand online sales through e-commerce platforms and social media channels.

Expected Business Impact: Wider distribution improves product accessibility and creates more opportunities for customer acquisition.

4. Targeted Marketing and Brand Ambassador Strategy

Focus marketing campaigns on young adults, sports enthusiasts and fitness-conscious consumers.

Collaborate with athletes, fitness influencers and personalities from the sports industry.

Consider actors with a strong fitness-oriented public image as brand ambassadors.

Run summer campaigns promoting refreshing flavours, introductory discounts and combo offers.

Use television commercials and social media campaigns to improve brand awareness.

Expected Business Impact: Relevant brand ambassadors and targeted campaigns can improve brand visibility, trust and customer engagement.

5. Geographic Expansion – Strengthen Presence in Emerging Markets

Prioritise expansion in cities such as Lucknow, Jaipur and Delhi.

Increase promotional activities in cities where codex has lower brand awareness or consumer penetration.

### 9. Screenshots

## Food & Beverage - Market Level Analysis

<img width="1325" height="791" alt="image" src="https://github.com/user-attachments/assets/fcaff108-c8fb-4f98-a68e-9f2b3df43249" />

## Food & Beverage - Brand Level Analysis

<img width="1132" height="731" alt="image" src="https://github.com/user-attachments/assets/163214fc-a6eb-4cd2-bfdb-bdbdeec8cc42" />


Collaborate with regional influencers and popular personalities to connect with local audiences.

Strengthen retail partnerships and television advertising in these markets.

Expected Business Impact: A city-focused expansion strategy can improve regional brand awareness and help codex capture new customers.

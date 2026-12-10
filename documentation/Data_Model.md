# Data Modelling

## Overview
The YouTube Trending Analytics project uses a two-table relational data model in Power BI.

## Tables

### 1. YouTube Videos Table
Contains the primary video-level information and performance metrics.

Key attributes include:
- video_id
- title
- channel_title
- category_id
- trending_date
- publish_time
- views
- likes
- dislikes
- comment_count

### 2. Category Mapping Table
Contains category identifiers and their corresponding category names.

Key attributes:
- category_id
- category_name

## Relationship Configuration

| Property | Configuration |
|---|---|
| Primary table | YouTube Videos |
| Lookup table | Category Mapping |
| Relationship key | category_id |
| Cardinality | Many-to-One (*:1) |
| Cross-filter direction | Single |

## Relationship Explanation

The YouTube Videos table contains multiple records associated with the same category, while the Category Mapping table provides the corresponding category information.

The relationship is established using `category_id`.

Single-direction filtering is used to maintain a clear relationship between the two tables.

## Modelling Approach

A simple relational model was implemented to connect video performance information with category descriptions and support category-based analysis.

## Outcome

The model enables category-level analysis and supports the interactive Power BI dashboard.
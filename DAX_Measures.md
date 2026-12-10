# DAX Measures & KPIs

## Overview
DAX (Data Analysis Expressions) was used in Power BI to create measures for analysing YouTube video performance and audience engagement.

## Measures Developed

### 1. Total Views
Calculates the total number of views across the dataset.

```dax
Total Views = SUM('INvideos'[views])
```

### 2. Total Likes
Calculates the total likes received by trending videos.

```dax
Total Likes = SUM('INvideos'[likes])
```

### 3. Total Dislikes
Calculates the total dislikes received by trending videos.

```dax
Total Dislikes = SUM('INvideos'[dislikes])
```

### 4. Total Comments
Calculates the total number of comments across trending videos.

```dax
Total Comments = SUM('INvideos'[comment_count])
```

### 5. Engagement Rate
Measures audience engagement based on likes and comments relative to total views.

```dax
Engagement Rate =
DIVIDE(
    [Total Likes] + [Total Comments],
    [Total Views],
    0
) * 100
```

### 6. Average Views
Calculates the average views per dataset record.

```dax
Average Views = AVERAGE('INvideos'[views])
```

## Purpose of DAX Measures

These measures support:
- Overall video performance analysis.
- Audience engagement evaluation.
- Category-level performance comparisons.
- Channel and video performance analysis.
- KPI cards and interactive dashboard visualisations.

## Outcome
DAX measures provide dynamic calculations that respond to report filters and slicer selections, enabling interactive analysis of YouTube trending performance.
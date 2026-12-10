# 📊 YouTube Trending Analytics – Power BI Dashboard

[![Power BI](https://img.shields.io/badge/Power_BI-Dashboard-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/) 
[![DAX](https://img.shields.io/badge/DAX-Calculations-blue)](https://learn.microsoft.com/en-us/dax/)
[![Power Query](https://img.shields.io/badge/Power_Query-Data_Transformation-green)](https://learn.microsoft.com/en-us/power-query/)
[![Dataset](https://img.shields.io/badge/Dataset-YouTube_Trending-red)](https://www.kaggle.com/)

An interactive **YouTube Trending Analytics Dashboard** developed using Microsoft Power BI to explore video performance, category trends, channel statistics, and audience engagement across trending YouTube videos in India.

This project transforms raw YouTube trending video data into an interactive analytical dashboard using Power Query for data preparation, DAX for KPI development, and Power BI for data visualization.

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Dashboard Preview](#-dashboard-preview)
- [Project Objectives](#-project-objectives)
- [Dataset Description](#-dataset-description)
- [Data Cleaning and Transformation](#-data-cleaning-and-transformation)
- [DAX and KPI Development](#-dax-and-kpi-development)
- [Dashboard Pages](#-dashboard-pages)
- [Tools and Technologies](#-tools-and-technologies)
- [Repository Structure](#-repository-structure)
- [Key Learnings](#-key-learnings)
- [Author](#-author)

---

## 🚀 Project Overview

YouTube generates enormous amounts of video engagement data every day. Understanding which videos trend, which categories attract the most attention, and how channels perform can provide valuable insights into audience behavior.

The objective of this project is to analyze YouTube trending video data from India and develop an interactive dashboard that helps explore:

- Video viewership and engagement patterns.
- Category-wise video performance.
- Channel-level performance and comparison.
- Individual video statistics.
- Likes, comments, and views relationships.

The dashboard consists of four analytical pages designed to provide different perspectives on YouTube trending activity.

---

## 📸 Dashboard Preview

### 1. Overview Dashboard

<!-- Add screenshot: assets/overview.png -->

![Overview Dashboard](assets/overview.png)

Provides a high-level overview of YouTube trending performance through key metrics and visualizations.

### 2. Category Analysis

<!-- Add screenshot: assets/category_analysis.png -->

![Category Analysis](assets/Category_Analysis.png)

Explores video performance across different YouTube categories and identifies category-level trends.

### 3. Channel Analysis

<!-- Add screenshot: assets/channel_analysis.png -->

![Channel Analysis](assets/Channel_Analysis.png)

Compares channels based on total viewership, engagement rate, and like ratio.

### 4. Video Analysis

<!-- Add screenshot: assets/video_analysis.png -->

![Video Analysis](assets/Video_Analysis.png)

Provides a detailed view of individual video performance and engagement metrics.

---

## 🎯 Project Objectives

- Analyze YouTube trending video performance.
- Identify popular video categories.
- Compare channel performance using engagement metrics.
- Understand relationships between views, likes, and comments.
- Develop interactive reports using Power BI.
- Create meaningful insights through data visualization.

---

## 📂 Dataset Description

The project uses the **YouTube Trending Videos Dataset – India**.

### Dataset files

- `INvideos.csv` – Contains information about trending YouTube videos in India.
- `IN_category_id.json` – Contains YouTube video category information.

### Important attributes

| Column | Description |
|---|---|
| video_id | Unique video identifier |
| trending_date | Date the video appeared in trending |
| title | Video title |
| channel_title | YouTube channel name |
| category_id | Video category identifier |
| publish_time | Video publication timestamp |
| views | Total video views |
| likes | Total likes |
| dislikes | Total dislikes |
| comment_count | Total comments |
| tags | Video tags |
| comments_disabled | Indicates whether comments are disabled |
| ratings_disabled | Indicates whether ratings are disabled |

The dataset was used to explore video popularity, category distribution, channel performance, and audience engagement.

---

## ⚙️ Data Cleaning and Transformation

Data preparation and transformation were performed using **Power Query** in Power BI.

Key activities included:

1. Importing the YouTube trending dataset.
2. Inspecting columns and data types.
3. Cleaning and preparing data for analysis.
4. Working with category information from the JSON file.
5. Preparing the dataset for visualization and reporting.

---

## 🧮 DAX and KPI Development

DAX (Data Analysis Expressions) was used to create calculated measures for analyzing YouTube performance.

### 1. Engagement Rate

Measures the combined likes and comments relative to total views.

```dax
Engagement Rate =
DIVIDE(
    SUM(INvideos[likes]) + SUM(INvideos[comment_count]),
    SUM(INvideos[views]),
    0
)
```

### 2. Like Ratio

Measures likes as a proportion of total views.

```dax
Like Ratio =
DIVIDE(
    SUM(INvideos[likes]),
    SUM(INvideos[views])
)
```

These measures support channel-level comparisons and help evaluate audience interaction with trending videos.

---

## 📊 Dashboard Pages

### Page 1 – Overview
- Key performance indicators.
- Overall video performance.
- Views analysis.
- Category-level overview.
- Interactive filters and slicers.

### Page 2 – Category Analysis
- Category-wise performance comparison.
- Analysis of views and engagement.
- Category-level trends.
- Interactive category filtering.

### Page 3 – Channel Analysis
- Top channels by total viewership.
- Top channels by engagement rate.
- Top channels by like ratio.
- Channel-level performance comparison.

### Page 4 – Video Analysis
- Individual video performance analysis.
- Video-level comparisons.
- Engagement and viewership analysis.
- Interactive video filtering.

---

## 🛠️ Tools and Technologies

- **Microsoft Power BI Desktop** – Dashboard development and visualization.
- **Power Query** – Data cleaning and transformation.
- **DAX** – Measures and KPI calculations.
- **JSON** – Category information.
- **Kaggle** – Dataset source.

---

## 📁 Repository Structure

```text
## 📁 Repository Structure

```text
YouTube-Trending-Analytics-PowerBI/
│
├── assets/
│   ├── overview.png
│   ├── Category_Analysis.png
│   ├── Channel_Analysis.png
│   └── Video_Analysis.png
│
├── dashboard/
│   ├── YouTube_Trending_Analytics.pbix
│  
│
├── data/
│   └── Dataset.md
│
├── documentation/
│   ├── Data_Cleaning.md
│   ├── Data_Cleaning.md
│   └── Data_Model.md
│
├── presentation/
│   └── Youtube_Analytics_Presenatation.pdf
│
├── .gitignore
├── LICENSE
└── README.md
```

```

---

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Data cleaning and transformation using Power Query.
- Developing analytical measures using DAX.
- Designing interactive multi-page dashboards.
- Creating meaningful visualizations.
- Analyzing video, category, and channel performance.
- Using data to explore audience engagement patterns.

---

## 👨‍💻 Author

**Muhammed Fayis**

*Statistics Graduate | Aspiring Data Scientist | Data Analytics & Machine Learning Enthusiast*

- GitHub: [muhd-fayis](https://github.com/muhd-fayis)
- LinkedIn: https://www.linkedin.com/in/muhammed-fayisk

---


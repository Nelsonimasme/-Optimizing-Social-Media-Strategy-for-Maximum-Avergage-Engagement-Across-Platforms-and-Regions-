# -Optimizing-Social-Media-Strategy-for-Maximum-Avergage-Engagement-Across-Platforms-and-Regions-
Analyzing performance across various **platforms and geographical regions**, we aim to provide actionable insights for targeting audiences more effectively.


## **Project Overview**

This project investigates how **content creators** and brand marketers can refine their **social media strategies** to increase engagement and reach. By analyzing performance across various **platforms and geographical regions**, we aim to provide actionable insights for targeting audiences more effectively.



## **Project Problem**
**The platforms that gives the highest average engagements per post/Region**


## **Project Objectives**
---
* To identify which social media platforms generate the **highest average engagement per post**.
* To analyze platform-wise performance in terms of reach, **likes, shares, comments**, and overall interaction.
* To assess **regional variations in social media engagement** and audience behavior.
* To provide data-driven recommendations for optimizing content distribution **across platforms**.
* To help content creators, influencers, and brands tailor their strategies for **maximum audience growth and visibility**.


This project investigates how content creators and brand marketers can refine their social media strategies to increase engagement and reach. By analyzing performance across various platforms and geographical regions, we aim to provide actionable insights for targeting audiences more effectively.

---

## **Key Question**

**Which platforms deliver the highest average engagement per post?**

**Which regions show the highest interaction with content?**


### **Data Source**
**Public Datasets**


### **Data Methodology**


---

#### **1. Data Collection**

* **Sources**: Collect data from social media analytics tools.

  * Platform name
  * Engagements (likes, comments, shares, saves)
  * Impressions/reach
  * Region/audience demographics

---

#### **2. Data Cleaning & Preprocessing**

* Handle missing values and inconsistent formats.
* Normalize platform names and post types.
* Calculate derived metrics such as:

  * **Engagement Rate** = (likes + comments + shares + Views)
  * **Average Engagements per Post** per platform

---

#### **3. Data Aggregation**

* Group posts by platform.
* Compute:

  * Total engagements
  * Number of posts
  * **Average engagements per post**

---

#### **4. Data Analysis**

* Use **descriptive statistics** to summarize platform performance.
* Perform **comparative analysis** of platforms.
* Identify trends using **visual analytics** .

---

#### **5. Visualization & Insights**

* Plot:

  * Bar charts to compare average engagements across platforms.


---

#### **6. Recommendation Development**

* Based on findings, recommend:

  * Which platforms to prioritize.
  * Regional strategies to enhance reach and interaction.

---


## **Data Collection**

This data was obtained from a **social media analytics tools**. The aim is to collect metrics that provide insights into engagement levels and **audience reach across different channels**. Each record included attributes such as:

* `Post_ID`
* `Post_Date`
* `Platform`
* `Hashtag`
* `Content_type`
* `Region`
* `Views`
* `Likes`
* `Shares`
* `Comments`
* `Engagement Level`


### **Data Pre-processing**

**Data Loading**: 
Reading the Raw Dataset which originally existed as a CSV file into a Pandas Dataframe

Reading the data stored in a csv file to pandas DataFrame, named **Viral_Social_Media_Trend_updates**.


```python

# Import a CSV file to pandas,

# Solution

import pandas as pd

import matplotlib.pyplot as plt

import numpy as np

Viral_Social_Media_Trend_updates_df = pd.read_csv("C:/Users/HP/Downloads/Viral_Social_Media_Trend_update.csv")

Viral_Social_Media_Trend_updates_df

```

<img width="730" height="311" alt="Capture" src="https://github.com/user-attachments/assets/0c308dc5-3957-4ce5-83d7-ce8e458cb3d1" />



## **Data Inspection And Cleaning**
- **1. Check for Missing values**:

```python

# checking if there any Missing Values
# SOLUTION

Viral_Social_Media_Trend_updates_df.isna().any()

```
<img width="238" height="173" alt="Capture" src="https://github.com/user-attachments/assets/5983dcfd-9e0c-4ea1-bf91-3a0eb7b0128e" />



```python

# Total number of the datasets/datapoints
len(Viral_Social_Media_Trend_updates_df)

```

<img width="445" height="63" alt="len" src="https://github.com/user-attachments/assets/ebe68d7e-2aca-4671-9ec8-f9ca5fbfcbdc" />


- **2. Check for  Duplicates**:

```python


# Checking for Duplicates

# SOLUTION


Viral_Social_Media_Trend_updates_df.drop_duplicates()


```

<img width="784" height="314" alt="duplicates" src="https://github.com/user-attachments/assets/a9e3cb00-6a23-4d17-9d1e-cf58d6e4b860" />


- **4. Handling Duplicates**:

```python

# re-counting our data point again 

# solution
len(Viral_Social_Media_Trend_updates_df)

# This shows that there was NO duplicates on our dataset

```
<img width="462" height="181" alt="handly_duplicates" src="https://github.com/user-attachments/assets/6db46a40-9167-4ef9-9636-8fe46521d8c2" />



### **Data Filtering And Aggregation**

```python

# Changing the display format using Pandas

# SOLUTION
pd.set_option("display.float_format", "{:,.0f}".format)



# getting the highest average engagement level on Views

# SOLUTION

ranked_Viral_Social_Media_Trend_updates_df_view = Viral_Social_Media_Trend_updates_df.pivot_table(values = "Views", index = "Platform", aggfunc = np.mean)

ranked_Viral_Social_Media_Trend_updates_df_view


```
<img width="300" height="150" alt="Capture" src="https://github.com/user-attachments/assets/d849eb1e-c38f-412e-b1c0-0d24f6b5ad17" />


## **Data Sorting And Ranking on Views**

```python

# ranking the data to get the highest values from top to bottom

# SOLUTION

ranked_Viral_Social_Media_Trend_updates_df_view.sort_values("Views", ascending = False)

```
<img width="218" height="142" alt="hihhest" src="https://github.com/user-attachments/assets/baffc064-732f-4ae9-8767-64640b337371" />



```python


# getting the highest average engagement level on Likes

# SOLUTION



ranked_Viral_Social_Media_Trend_updates_likes_df = Viral_Social_Media_Trend_updates_df.pivot_table(values = "Likes", index = "Platform", aggfunc = np.mean)

ranked_Viral_Social_Media_Trend_updates_likes_df

```

<img width="209" height="152" alt="likes" src="https://github.com/user-attachments/assets/2e8bd1e0-cb19-4eb9-a70c-b059a1ed3337" />


## **Data Sorting And Ranking on Likes**

```python

# ranking the data to get the highest values from top to bottom on likes

# SOLUTION
ranked_Viral_Social_Media_Trend_updates_likes_df.sort_values("Likes", ascending = False)

```

<img width="209" height="152" alt="ranked" src="https://github.com/user-attachments/assets/1fe469cb-c6e5-4de3-9972-8fa45cce9f01" />



```python

# getting the highest average engagement level on Shares

# SOLUTION



ranked_Viral_Social_Media_Trend_updates_df_shares = Viral_Social_Media_Trend_updates_df.pivot_table(values = "Shares", index = "Platform", aggfunc = np.mean)

ranked_Viral_Social_Media_Trend_updates_df_shares

```
<img width="203" height="144" alt="share" src="https://github.com/user-attachments/assets/7ebb6b6c-f260-4011-826a-85c081b61d2a" />


## **Data Sorting And Ranking on Shares**

```python

# ranking the data to get the highest values from top to bottom on Shares

# SOLUTION
ranked_Viral_Social_Media_Trend_updates_df_shares.sort_values("Shares", ascending = False)

```

<img width="157" height="140" alt="ranked_sahe" src="https://github.com/user-attachments/assets/7053023b-0cd8-4d6a-b798-2bb08faa8806" />


```python



# getting the highest average engagement level on Comments

# SOLUTION



ranked_Viral_Social_Media_Trend_updates_df_comments = Viral_Social_Media_Trend_updates_df.pivot_table(values = "Comments", index = "Platform", aggfunc = np.mean)

ranked_Viral_Social_Media_Trend_updates_df_comments

```

<img width="251" height="146" alt="comment" src="https://github.com/user-attachments/assets/1c69e3b2-68c4-486c-80a7-065153776c95" />





## **Data Sorting And Ranking on Comments**

```python

ranked_Viral_Social_Media_Trend_updates_df_comments.sort_values("Comments", ascending = False)

```

<img width="235" height="155" alt="highest_comment" src="https://github.com/user-attachments/assets/7d5ca671-0b39-4a1e-8a77-f3ab2598222c" />



**Filtering all the platform with the highest Engagement Level**

```python
# filtering the entire platform

# SOLUTION

the_entire_platform_Viral_Social_Media_Trend_updates_df = Viral_Social_Media_Trend_updates_df.groupby("Platform")[["Views","Likes","Shares","Comments"]].mean()



the_entire_platform_Viral_Social_Media_Trend_updates_df

```

<img width="363" height="149" alt="entire" src="https://github.com/user-attachments/assets/0ded89be-8ab5-4e34-86d6-27104b598a3c" />


## **Data Sorting And Ranking Of Th Entire Platform**


```python


# Sorting the entire Platform

# SOLUTION

the_entire_platform_Viral_Social_Media_Trend_updates_df.sort_values(["Views", "Likes","Shares", "Comments"], ascending = [False, False, False, False])

```
<img width="396" height="139" alt="entire sorted" src="https://github.com/user-attachments/assets/b51b6cb0-e9b8-4552-a86c-6a13a4cc051c" />


## **Checking For The Region With The HighiestEngagement**

```python

# checking the  region with the highest engagement 

# SOLUTION

ranked_region_Viral_Social_Media_Trend_updates_df = Viral_Social_Media_Trend_updates_df.groupby("Region")[["Views","Likes","Shares","Comments"]].sum()

ranked_region_Viral_Social_Media_Trend_updates_df

```
<img width="442" height="241" alt="region_with_high" src="https://github.com/user-attachments/assets/7a26411b-ffeb-4c30-9f52-3e20faee1277" />


## **Ranking/Sorting Data**

```python

# Ranking the Region

# SOLUTION
ranked_region_Viral_Social_Media_Trend_updates_df.sort_values(["Views", "Likes","Shares", "Comments"],ascending = [False,False,False,False])

```

<img width="442" height="241" alt="region_with_high" src="https://github.com/user-attachments/assets/9ecf6a07-9620-4b21-a593-e6716d2e46b5" />




## **Data Visualization**

1. **Visualizing data Views**

```python

# To uncover the Top Most Average Engaging Platform

# SOLUTION

ranked_Viral_Social_Media_Trend_updates_df_view.plot(kind = "bar", color = "Green")

# AXIS LABEL
plt.xlabel("Platform With Highest Ave Engagement")
plt.ylabel("Views")

# TITLE LABEL
plt.title("HIGHEST AVERAGE ENGAGEMENT LEVEL VIEWS")

# SHOWING THE DATA VISUALIZATAION
plt.show()

```

<img width="406" height="263" alt="visualizatio" src="https://github.com/user-attachments/assets/76136cae-9301-4d2f-a8d8-1e4192104ac7" />

2. **Visualizing data Likes**


```python

# To uncover the Top Most Average Engaging Platform Likes

# SOLUTION

ranked_Viral_Social_Media_Trend_updates_df_likes.plot(kind = "bar")

# AXIS LABEL
plt.xlabel("Likes With Highest Ave Engagement")
plt.ylabel("Likes")

# TITLE LABEL
plt.title("HIGHEST AVERAGE ENGAGEMENT LEVEL Likes")

# SHOWING THE DATA VISUALIZATAION
plt.show()

```
<img width="402" height="301" alt="visaul" src="https://github.com/user-attachments/assets/eacb2620-bf6f-4cdf-9427-e1ffba1d4610" />


3. **Visualizing data Shares**

```python
# To uncover the Top Most Average Engaging Platform shares

# SOLUTION

ranked_Viral_Social_Media_Trend_updates_df_shares.plot(kind = "bar")

# AXIS LABEL
plt.xlabel("Shares With Highest Ave Engagement")
plt.ylabel("Shares")

# TITLE LABEL
plt.title("HIGHEST AVERAGE ENGAGEMENT LEVEL Shares")

# SHOWING THE DATA VISUALIZATAION
plt.show()

```
<img width="412" height="297" alt="shares_visual" src="https://github.com/user-attachments/assets/0b44d2d5-a284-4307-852f-73b0ae6ce581" />



4. **Visualizing data Comments**
```python

# To uncover the Top Most Average Engaging Platform Comments

# SOLUTION

ranked_Viral_Social_Media_Trend_updates_df_comments.plot(kind = "bar")

# AXIS LABEL
plt.xlabel("Comments With Highest Ave Engagement")
plt.ylabel("Comments")

# TITLE LABEL
plt.title("HIGHEST AVERAGE ENGAGEMENT LEVEL Comments")

# SHOWING THE DATA VISUALIZATAION
plt.show()

```
<img width="481" height="328" alt="comments" src="https://github.com/user-attachments/assets/9b4ce4f0-070a-4773-94de-cb9cddea752a" />



## **Key Findings**

---
1. **Base On Region**


The **USA** has the **highest overall engagement** across all metrics — including views, likes, shares, and comments. It consistently ranks **#1** in each category, indicating that the **USA audience is the most engaged** with the content among all regions analyzed.

However, while the **UK and Brazil** closely follow in total views, the **UK surpasses Brazil in likes**, showing strong audience appreciation. **Canada** also ranks notably high in likes and comments despite slightly lower total views, suggesting a **quality-over-quantity** engagement trend.


1. **Base On Platform**

 **YouTube has the highest overall engagement level**, with the most views (2,545,648) and strong performance in likes and comments. While TikTok and Instagram show higher numbers in specific areas like shares or likes, **YouTube leads in total reach and consistent engagement across all metrics**, making it the most effective platform for maximizing audience interaction.

---



## **Conclusions**
---

The analysis reveals that **the United States** consistently demonstrates the highest levels of social media engagement across all key metrics — including **views, likes, shares, and comments**. This highlights the U.S. as a crucial region for content creators and brands aiming to maximize their social media impact.

Similarly, when comparing platforms, **YouTube emerges as the most effective channel** for engagement, leading in total views and maintaining strong performance in likes, shares, and comments. While platforms like TikTok and Instagram also show competitive engagement in certain areas, YouTube’s overall reach and consistent performance make it the top choice for maximizing audience interaction and content visibility.

These findings suggest that **focusing content strategies on YouTube and targeting U.S.-based audiences** can significantly boost social media performance and campaign effectiveness.

---



## **Reconmendation**
---

1. **Prioritize YouTube for Maximum Engagement**

   * Since YouTube leads in views, likes, and comments, it should be the primary platform for distributing long-form and high-impact content.
   * Invest in video production, SEO optimization (titles, thumbnails, tags), and consistent posting schedules on YouTube to maintain and boost audience interaction.

2. **Capitalize on Shareability via TikTok**

   * TikTok records the highest number of shares, indicating strong viral potential.
   * Short-form, trendy, and interactive content should be tailored for TikTok to leverage its algorithm and share-driven audience behavior.

3. **Leverage Instagram and Twitter Strategically**

   * Instagram shows competitive like and comment figures, making it valuable for visual branding and audience engagement.
   * Twitter performs well in overall engagement and is effective for real-time interaction, news-style updates, and community building.

4. **Focus Regional Campaigns on High-Engagement Countries**

   * The **USA**, **Canada**, and **UK** show the strongest engagement across all metrics. These regions should be the primary targets for marketing campaigns, influencer partnerships, and paid promotions.
   * Tailor content to suit cultural trends, peak active hours, and language preferences in these regions to deepen connection and relevance.

5. **Experiment and Localize for Emerging Markets**

   * Although countries like **India**, **Brazil**, and **Japan** show slightly lower engagement, they represent large and growing user bases.
   * Test region-specific campaigns with localized content to expand audience reach and tap into emerging opportunities.

6. **Regularly Monitor Platform Trends**

   * Engagement patterns can shift over time. Continuously analyze platform performance, audience feedback, and algorithm updates to adapt strategies and maintain high performance.

---


















# Spotify Churn Analysis Dashboard
## Project Overview

This Power BI project analyzes user churn behavior on a simulated Spotify dataset. The goal is to uncover key behavioral patterns that distinguish active users from churned users and to identify actionable levers for improving user retention and engagement.

While demographics and subscription plans showed minimal influence on churn, behavioral engagement patterns revealed meaningful insights into how users interact with the platform.

## Business Objective

To understand what drives user churn and provide data-driven recommendations that can improve retention through personalized engagement, recommendation tuning, and user experience optimization.

## Dataset Summary

The dataset contains user-level listening metrics, including:

gender, age, country, subscription_type

songs_played_per_day, listening_time, skip_rate

ads_listened_per_week, offline_listening

is_churned (1 = churned, 0 = active)

## Dashboard Structure
Page 1 – Overview

KPIs:

Total Users

Churned Users

Churn Rate (%)

Average Time per Song (mins)

High Skip Rate (%)

Ad Density (ads per minute)

Purpose: Quick snapshot of user base health and engagement performance.

Page 2 – Engagement Insights

Scatter Plot:

Title: “Skimmers vs Immersers: Engagement Patterns”

X-axis: Songs Played per Day

Y-axis: Listening Time

Color: Churn Status

Insight: Churned users play more songs but spend less time per song, while active users play fewer songs but listen longer — indicating deeper engagement.

Column Chart:

Title: “Average Time per Song by Churn Status”

X-axis: Churn Status

Y-axis: Average Time per Song

Insight: Average listening time per song is slightly higher for active users (~3.09 min) than churned users (~3.02 min).

Bar Chart:

Title: “High Skip Users vs Churn Rate”

X-axis: Churn Status

Y-axis: % of High Skip Users

Insight: Skip frequency is closely associated with churn likelihood.

Page 3 – Behavioral Drivers

Key Influencers Visual:

Target: is_churned

Explainers: AvgTimePerSong_user, skip_rate, AdDensity, offline_listening

Purpose: Identify which listening behaviors have the highest predictive power for churn.

Decomposition Tree:

Root: Churn Rate (%)

Explain By: AvgTimePerSong_user → skip_rate → ads_listened_per_week

Aggregation: Count of Users

Purpose: Explore how combinations of behavioral factors impact churn probability.

## Key Findings & Insights
Category	Finding	Business Interpretation
Listening Behavior	Churned users play more songs but spend less time per song.	Indicates “skimming” — users are browsing rather than engaging deeply with content.
Engagement Quality	Active users have slightly higher average listening time per song (3.09 vs 3.02 mins).	Suggests content satisfaction and recommendation quality drive retention.
Skip Rate	High skip-rate users are more likely to churn.	Skipping behavior is an early indicator of disengagement.
Ads Exposure	Ad exposure shows a weak but negative correlation with listening time.	Too many ads reduce listening depth and could increase churn risk.
Demographics	Gender, age, country, and subscription type have minimal effect.	Churn is behavioral, not demographic — focus retention on engagement signals.
## Recommendations
1. Enhance Recommendation Quality

Improve personalized playlists for users showing high skip rates or low time per song.

Evidence shows better recommendation fit increases time-on-platform and retention. (Spotify, Deezer, Pandora studies)

2. Monitor Engagement Quality (not just activity)

Add KPIs like Avg Time per Song and High Skip % as leading indicators of churn risk.

3. Optimize Ad Load

Gradually reduce ad frequency for at-risk free users. Pandora’s large-scale experiment showed excessive ads reduce total listening time and increase churn.

4. Offline Listening Promotion

Encourage users with declining engagement to try offline playback. Research suggests offline listening convenience supports retention.

5. Segment At-Risk Users

Create a daily segment:

AtRisk = IF([AvgTimePerSong_user] < 1.5 || [skip_rate] > 0.3, "At Risk", "Stable")


Export these users for targeted marketing campaigns.

## Research Context (Evidence Base)

Recent studies and experiments across major streaming platforms show:

Skip behavior is one of the strongest indicators of satisfaction and retention.

Recommendation accuracy directly influences continuation intention.

High ad load reduces total listening time and daily engagement frequency.

Offline and uninterrupted listening features improve retention across markets.

(Sources: Spotify Research Blog, Pandora ad experiments, IEEE Music Recommender Systems papers 2021–2024.)

## Future Enhancements

Apply machine learning models (Logistic Regression / XGBoost) to predict churn using behavioral metrics (AvgTimePerSong_user, skip_rate, AdDensity, etc.).

Use clustering (K-Means) to segment listeners into behavioral archetypes — “Skimmers”, “Explorers”, “Immersers”.

Integrate Power BI Data Alerts for real-time monitoring of churn KPIs.

## Summary for Stakeholders

Churn on Spotify-like platforms is not driven by demographics but by listening quality.
Active users engage deeply (fewer songs, longer time), while churners skim (many songs, short time).
Interventions should focus on improving recommendation fit, reducing skip rate, and tuning ad exposure — not on user demographics or plan types.
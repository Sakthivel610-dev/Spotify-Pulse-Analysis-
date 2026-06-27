# Spotify-Pulse-Analysis-
PROJECT OVERVIEW

 The project analyzes 169,909 Spotify songs spanning 100 years (1921-2020) using Power BI, with Machine Learning models integrated through Python scripting to clean missing data and generate predictive insights. 

DATA CLEANING

MACHINE LEARNING MODELS USED

1. Random Forest Classifier - Predicted album_type (Album/Single) for 142,109 rows that had 83% missing data, using balanced training to avoid bias. Result: Single 63%, Album 37%.

2. K-Means Clustering (Unsupervised) - Grouped all songs into 4 personality clusters based on danceability, energy, valence, acousticness, and tempo: Energetic Party, Chill Acoustic, Dark Intense, and Happy Dance.

3. Gradient Boosting Classifier - Predicted popularity category (Low/Medium/High) using 7 audio features, achieving the prediction with a 3-class model.

DASHBOARD STRUCTURE (3 PAGES)

Page 1 - Music Overview: KPI cards (Total Songs, Avg Popularity, Explicit Count), Popularity trend by decade, Album type distribution (ML result), Songs by decade.

Page 2 - ML Intelligence: Feature importance insights, K-Means cluster visualization, Popularity by song type (Waterfall chart), Trending songs by artist.

Page 3 - Audio Deep Dive: Acousticness trend by decade, Top songs and artists table, Predicted popularity category (Pie chart), Popularity by decade and song type (Ribbon chart).

KEY INSIGHTS DISCOVERED
" The data proves: To make a hit song in 2020s — high energy, loud production, dark or intense mood, and low acousticness is the formula."  
" Energy drives popularity. Acousticness kills it. Dark Intense songs win. — All proven by ML ! " 
1. Energy and Loudness are the strongest positive drivers of popularity (correlation +0.497 and +0.467 respectively).

2. Acousticness is the strongest negative driver (correlation -0.593) - acoustic songs are less popular in the streaming era.

3. Dark Intense songs (low valence, high loudness) have the highest average popularity (42.1), which was a counter-intuitive finding validated by real artist patterns.

4. Only 1.06% of songs in the dataset are "hit" songs (popularity 75+), proving that hits are statistically rare.

5. The 2010s and 2020s show the highest average popularity, reflecting the impact of the streaming era.

THEME AND DESIGN

The dashboard uses a Spotify-branded dark theme (#121212 background, #1DB954 green accent) for a premium, professional look consistent with the brand identity.

Technologies Used
Power BI
Power Query
Python
Pandas
Scikit-Learn
DAX
Machine Learning
Project Highlights
Data Cleaning and Transformation
Missing Value Handling
Feature Engineering
Song Clustering and Classification
Popularity Analysis
Interactive Dashboard Development
Business Insights and Recommendations
Spotify-themed Dashboard Design

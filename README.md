# Netflix-EDA

🎬 Netflix Data Analysis
This repository contains a data exploration and visualization analysis of a Netflix content dataset (netflix1.csv). The analysis was performed using Python libraries such as Pandas, Matplotlib, and Seaborn.

📝 Analysis Summary
The dataset, which contains 

8,790 entries and 10 columns, was analyzed to understand content distribution by type, country, release year, genre, and rating. Key steps included data loading, cleaning, and various visualizations. The analysis showed no missing values or duplicates.

📊 Key Findings & Visualizations
1. Content Type Distribution
Netflix content is primarily composed of 

Movies, which account for 6,126 titles, compared to 2,664 TV Shows.

Type	Count
Movie	6,126
TV Show	2,664

Export to Sheets
The average release year for TV Shows is later (2016.63) than for Movies (2013.12).

2. Top Countries by Content Count
The 

United States has the most content on Netflix by a significant margin.

Country	Count
United States		
3,240 


India	
1,057 


United Kingdom	
638 


Pakistan	
421 


Not Given	
287 


Canada	
271 

Japan	
259 

South Korea	
214 

France	
213 

Spain	
182 


Export to Sheets

(See the generated bar chart in the notebook for a visual representation.)

3. Content Release Year Distribution
The distribution of content release years shows a strong skew towards recent years, with the majority of content released after the year 2000, peaking around 2020.


Min Release Year: 1925 


Max Release Year: 2021 


Mean Release Year: 2014.18 


(See the generated histogram for the distribution.)

4. Top 10 Most Common Genres
The most common genres (based on the listed_in column) are:

Dramas, International Movies 

Documentaries 

Stand-Up Comedy 


(See the generated bar plot for the full top 10 list.)

5. Content Rating Distribution
The most frequent content ratings are 

TV-MA and TV-14.

Rating	Count (Approx)
TV-MA		
≈3100 

TV-14		
≈2200 

TV-PG		
≈850 

R		
≈780 


Export to Sheets

(A full list of unique ratings includes: 'PG-13', 'TV-MA', 'TV-PG', 'TV-14', 'TV-Y7', 'TV-Y', 'PG', 'TV-G', 'R', 'G', 'NC-17', 'NR', 'TV-Y7-FV', 'UR'.)


6. Movie Duration Analysis
The analysis focused on movies (6,126 entries)  to examine duration.


The distribution of movie durations is clustered around 

90-110 minutes.

The median movie duration is generally around 

90-100 minutes across most ratings, with some ratings like NC-17 and TV-14 showing a slightly higher median.

Author Chhavi Jain
jchhavi2317@gmail.com

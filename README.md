# Are Explicit Songs More Popular?
Luis Aceves
DSC80 Project @ UCSD

## INTRODUCTION

In this project, I have examined a data set of 114,00 tracks spanning 114 generes. This data was collected
From the Spotify Web API. Courtesty from Yamac Eren which they have created a music_tracks.csv in Kaggle.
The data set provides multiple of columns such as names of artist(s) and albumn titles but more importantly, there are
more specific column that I will be analyzing for my given research question that will be explained below.
First, I will clean the data set then create an exploratory data analyis to state an understaning of the data set.
Finally, my research question for this Data Science is do explicit tracks tend to be more popular than non-explicit tracks?
I will attempt to build a model that predicts whether there is a relationship between popularity and explicit tracks to predict wehter songs that are explicit are more ppopular than nonexplicit. 



## DATA CLEANING and Exploratory Data Analysis
First thing I am going to do is that I am going to remove columns that are not neccsassry for my research question

Cleaning
1. I will drop irrelevant columns that do not help in this research question and I am only keeping columns that 
relevent to this question. I am dropping:

artists,album_name,duration_ms,release_date,danceability,energy,
key,loudness,mode,speechiness,acousticness,instrumentalness,liveness,valence,tempo,time_signature

The reasoning for not using track_id rather than using artist is that so each row can be a unique track

2. I will be picking five genres from the music genres. The reasoning for why I chose these specifcally is 
these music genres I have researched into being the top genres with highest explicit numbers. 
additionally I chose the more broad genre name such as 'dance' instead of 'dance-pop' as theyre more of a sub-genre
for that main genre. Furthermore I will be cleaning any repeated songs (same songs)

3. Lastly, I will be plotting these dataFrame onto a histogram to see how the data behaves
The purpose of the pviot table is to see how easier it is to read the table.
The Population Distribution plot to see how popularity is distributed. A bar chart to compare the number of explicit 
and non-explicit tracks. A bivariate analysis between populairty and explicit to see wheter songs in a group are either similar or not
Lastly a pivot table showing the average popularity of explicit and non-explicit.

## Assessment of Missingness

I tested if the missingness of followers depended on the other columns in the dataset which test with 1000 shuffles. The reasoning for 1000 is that I viewed it as the right amount of shuffles without it being too little or too high. Additionally, I stuck with the significance level of 0.05 which is the most common significance level. 

With Genre as in it is in its own categorical variable. I used the total variation distance (TVD) was 
I got 0.0 which which rejected the null hypothesis. This means that followers doesn't follow what genre which the song is missing. In this case it means the null what I saw was too big to be luck meaning it's likely to be common.

<iframe
  src="==missingness-tvd.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

With Popularity I viewed that it is numerical, I used the K-S (Kolmogorov–Smirnov) test which shows two distributions. This p-value ended also being 0.0 so it has rejected the null which means that for followers has a trend that depends on the populairty. 


Explicit has two categories which I used the difference in proportion for explicit tracks. For this it is also fails to reject the hypothesis as the p-value was 0.83 which is > 0.05. This means that followers doesn't depend on the track.

## Hypothesis Testing

In this report, I decided to test whether explicit tracks are more popular than non-explicit tracks.

Null Hypothesis



## Framing a Prediction Problem



## Baseline Model



## Final Model



## Fairness Analysis





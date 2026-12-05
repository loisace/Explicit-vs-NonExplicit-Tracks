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



## Data Cleaning and Exploratory Data Analysis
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

<iframe src="popularity-his.html" width="800" height="600" frameborder="0"></iframe>

<iframe src="popularity-box.html" width="800" height="600" frameborder="0"></iframe>


## Assessment of Missingness

I tested if the missingness of followers depended on the other columns in the dataset which test with 1000 shuffles. The reasoning for 1000 is that I viewed it as the right amount of shuffles without it being too little or too high. Additionally, I stuck with the significance level of 0.05 which is the most common significance level. 

With Genre as in it is in its own categorical variable. I used the total variation distance (TVD) was 
I got 0.0 which which rejected the null hypothesis. This means that followers doesn't follow what genre which the song is missing. In this case it means the null what I saw was too big to be luck meaning it's likely to be common.

<iframe src="missingness-tvd.html" width="800" height="600" frameborder="0"></iframe>

With Popularity I viewed that it is numerical, I used the K-S (Kolmogorov–Smirnov) test which shows two distributions. This p-value ended also being 0.0 so it has rejected the null which means that for followers has a trend that depends on the populairty. 


Explicit has two categories which I used the difference in proportion for explicit tracks. For this it is also fails to reject the hypothesis as the p-value was 0.83 which is > 0.05. This means that followers doesn't depend on the track.

## Hypothesis Testing

In this report, I decided to test whether explicit tracks are more popular than non-explicit tracks.

Null Hypothesis: Explicit and non-explicit tracks have the same popularity, if there are differences it is due to random chance

Alternate Hypothesis: Explicit tracks have more popularity than non-tracks.

Test Statistic: For my test statistic I will use difference in mean popularity. I decided to use popularity as my numerical.

I ran a permutation test with same shuffles in my Missingness section and my p-value was around 0.24 which means that it failed to reject the null hypothesis. This is not enough data/evidence to prove that explicit songs are more popular and this is because songs like in certain genres like rap and country do more better than other genres than hip-hop and dance music.

## Framing a Prediction Problem

Prediction Problem

The prediction problem I have developed is that I will predict the tracks populairty from a scale 0 - 100. In this problem it is a regression problem becase of it being numerical.

The reason why this is useful is that the artist can possibly predict the popularity of a song. Addiitonally this connects with my predction question

The prediction I will use the RMSE (root mean squared error) becaise of how many populairty number which makes it easy to understand. The smaller the RMSE equals to better predicitons.



## Baseline Model

My baseline model is a simple linear regression that uses two features which are explicit and track_genre. 

With my baseline model I got a RMSE test of 30.62. This means taht my predicitoin are off by around 30 points.

This model may not seem as a good approach because these two features don't provide enough evidence if there are some songs that are more popular and higher numerical in popularity column.


## Final Model

The final model, I added a few things to my baseline.

I added followers as some artisit may have more follwoers when they have a newly released song which may lead to increase in number of populairty. 

I addded danceability which these songs are more likely to have be played at areas where they a lot of traction such as restaurats, parties, hotel lobbies, etc.

Lastly I added energy where these more "hype" songs can stand out more. Typlically music like loud DJ, dance music, etc may lead to more attaraction.

I changed from linear regression to DecisionTreeRegression because a Decision Tree can help find any unfamiliar patterns.

Addiitionally I used GridSearchCV which checks every combination and picks the one that is the best one. Mostly followed leecture following with max depth.

The final model test RMSE is around 26.10-26.20. compared to baseline in final model 30.61.


## Fairness Analysis

In this section I view whether my final model did better than before. 

Null hypothesis: The model is better and more fair. The RMSE is similar for for non-explicit and explicit songs. 

Alternate Hypothesis: The model seems to be not so fair as the RMSE is different for both groups.


The observed Difference in RMSE is 26.11 and significance level is 0.05.





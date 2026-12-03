Personal Dataset project for MATH 144



Motivation 

The motivation for the data analysis was to figure out what correlation, if any, is there between different auditory features of a song and its popularity. I wanted to figure out to what extent it would be possible to predict a song's popularity using just these audio features. This analysis could give insight into how much of a song's popularity depends on the actual music and how much is dependent on other factors. 

Data selection

The original dataset came from Kaggle at https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset/data. I selected the dataset for the wide selection of over 100,000 songs with an even distribution of popularity scores and relatively equal spread across genres. The dataset was extracted originally from the Spotify API. The dataset also had a number of auditory features such as danceability, valence, energy, acousticness, liveness, speechiness, loudness, and instrumentalness. 

Cleaning

I started by removing tracks that were missing ID labels and popularity scores since those were essential to the analysis. There also weren't that many NA values for the features that I was looking at, so I removed them. I also removed tracks with duplicated track IDs and removed tracks with popularity 0. I did this because there were a lot of these tracks clogging up the linear correlation, and they weren't really useful to the analysis. 

Exploratory Data Analysis

I noticed from a histogram that the distribution of popularity scores was approximately normal. I also used a scatterplot matrix to try to evaluate the correlations between the features and popularity, but the amount of points made it hard to parse. To try to examine these relationships, I created a heat map showing the mean z-score of different features across several prominent genres. To do this I first had to extract the prominent genres from the data frame. I then had to standardize the data so that the scores in different features were comparable to each other. This was done by mutating across the columns using the scale() function. Finally, I calculated the mean z-score for each feature-genre combination and arranged them in long data format using pivot_longer(). This gave me a heat map that showed the auditory "character" of each genre. 

Just to get a sense of the correlations, I also made a preliminary linear model using the features danceability, valence, energy, acousticness, liveness, and speechiness to predict popularity. Roughly 1% of the variance in the data was explained by the model, which meant I had to aggregate the data more or try different predictors. 

Supervised Learning

I created a secondary model that included the predictors loudness, instrumentalness, tempo, explicit, and mode. I also included the predictor genre which added 112 coefficients. The result of this model was an Adjusted R^2 of 0.451. This would be very good, except I had the suspicion that genre was the predictor doing the heavy lifting in the model. After running a model with just genre as the predictor, the model had an Adjusted R^2 of 0.445. This means the model wasn't actually giving me any relevant information about the relationship between the audio features and popularity. I realized that in order to learn anything from the data, I would have to split the songs by genre and fit a model for each genre. 



Visualization Analysis

 The histogram at the bottom of the page shows the distribution of the correlation coefficients of each model, ranging from 0.4 to below 0.0001. This R squared value represents the amount of variance in each genre that is explained by each genre's model, giving us a relatively good idea of the predictability of the popularity of songs in different genres based on the auditory predictors. The histogram appears to have a heavy right skew, showing that the majority of genres do not have songs whose popularity is very predictable at all. A set few, however, do have popularity ratings that can be predicted somewhat accurately using auditory predictors. 9 out of the 113 distinct genres had an R^2 value above 0.2, while 25 were over 0.1.  This proves that analysis must be done by genre instead of globally to achieve any meaningful result.  Models between genres differed greatly from each other in the magnitude and sign of their coefficients; the effect of this when analysis is done globally is that these opposing trends between genres cancel out, leaving you with little to no correlation. It also shows that the popularity of music in most genres depends less on the actual musical qualities of the song but more on other factors not shown in this dataset like artist popularity, marketing, lyrics, and other less quantifiable factors.


The uploaded analysis pdf shows the result of cleaning, exploratory data analysis, and multiple linear regression on the dataset spotify100k.csv - a dataset of one hundred thousand spotify tracks taken from the spotify API with data on auditory features of each song, its genre, and its popularity score. My goal was to determine if song popularity could be predicted by after much trial and error, I found the most useful way to predict a song's popularity was to first divide them by genre and create a linear model for each genre.

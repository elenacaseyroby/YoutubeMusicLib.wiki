# Code Submission Info

I am submitting the code I wrote to calculate the linear regression on the trends page of my app.  Specifically I would like you to look at the following functions in the Trends.py file(https://github.com/elenacaseyroby/YoutubeMusicLib/blob/master/app/Trends.py): 
* get_genre_regression_data()
* get_genre_listens()
* get_genre_likes()
* get_regression_line(). 
 
The functions are described in detail in the Documentation section below.

You can play with the feature, here:
* http://youtube-music-library.herokuapp.com/my-trends
* user: test.ytml@gmail.com
* password: TestTest

For a full picture, all of the relevant functions and files are outlined, here:
* Model: https://github.com/elenacaseyroby/YoutubeMusicLib/blob/master/app/Trends.py
    * Functions: get_genre_regression_data(), get_genre_listens(), get_genre_likes(), get_regression_line()
* Controller: https://github.com/elenacaseyroby/YoutubeMusicLib/blob/master/app/views.py
    * Functions: trends()
* Javascript: https://github.com/elenacaseyroby/YoutubeMusicLib/blob/master/app/static/js/trends.js
    * Functions: loadGenreScatterPlot(), prepareRegressionDataForPlotly()
* View: https://github.com/elenacaseyroby/YoutubeMusicLib/blob/master/app/templates/trends.html

# Documenation 

## Overview
The trends page shows a user's most played genres for a given time period, where a play is any video played more than once.  It also shows the correlation between the number of played videos and the number of liked videos in a genre for each user.  If the correlation is strong, genre plays might be a good indicator of what videos a user might like.  

## I. Database Table Structure 
(only relevant columns and tables included)
![](http://i1108.photobucket.com/albums/h417/metaphoricalfruit/Screen%20Shot%202017-01-16%20at%2011.15.58%20PM_zpsocfc04vr.png)

## II. Queries
Trends.py prepares all the data for the trends page, so it is where we will find the the queries that pull the data for the linear regression chart. 

* The get_genre_regression_data() function prepares the data for the Plotly scatter plot chart, storing them as a list of x,y values, where the number of listened videos in a genre is x and the number of liked videos in a genre is y:
```
def get_genre_regression_data(user_id, start_date, end_date):
    # Pair genre likes and genre listens into x, y values by genre.
    video_listens_by_genre = get_genre_listens(
        user_id=user_id, start_date=start_date, end_date=end_date)
    video_likes_by_genre = get_genre_likes(
        user_id=user_id, start_date=start_date, end_date=end_date)
    regression_data = []
    for genre in video_listens_by_genre:
        if video_listens_by_genre[genre] > 0:
            track = (
                video_listens_by_genre[genre],
                video_likes_by_genre[genre])
            regression_data.append(track)
    return regression_data
```
* The get_genre_listens() function returns each genre name with the number of videos that the user has listened to in that genre within the given date range:
```
def get_genre_listens(user_id, start_date, end_date):
    # Count number of videos that user has listened to by genre.
    sql = text("""
        SELECT genres.id,
        genres.name,
        (SELECT COUNT(*)
            FROM videos
            JOIN vids_genres ON videos.youtube_id = vids_genres.youtube_id
            WHERE vids_genres.genre_id = genres.id
            AND genres.name != 'music' AND
            (SELECT COUNT(*)
                FROM listens
                WHERE user_id = :user_id 
                AND youtube_id = videos.youtube_id
                AND listened_to_end = 0
                AND listens.time_of_listen > :start_date 
                AND listens.time_of_listen < :end_date
            ) > 0
        ) AS count_videos_listened
        FROM genres
        ORDER BY count_videos_listened DESC, genres.name ASC;""")
    results = models.engine.execute(
        sql, user_id=str(user_id), start_date=start_date, end_date=end_date)
    rows = results.fetchall()
    genre_listens = {}
    for row in rows:
        genre_listens[row[1]] = row[2]
    return genre_listens
```

* The get_genre_listens() function returns each genre name with the number of liked videos that the user has listened to in that genre within the given date range.  For now, a video is "liked" if a user has listened to it 3+ times ever.  In the future I hope to implement a more complex algorithm in which the value of a listen decays over time:
```
def get_genre_likes(user_id, start_date, end_date):
    # Count number of videos that user has liked by genre,
    # For now, a video is "liked" if it has 3+ listens ever.
    sql = text("""
        SELECT genres.id,
        genres.name,
        (SELECT COUNT(*)
            FROM videos
            JOIN vids_genres ON videos.youtube_id = vids_genres.youtube_id
            WHERE vids_genres.genre_id = genres.id
            AND genres.name != 'music' AND
            (SELECT COUNT(*)
                FROM listens
                WHERE user_id = :user_id 
                AND youtube_id = videos.youtube_id
                AND listened_to_end = 0
                AND listens.time_of_listen > :start_date 
                AND listens.time_of_listen < :end_date
            ) > 0 AND
            (SELECT COUNT(*)
                FROM listens
                WHERE user_id = :user_id 
                AND youtube_id = videos.youtube_id
                AND listened_to_end = 0
            ) > 2
        ) AS count_videos_relistened
        FROM genres
        ORDER BY count_videos_relistened DESC, genres.name ASC;""")
    results = models.engine.execute(
        sql, user_id=str(user_id), start_date=start_date, end_date=end_date)
    rows = results.fetchall()
    genre_likes = {}
    for row in rows:
        genre_likes[row[1]] = row[2]
    return genre_likes
```
## III Regression Analysis

* To find the correlation between listens and likes, the least squared regression line is calculated using the following equations:

* ![](http://i1108.photobucket.com/albums/h417/metaphoricalfruit/Screen%20Shot%202017-01-16%20at%2010.48.38%20PM_zpsijwh4c40.png)
* ![](http://i1108.photobucket.com/albums/h417/metaphoricalfruit/Screen%20Shot%202017-01-16%20at%2010.48.27%20PM_zpsnrka53lt.png)
(equations from http://brownmath.com/stat/leastsq.htm)

* The get_regression_line() function takes the list of points output by the get_genre_regression_data() function and outputs a dictionary with keys 'm' and 'b' of the regression line y = m * x + b:
```
def get_regression_line(list_of_points):
    if not list_of_points:
        regression_line = {'m': 0, 'b': 0}
        return regression_line
    else:
        m = 0
        b = 0
        n = 0
        sumx = 0
        sumy = 0
        sumxsquared = 0
        sumxy = 0
        for point in list_of_points:
            if point[0] > 0:
                n = n + 1
                sumx = sumx + point[0]
                sumy = sumy + point[1]
                sumxsquared = sumxsquared + point[0] * point[0]
                sumxy = sumxy + point[0] * point[1]
        if n > 0:
            m_top = float(sumxy - (sumy * (sumx / n)))
            m_bottom = float(sumxsquared - (sumx * (sumx / n)))
            if m_bottom != 0 and m_top != 0:
                m = float(m_top / m_bottom)
            b_top = float(sumy - m * sumx)
            b_bottom = float(n)
            if b_bottom != 0 and b_top != 0:
                b = float(b_top / b_bottom)
        # Where y = m * x + b
        regression_line = {'m': m, 'b': b}
        return regression_line
```

* To find the strength of the correlation between listens and likes, we look at the correlation coefficient, m. The correlation is strong if m >= .7, it is moderate if .7 > m > .3 and it is weak if m <= .3
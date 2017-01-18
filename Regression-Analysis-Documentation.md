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
The trends page shows a user's most listened genres for a given time period, where a listen occurs every time a video is played.  It also shows the correlation between the number of listens in a genre and the number of liked videos in that genre for each user.  If the correlation is strong, genre listens might be a good indicator of what videos a user might like.  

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
* The get_genre_listens() function returns each genre name with the number of listens in that genre within the given date range.  A listen is stored every time a video is played:
```
def get_genre_listens(user_id, start_date, end_date):
    # Count number of videos that user has listened to by genre.
    sql = text("""
        SELECT genres.name,
        (SELECT COUNT(*)
            FROM listens
            JOIN vids_genres ON listens.youtube_id = vids_genres.youtube_id
            WHERE vids_genres.genre_id = genres.id
            AND genres.name != 'music'
            AND listens.user_id = :user_id 
            AND listens.listened_to_end = 0
            AND listens.time_of_listen >= :start_date 
            AND listens.time_of_listen <= :end_date
        ) AS total_listens_count
        FROM genres;""")
    results = models.engine.execute(
        sql, user_id=str(user_id), start_date=start_date, end_date=end_date)
    rows = results.fetchall()
    genre_listens = {}
    for row in rows:
        genre_listens[row[0]] = row[1]
    return genre_listens
```

* The get_genre_likes() function returns each genre name with the number of liked videos that the user has listened to in that genre within the given date range.  For now, a video is "liked" if the user has listened to it 5+ times ever.  In the future I hope to implement a more complex algorithm in which the value of a listen decays over time:
```
def get_genre_likes(user_id, start_date, end_date):
    # Count number of videos that user has liked by genre,
    # For now, a video is "liked" if it has 3+ listens ever.
    sql = text("""
        SELECT genres.name,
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
                AND listens.time_of_listen >= :start_date 
                AND listens.time_of_listen <= :end_date
            ) > 0 AND
            (SELECT COUNT(*)
                FROM listens
                WHERE user_id = :user_id 
                AND youtube_id = videos.youtube_id
                AND listened_to_end = 0
            ) > 4
        ) AS count_videos_relistened
        FROM genres;""")
    results = models.engine.execute(
        sql, user_id=str(user_id), start_date=start_date, end_date=end_date)
    rows = results.fetchall()
    genre_likes = {}
    for row in rows:
        genre_likes[row[0]] = row[1]
    return genre_likes
```
## III Regression Analysis

* To show the correlation between listens and likes, the least squared regression line and the correlation coefficient are calculated using the following equations:

* ![](http://i1108.photobucket.com/albums/h417/metaphoricalfruit/Screen%20Shot%202017-01-16%20at%2010.48.27%20PM_zpsqraoj0uz.png)
* ![](http://i1108.photobucket.com/albums/h417/metaphoricalfruit/Screen%20Shot%202017-01-16%20at%2010.48.38%20PM_zpsfamw4jc6.png)
* ![](http://i1108.photobucket.com/albums/h417/metaphoricalfruit/Screen%20Shot%202017-01-17%20at%2011.49.07%20AM_zpsak3je13n.png)
(m and b formulas from http://brownmath.com/stat/leastsq.html, r formula from http://www.statisticshowto.com/)

* The get_regression_line() function takes the list of points output by the get_genre_regression_data() function and outputs a dictionary with keys 'm' and 'b' (of the regression line y = m * x + b) and 'r' (the correlation coefficient):
```
def get_regression_line(list_of_points):
    if not list_of_points:
        regression_line = {'m': 0, 'b': 0, 'r': 0}
        return regression_line
    else:
        n = 0
        sum_x = 0
        sum_y = 0
        sum_xsquared = 0
        sum_ysquared = 0
        sum_xy = 0
        for point in list_of_points:
            if point[0] > 0:
                n = n + 1
                sum_x = sum_x + point[0]
                sum_y = sum_y + point[1]
                sum_xsquared = sum_xsquared + point[0] * point[0]
                sum_ysquared = sum_ysquared + point[1] * point[1]
                sum_xy = sum_xy + point[0] * point[1]
        m_top = float((n * sum_xy) - (sum_y * sum_x))
        m_bottom = float((n * sum_xsquared) - (sum_x * sum_x))
        m = 0
        if m_bottom != 0:
            m = float(m_top / m_bottom)
        b_top = float(sum_y - m * sum_x)
        b_bottom = float(n)
        b = float(b_top / b_bottom)
        r_top = float((n * sum_xy) - (sum_x * sum_y))
        r_bottom = float(sqrt(
            ((n * sum_xsquared) - (sum_x * sum_x)) *
            ((n * sum_ysquared) - (sum_y * sum_y))))
        r = 0
        if r_bottom != 0:
            r = float(r_top / r_bottom)
        # Where y = m * x + b is the regression line
        # and r is the correlation coefficient.
        regression_line = {'m': m, 'b': b, 'r': r}
        return regression_line
```

* To find the strength of the correlation between listens and likes, we look at the correlation coefficient, r. We consider the correlation to be strong if r >= .7, moderate if .7 > r > .3 and weak if r <= .3
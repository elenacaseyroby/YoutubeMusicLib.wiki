# Regression Analysis

## Overview
The trends page shows a user's most played genres for a given time period, where a play is any video played more than once.  It also shows the correlation between the number of played videos are to the number of liked videos in a genre for each user.  If the correlation is strong, genre plays might be a good indicator of what videos a user might like.  

## How Data is Pulled
I. Database Table Structure (only relevant columns included):
![](http://i1108.photobucket.com/albums/h417/metaphoricalfruit/Screen%20Shot%202017-01-16%20at%2011.15.58%20PM_zpsocfc04vr.png)

II. Queries:
    * This is an example of a query that would pull the number of videos user 50 listened to in each genre between December 1, 2016 and January 1, 2017:
```
SELECT genres.id,
        genres.name,
        (SELECT COUNT(*)
            FROM videos
            JOIN vids_genres ON videos.youtube_id = vids_genres.youtube_id
            WHERE vids_genres.genre_id = genres.id
            AND genres.name != 'music' AND
            (SELECT COUNT(*)
                FROM listens
                WHERE user_id = 50 
                AND youtube_id = videos.youtube_id
                AND listened_to_end = 0
                AND listens.time_of_listen > '2016-12-01' 
                AND listens.time_of_listen < '2017-01-01'
            ) > 0
        ) AS count_videos_listened
        FROM genres
        ORDER BY count_videos_listened DESC, genres.name ASC;
```
    * This is an example of a query that would pull the number of videos user 50 liked in each genre that they listened to between December 1, 2016 and January 1, 2017.  For now, "Liked" is defined as a video that is played 3+ times (in future, I will probably implement a more complex algorithm in which the value of a listen decays over time):
```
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
        ORDER BY count_videos_listened DESC, genres.name ASC;

        SELECT genres.id,
        genres.name,
        (SELECT COUNT(*)
            FROM videos
            JOIN vids_genres ON videos.youtube_id = vids_genres.youtube_id
            WHERE vids_genres.genre_id = genres.id
            AND genres.name != 'music' AND
            (SELECT COUNT(*)
                FROM listens
                WHERE user_id = 50 
                AND youtube_id = videos.youtube_id
                AND listened_to_end = 0
                AND listens.time_of_listen > '2016-12-01'
                AND listens.time_of_listen < '2017-01-01'
            ) > 0 AND
            (SELECT COUNT(*)
                FROM listens
                WHERE user_id = 50 
                AND youtube_id = videos.youtube_id
                AND listened_to_end = 0
            ) > 2
        ) AS count_videos_relistened
        FROM genres
        ORDER BY count_videos_relistened DESC, genres.name ASC;
```

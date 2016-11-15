# Completed 
## Week 5
* Eliminate bug at page load
* Allow for multiple searches on one page load
* Design database structure
* Set up logins form
* Create local mysql db

## Week 6
* Update code to post listens from play page to database 
* Update db structure to better fit storage needs
* Map out what "listens" page should look like (this will also be the confirmations page) 
* Map out what "library" page should looks like

## Week 7
* Build new "play" page that renders one iframe at a time and renders other videos as elements of a list, each with their own play button
* Add "selected videos" section to play page
* Add "related videos" section to play page
* Auto-play random related videos, when playing searched videos and auto-play next vid in list, when playing user's playlist.

## Week 8
* Build "Listens" page that reflects all recent listens and allows user to clean data/update db and save vids to their library
* Create "library" page for saved vids

## Week 9-12:
* "Play" page: Play videos with quotes in the titles
* "Play" page: Videos stream from one to the next on play page even when window is minimized.
* Pull rows with data containing non-unicode characters. or I need to change the way videos are saved so non unicode characters are removed before any post is made.
* Only update rows of data that have changed on "Submit Updates" so that user can save updates on listens page without updating video data for every instance of the video (every listen).
* Ability to filter the "Library"/"Listens" page by artist.
* Ability to delete vids from library
* Add some sort of date picker functionality to the date range at the top of the "Listens" page.
* Launch to Heroku
* Implement logins
* Pull and save genres, similar artists, state (ex. NY), and years active from Lastfm and uploader and description from Youtube on play.
* Implement playlists: users can add, update and delete playlists on the "Library"/"Listens" page. Ability to reorder by dragging and dropping tracks. Play playlist by double clicking a track and hide playlist by clicking tape icon.
* "Library"/"Listens" page refactored so you can search videos and playlists without refreshing the whole page so that videos can play uninterrupted.
* Add css and bootstrap

# November
* Merge "Listens" and "Library" into one page
* Add option to view "All Indexed Videos" (up to 1500 videos)
* Add pagination when number of rows in table exceed 100

# Upcoming Features & Improvements:
* User Guide 
* Shareable links
* "Play" page: 
     * Forward and Back buttons on play page.
* "Listens" page: 
     * Searchable genres dropdown that allows you to tag more than one genre per video.  Use bootstrap
     * Way to moderate user generated data
     * If textbox is blank, set to undefined
     * Remove spaces from beginning and end of textfield entries before posting to db
     * Advanced filtering
     * Advanced video information editing so users can add genres, etc.
* Refactor: 
     * Clean up redundant play.js and playvideo.js code, implement more classes like "video", "listen", and "playlist" with methods like play, add, update, delete to reduce redundancy in code base and make more legible to outsiders. 
     * Use SQLalchemy to prevent against sql injections 
     * Update authentication process: save login credentials on server instead of in code. Heroku can help.
* Data Visualization Page: Analysis of what user tends to listen to depending on time of day/week/year. 

# Lofty Goals:
* Ability to play whole album or list of videos by artist, genre, etc. through website. (would prob involve storing a list of ids from db and then doing something like this http://stackoverflow.com/questions/12989015/youtube-iframe-api-fires-all-events-twice)
* Once enough user data is collected, write and implement a collaborative filtering recommender algorithm to recommend new music to users.






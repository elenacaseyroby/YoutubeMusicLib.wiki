## TODO 
* auto-update fields for same vid on "listens" page so that user can save updates on listens page without updating video data for every listen containing the same video.
* add play functionality to "listens" page
* create functional logins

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
* Build "Listens" page that refelects all recent listens and allows user to clean data/update db and save vids to their library
* Create "library" page for saved vids


# Upcoming Features:
* "Listens" page: Searchable drop down that populates with db content and lets you enter something new if it doesn't exist yet - use for Artists, Albums etc.
* "Play" page: Forward and Back buttons on play page.
* "Listens" page: Searchable genres dropdown that allows you to choose more than one.  Maybe selected appear at top of list.  Or selecting option on dropdown will add to a nice stylized list that allows you to delete your additions before submitting.
* Way to moderate user generated data
* "Listens" page: If textbox is blank, set to undefined
* Remove spaces from beginning and end of textfield entries before posting to db
* Add some sort of date picker functionality to the date range at the top of the displayupdate_data.html page.
* Ability to filter library 
* Ability to delete vids from library

# Upcoming Bug Fixes:
* auto-update fields for same vid on "listens" page so that user can save updates on listens page without updating video data for every listen containing the same video.
* Fix error on displayupdate_data.html page: UnicodeDecodeError: 'ascii' codec can't decode byte 0xf3 in position 17: ordinal not in range(128)
     * needs to be able to pull rows with data containing non-unicode characters. or I need to change the way videos are saved so non unicode characters are removed before any post is made.
* "Play" page: Videos stream from one to the next on play page even when window is minimized.
* "Play" page: Play videos with quotes in the titles




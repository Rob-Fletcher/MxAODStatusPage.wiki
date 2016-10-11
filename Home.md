Welcome to the MxAODStatusPage wiki!

Stuff that needs to be rewritten:

##Navigation bar 
Mostly needs a few cosmetic fixes.
Currently uses ajax call to PHP script to populate the htags menu. Would probably be better to just   generate a JSON file when running the update script and have Javascript read that.

##Sample Page
This is currently a separate php page from the main page. All header and body info common between the two is just duplicated. Should move all of this stuff to the main page. Place divs that start empty but are populated by Javascript (and with ajax -> php calls) that will all be part of the main page. Maybe even move the search bar to a Navbar element that has a dropdown list of returned results. This way its always there and you dont need to worry about going back home to find a new file.

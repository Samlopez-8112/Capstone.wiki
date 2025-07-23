Favorite locations uses the same logic as recent locations using _handleLongPress()

Updated _showPinnedLocations() to read the differences between a favorite location and a recent location, limit the recents down to three, and add the option in the form of a star where pressing the empty star adds any recent pinned location to the favorite location list. 

Updated _buildPinTile() to show the coordinates, favorite toggle (star) and tapping the location will go to that location. Pressing the full star on the favorite locations list removes the location from the favorite list and it doesn't go to the recent locations. 
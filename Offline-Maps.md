The app can now work even when there’s no internet. When a user is online, the user can choose an area on the map and download it on the phone. Later, if the signal is lost or switched to Airplane Mode, the app shows an “Offline Mode” banner at the top and switches to a special map layer that reads the tiles that was saved on the device. The user can still pan around and zoom inside that saved rectangle and everything looks normal. If the user move outside the downloaded area or zoom in further than what the user saved, the map simply has no data there.

### UI/UX
In normal use, the user see the regular Google Map. A new “Download Area” button lets the user save what the user is looking at. Tapping it and giving the area a short name, and picking how detailed the user wants it be. The app downloads the map data in the background and saves a small record of what the user grabbed so it can take the user back to that spot later. When the device has no internet, the app shows a bright banner—“Offline Mode: Using downloaded maps & cached data”—so the user knows that the map is relying on what’s on the phone. The base map switches to Mapbox tiles because those support true offline packages.


### Routes During Offline Use
When the user picks a destination while online, the app draws a route and saves the line of that route. If the user later try the same start and end locations while offline, it can redraw that saved route even without an internet connection. If that exact route wasn’t used before, it won’t appear offline, but the app won’t crash or complain—it just won’t draw a line.

### Starting the Maps
Some devices do not provide a location quickly when the device is offline. So, if the app cannot get the user's position right away and they are offline, it opens the map centered on the middle of the user's most recently downloaded area so the user can still see and use the map immediately.

### Min Zoom and Max Zoom
The users can think of zoom levels as detail levels. A low number shows the whole country; a high number shows building-level detail. “Min Zoom” is the least detailed level the user is saving, and “Max Zoom” is the most detailed. Higher max zoom looks sharper when the user zoom in, but it takes more space on the phone because it downloads many more tiles. For city driving, saving roughly zoom 11 to 15 is a good balance; for walking around a neighborhood, 12 to 17 is great; for a long highway stretch, keep it lighter, like 9 to 14.

### Implementation
A simple internet checker that flips the app into “offline mode” when there’s no network has been added. The use of Mapbox’s offline support to package map tiles and style assets on the device. A tiny local database has been placed on the phone to remember which areas the user has downloaded, to store the places that user looked up before, and to store the lines of routes that user took. None of this requires the user to manage files or folders; it’s automatic.

### Importance of This Feature
Road trips, subway tunnels, spotty campus Wi-Fi, or traveling abroad—people lose signal all the time. With these changes, the app stays useful: the user still have a map, the user can still see familiar places that user looked up earlier, and the user might even get the saved route, all without relying on a live connection.



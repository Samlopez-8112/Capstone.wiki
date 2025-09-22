This feature adds offline maps support to the ByPassr app. The features includes:
- Select an area on the map.
- Download map tiles and Points of Interest (POIs).
- View saved maps offline, even without internet.
- Manage the saved maps.
- Toggle “Saved” mode to preview cached tiles and POIs.
= Filter POIs.

When a user downloads the maps, it actually saves:

1. Map tiles into local storage
2. POIs (hospitals, police, gas, mechanics) into JSON files

The area that can be saved is limited to a maximum of 50 miles from the location selected by the user. Users have the ability to rename, resize, and delete saved maps as needed. When the Saved Mode is enabled, the map transitions to an offline tile overlay, utilizing data from local storage. POI markers are loaded from JSON, and POI filter buttons, similar to those found in online maps, function offline. The POI categories remain consistent with the online mode, encompassing hospitals, police stations, gas stations, and mechanics. 
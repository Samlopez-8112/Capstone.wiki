***
***MAPBOX VERSION***
***
Our primary Mapbox plugin is mapbox_maps_flutter, version 2.9.0.

The basic integration of a MapBox map is done through mapbox_maps_flutter, rather than mapbox_gl.

***
***IMPORTANT TIPS***
***
The mapbox_maps_flutter package differs a fair bit from MapBox implementations for web development. 

Much of the documentation on the MapBox website does not apply one-to-one with the flutter variant.

As such, tools like ChatGPT struggle to pull relevant documentation, and reading flutter-specific documentation manually is vital. 

***
***ACCESS TOKENS***
***
The public mapbox access token is available to the developers through the pinned .env file in the discord.

Under the setup() method in main.dart, an example can be seen. 

The access token can be accessed in any dart file with the inclusion of

`import "package:flutter_dotenv/flutter_dotenv.dart";`
and the call
`dotenv.env["MAPBOX_ACCESS_TOKEN"]!`

inclusion of the `dotenv.load` method is not necessary for access after it was already accessed in main.

As of writing, all features use our public key.
A private key with the most commonly needed 'download:read' permission has been created and will be included in the .env when needed

***
***HOME PAGE***
***
Access of the map visuals is handled in home_page.dart

The build() method contains our page within a Scaffold, containing a stack. 
The beginning of the 'stack' under the widget build() accesses the map via initializing a MapWidget object. 
Following 'Position()' calls are used to place buttons and widgets within the page, they should be appropriately named and commented to assist in additions.

The _setupPositionTracking method handles the logic of following the user's location. 

If one wishes to adjust the current perspective of the user, look into `distanceFilter`, which determines the distance (in meters) a user can travel before the camera updates, and `zoom` levels. Zoom levels can handle decimal places, and values between 14 and 17 are reasonable for a top-down user experience.

Various MapBox options are accessed via the *mapboxMapController* variable.
See https://pub.dev/documentation/mapbox_maps_flutter/2.9.0/mapbox_maps_flutter/ for class methods available in the flutter variant of mapbox. 

***
**GEOLOCATOR**
***
For use with geolocator, importing of mapbox and geolocator require 'as __' identifiers because the two packages share some class names. 
For consistency, we import `mapbox_maps_flutter as mb` and `geolocator as gl`

As of writing, in our home page, geolocator is used to determine the user's current position, and adjust MapBox's 'Camera' location to the user.
Added a toggleable heat overlay to map_page.dart which visualized communuity safety ratings stored in the database. The google_maps_flutter_heatmap package isn't null-safe for Dart 3, the "heatmap" was instead made by semi-transparent circles. The circles are based on the radius of the user's pin and color based on safety rating green=5=safe and red=1=not safe.

Fields of this heat overlay consist of 
center.lat(number), 
center.lng(number), 
radiusMiles(0-2), 
raing(1-5), 
reasons(array<string>), 
personalExperienceDetail(string),
timestamp(server timestamp)

_showHeatMap is the function that turns the heat map on, showing circles and color.

Query of the circles are 
FirebaseFirestore.instance
  .collectionGroup('ratings')
  .where('center.lat', isGreaterThanOrEqualTo: south)
  .where('center.lat', isLessThanOrEqualTo: north)
  .orderBy('center.lat')
  .limit(1500)
  .snapshots()

Filters through ratings and orders it by the center.lat, then there is the intensity based on ((5-whatever rating) * timedecay) / 4 where timedecay = 0.5 * (ageDays/60) older reports fade, data from 3 years ago can change. 

onTap finds the nearest circle and based on the center point, pulls up the person's rating, reasons, how large is the circle, and timestamp. If two circles overlap, then it chooses the center closest to the person's tap. 

Firestore Security Rules 
Update rules to allow signed-in users to read other user's reasons and ratings under:
match /crowdRatings/{locationKey}/ratings/{userId}.

Toggle: mini FAB shows/hides heat layer; disabling cancels the Firestore stream and clears circles.
Live tracking: camera move/idle triggers a debounced refresh.
Details: tap inside a heat circle to view the rating’s reasons and notes.

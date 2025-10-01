## Technologies
- **Flutter**
- **Firebase** (Auth, Firestore)
- **Mapbox Maps SDK v2.9.0**
- **Geolocator** & **Permission Handler**
- **Speed Dial Button**

## Firebase Setup
- Firebase initialized in `main.dart` using `DefaultFirebaseOptions`.
- User authentication handled via `StreamBuilder`
- Firestore integrated to store pinned locations

## Mapbox Integration

- Access token loaded via .env using flutter_dotenv.
- MapWidget renders the map
- Live location puck enabled.

## Pinning Locations

Users can long-press on the map to drop a pin. On tap:

- Coordinates are captured from MapContentGestureContext
- Saved to Firestore under pinned_locations
- A confirmation SnackBar is shown

## Construction and Traffic-Aware Routing

The feature was initially intended to use manual data entry as a method of driving the functionality. A construction_zones collection was created in Firestore that stored fields such as location, radius, and active dates for work done on public roadways. This information was streamed from the app using ConstructionService to dynamically draw active construction zones as orange visual overlays on the map. Additionally, the application code included logic to alert the user if an interactive route had travel within an area with a manually entered construction zone.

To provide a more comprehensive and automated solution to the user navigation experience, the core navigation system was enhanced to be aware of current traffic conditions. The application now makes a direct call to the Google Directions API which provides routes optimized by Google for real-time traffic and directs users to detours as a result of construction, accidents or congestion. This new routing algorithm will require the Directions API to be enabled.
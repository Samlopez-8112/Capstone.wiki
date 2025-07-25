## Overview
- This feature allows users to search for and visualize nearby essential services on the map, such as:

1. Hospitals
2. Gas Stations
3. Police Stations
4. Mechanics

The feature fetches real-time data based on the user’s current location and displays interactive markers on the map, enabling users to:

- Identify nearby facilities
- View name, address, and distance
- Navigate directly to the selected location

## Technologies Used
- Flutter for UI framework
- Google Maps SDK for marker rendering
- Google Places API to fetch POI data
- Geolocator to get user’s current location
- Custom Enum PoiCategory for category selection
- Bottom Sheet UI for displaying sorted results

## Implementation Breakdown
1. Enum for POI Categories
- Defined in poi_category.dart, this enum standardizes all POI types with associated: Google API values, Marker icons, Display labels

2. Category Selector UI
- Implemented using flutter_speed_dial, a floating action button allows the user to choose a POI category (e.g., hospitals, gas stations).

3. Fetching POI Data
- POIs are fetched via the custom service NearbyPlacesService().fetchNearby(...), which queries the Google Places Nearby Search API.


4. Displaying Markers
- Each result is transformed into a Google Maps marker with relevant icon and info window.


5. Result List UI
- A bottom sheet (_showPOIListSheet) displays sorted POIs by distance. Each list item provides:

i. Name

ii. Address

iii. Distance

iv. A “Navigate” button (opens Google Maps)

## Notes
- Radius is user-controlled via a slider.
- Markers are cleared and updated per category.
- Error handling with SnackBar is used for failed API calls.
- Navigation uses the url_launcher plugin.

## Benefits
- Helps users find critical services quickly.
- Supports safe and smart travel decisions.
- Provides real-time, personalized location data.

When a user taps on a search result or a point-of-interest (POI) marker, the application uses the Google Places API to retrieve detailed information about that location. This enhances the map experience by providing rich contextual data and quick access to navigation. Furthermore, it helps users to contact places or visit their websites when they are in dangerous situations.

### Details Displayed 
1. Name
2. Address
3. Phone Number
4. Website URL (if the establishment has one)
5. Rating based on Google Maps Reviews
6. Coordinates

### Interaction

- Marker Tap: 

When the user taps a marker, the app fetches place details using the Place ID.
- Bottom Sheet Display: 

A modal bottom sheet presents the information with clear labels and spacing for readability.
- Navigation Button: 

The bottom sheet includes a “Navigate to this place” button that launches Google Maps in driving mode to provide turn-by-turn directions.
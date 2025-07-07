# Feature Overview: Navigation, Firebase & Pin Button

## Technologies
- **Flutter**
- **Firebase** (Auth, Firestore)
- **Mapbox Maps SDK v2.9.0**
- **Geolocator** & **Permission Handler**
- **Speed Dial Button**

---

## Firebase Setup
- Firebase initialized in `main.dart` using `DefaultFirebaseOptions`.
- User authentication handled via `StreamBuilder`
- Firestore integrated to store pinned locations

---

## Mapbox Integration

- Access token loaded via .env using flutter_dotenv.
- MapWidget renders the map
- Live location puck enabled.

---

## Pinning Locations

Users can long-press on the map to drop a pin. On tap:

- Coordinates are captured from MapContentGestureContext
- Saved to Firestore under pinned_locations
- A confirmation SnackBar is shown

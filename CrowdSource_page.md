A new page that lets a signed-in user pick one of their pinned map locations and submit a crowdsourced safety rating for an area around it. 

Fetches the current user's 'pinned_locations' (same logic as the recent locations page). This time it will show the recent 20 locations pinned. 

The user will then be able to choose a pinned location and goes to the rating form. 

The rating form consists of the location, a radius from 0.0 to 2.0 miles in 0.1-mile steps. Representing a neighborhood, a city block or two, and a certain area. A safety rating between 1-5 where higher is safer. Reasons, a mult-select list that can be extended and have a personal experience section where a user will give an answer. Then at the bottom, a save button which on pressed, saves the rating.

Collections and Documents
User Pins
Path: users / {uid} / pinned_locations / {pinId}
Purpose: Source list for Step 1.
Fields: latitude (number), longitude (number), timestamp (server timestamp).
Crowdsourced Ratings
Path: crowdRatings / {locationKey} / ratings / {uid}
Purpose: Stores one rating per user per area.
locationKey is a human‑readable composite key combining the center point and radius (e.g., latitude rounded to 5 decimals, longitude rounded to 5 decimals, and radius rounded to 2 decimals). Exact formatting is flexible; the main requirement is determinism so the same inputs resolve to the same key.

UX & Accessibility Notes
Keep all controls reachable with screen readers; provide labels and value announcements for sliders.
Make the rating scale visually explicit (e.g., 1 = unsafe, 5 = very safe) to reduce ambiguity.
For the personal note, state a clear purpose and privacy expectation (e.g., “Don’t include names or sensitive details”).
Provide immediate success and error feedback via snackbars or banners.
Support cancel/back navigation from Step 2 without losing the Step 1 selection history.
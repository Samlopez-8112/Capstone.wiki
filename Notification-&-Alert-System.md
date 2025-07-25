## Overview

The Notification and Alert System is designed to enhance user safety and awareness by providing real time notifications based on both user activity within the app and external events such as severe weather conditions. It leverages device location, background services, and cloud messaging to ensure that users are informed about relevant updates that may affect their navigation or surroundings.

## Features

- Instant alerts when users pin or save a location on the map.
- Severe weather alerts fetched based on the user's GPS location every 30 minutes.
- User toggle control to enable/disable weather or activity alerts.
- Foreground push notifications via Firebase Cloud Messaging.


## Technologies Used

- Firebase Cloud Messaging for push notifications for in-app events.
- flutter_local_notifications for local pop-up notifications on the device.
- background_fetch for triggers weather checks every 30 minutes.
- WeatherAPI.com for weather alert data based on current location.
- geolocator to determine user's real-time GPS location.
- Firestore to store alert logs for analytics/debugging.
- SharedPreferences to save user toggle preferences for alerts. 

## Implementation Breakdown

At the core of the system is the NotificationService, which manages initialization, foreground handling, and background fetch operations. WeatherService handles location-based alert retrieval from the external API. NotificationToggle is a UI component that allows users to manage alert preferences. The entire system is integrated into the main map screen, where actions like pinning a location trigger alerts. Firestore is used to capture metadata for each alert, including user ID, type, timestamp, and source of the alert.
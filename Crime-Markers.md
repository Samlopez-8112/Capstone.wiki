## Data source

As of sprint 4, all displayed data is handled through the crimeometer_service
Fixture logic exists for when API calls are unavailable.

## Models

### Crime_incident.dart
crime_incident.dart contains the class CrimeIncident, a class representation of the data we seek from Crimeometer API calls

### Crime_severity.dart
crime_severity.dart contains an enum CrimeSeverity, labeling crimes as 'Low' 'Medium' or 'High' severity. 

For the classifySeverity method, each offense fetched within an area is checked for strings such as 'assault' or 'theft'. A match will set the crime's severity to it's corresponding level.

## Assets

An marker asset exists for each category described in the `Crime Filter` documentation. They are as follows:
`violent, theft, drug, property, vehicle, other`.
Each marker is a single asset, with it's color hard-set with it's category, as filter categories align with severity categorizations.

I.e all theft crimes are "medium", all violent crimes are "high", and their corresponding colors are orange and red.

Be vigilant of `other` markers, as their asset is a green (low severity) marker with no logo. Severe crimes that have yet to be categorized may show as an 'other' marker, dismissing it's severity.


## Services

### crime_data_source
Contains logic for parsing Crimeometer outputs
For current logic, simply defines datatype CrimeDataSource, used to allow fixture data source access to real data source format

### crime_fixture_data_source.dart
contains class FixtureCrimeDataSource, which implements CrimeDataSource
fetches incidents that have occured within a certain timeframe and distance from JSON
parses JSON into CrimeIncident type for use in map_page logic

### Map Page Changes

`onMapLongPress` on a long press, now a user is presented with a Wrap of ListTiles, presented with the choice to 'Save location' or 'View Crime in Area'

Save location calls the existing _handleLongPressPin method to store coordinates.

View Crime calls `_loadCrimeAt`

`_loadCrimeAt` takes the fields center, radiusMeters, daysAgo, and runs a `fetchIncidents` request to the fixture crime data source.

for every incident, their severity is classified via classifySeverity, and a marker with the prefix "_crime" is placed on the map at the associated coordinate, with the associated severity color.

Whenever a set of crimes is to be displayed, all markers with the _crime prefix are removed.

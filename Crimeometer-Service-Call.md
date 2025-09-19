
## API Access

As of 9/19/2025 A real key through has been retrieved through Crimeometer
Successful API calls are now being made, for a limit of 150 monthly, to reset around the 9th of the month.
Previous code exists for dummy-data based features, lingering code should be trimmed and documented.
To make use of API, include CRIMEOMETER_API_KEY=keygivenindiscordprivately inside of your .env file for the project

A single page of 10 results counts as 1 API call, and is currently the default for most features.

## Test environment
A screen has been added, crimeAPItest.dart, which can be used to manually input values into an API call and view the result as a list

## Service logic
For now, the crimeometer service takes coordinates as input, and returns crime within a radius and timeframe of the given coordinates.

The `fetchCrimeData` method in crimeometer_service.dart currently descriptions, offense, and location. 

The timestamps `now` and `start` are converted to Iso8601 string format, `YYYY-MM-DDTHH:mm:ss.sssZ` to satisy Crimeometer's formatting requirements.

With these inputs, an API call, `uri` is built. 
The base url

`https://api.crimeometer.com/v1/incidents/raw-data`

is given parameters for coordinates, radius, and timeframe, and sent through an HTTP GET request.

## Making a call

The API can be called as such:

`final service = CrimeometerService();
 final data = await service.fetchCrimeData(
 latitude: xx.xxxx,
 longitude: xx.xxxx,
 distanceMiles: 0.0,
 daysAgo: 0.0
`

where `data` is the result of the API call





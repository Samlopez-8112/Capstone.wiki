## WIP
troubleshooting is still in progress for successful API calls ; the data from the trial key is particularly limited

## Trial usage

As of 7/24/25 Crimeometer has not sent over the full API key for embeddable crime map functionality.

Until this occurs, the public Crimeometer trial key `k3RAzKN1Ag14xTPlculT39RZb38LGgsG8n27ZycG` is used for feature testing.
Ensure that this key is in the env file, under `CRIMEOMETER_API_KEY`


10 API calls can be made each hour with the trial key, so be vigilant about bug testing features involving an API call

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





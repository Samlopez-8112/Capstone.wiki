## Source Documentation
   The foundation of this search bar was made possible with assistance from

`https://levelup.gitconnected.com/flutter-google-maps-autocomplete-searchbar-with-debouncing-f5a215ee7381`

   Customizations can and should be implemented into this search bar utility to suit our needs. 
## Using the Search Bar

The new search bar utility is comprised of 3 helper classes, and is accessed in the following way:

Within a map screen, import the following:

'../services/places_service.dart'
'../widgets/autocomplete_search_bar.dart'

and within the build() Widget, instantiate as such:

```

Positioned (
   //. . .
   child: AutoCompleteSearchBar(
    onSuggestionSelected: (LatLng coordinates) async{ 

```

Programs for search bar visuals, Google Places API call, search delay, and clickable options are handled within helper classes.

Code following the onSuggestionSelected line will run whenever a card is clicked. 
This is where logic regarding camera movement or suggestions popups should be handled.

For a longer usage example, see the AutoCompleteSearchBar call within screens/map_page.dart 

## Helper Classes

### Debouncer

under ../utils/debouncer.dart, is code for delaying autocomplete searches

Effectively, a timer is set when the user begins their input, and is reset for each seperate input, until the user is idle for a set amount of time. 

After which, our search bar widget will perform it's call to the Google Places API

This code reduces our API calls to the Google Places API, as without it, an autocomplete feature would make a call for every character input.

In debouncer.dart, a constructor exists for duration, `debounceDuration`
It's instantiation can be given an argument, a time to wait.
The timer is currently set at 350ms, for a decent blend of snappy response time and conservative API usage.

### Places service

under ../services/places_service.dart

API calls to Google Places are handled. We pull the API key from our .env file so be sure that the Google API key is in your .env 

The PlaceApiProvider class makes use of a session token, which should group requests together on Google Place's billing service, and reduce API costs.

Suggestions are stored within a Suggestion class, which contains placeId and place description. Additional information can be gathered from the Places API for future features.

_parseSuggestions takes top suggestions and places them in a list, where each object is a 'Suggestion' with the placeId and it's description. 

We need a separate function to grab the coordinates of a place, given it's id.
getPlaceCoordinatesFromId takes in a placeId and retrieves a JSON of the corodinates.

_parseCoordinates converts the JSON to a LatLng object, which is used in our map pages as 'coordinates'

### Autocomplete Search Bar Widget

All of these pieces come together under ../widgets/autocomplete_search_bar.dart

This file contains the actual interactable widget of the search bar.

Details for how to access and use it are at the top of this Wiki.

Visual edits such as the location, height, color, etc. can be made within the Widget build method of autocomplete_search_bar.dart under the `builder:` call

`_startSearchSession` is called when a card is pressed. It calls the PlaceApiProvider from places_service

`suggestionsBuilder` takes suggestions and makes a list of Suggestion objects.

`_lastOptions` creates the clickable List Tiles out of each suggestion object, and calls `getPlaceCoordinatesFromId` on the click of a card.










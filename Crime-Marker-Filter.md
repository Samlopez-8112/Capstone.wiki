## Usage

The output of the crime marker feature can occasionally display large amounts of small crimes, as recency is the highest priority

When viewing crimes, a user can click the filter icon in the top right of the screen, to adjust the timeframe and view crimes that fall within certain categories

## Crimeometer service

For more information on API output, the data we actually determine categories with, see Crimeometer API Call documentation.

Filters are based on the "offense" field of crimeometer output by matching text

## Category Mapping

Category mapping is handled in `crimefilter.dart` and follows a simple pattern.

The enum CrimeCategory is defined as:
CrimeCategory {violent, theft, vehicle, property, drug, other}

the addition of more categories in this enum should directly translate to another button on the filter tab

The mapping of certain offenses to certain categories is done through matching of keywords

An array containing keywords matching a crime category is defined. If a word within the array is also contained in the 'offense' field of a crime incident, the incident is labeled under that category.

This allows for incidents to fall under multiple categories as well, for example, vehicular theft falls under the categories of Vehicular and Theft.

These keywords may not cover all crime types, so be sure to view 'Other' crimes when filtering, and attempt to identify any crimes that are not yet categorized.

## Usage in map page

The methods that directly influence filters within map page are as follows:

`_applyFilters` intakes the list of crime incidents received from an API call, and cuts the list down. First, it cuts the list by timeframe, and from that list, _applyFilters seperates objects into incidents that have a category matching selected filters

If no filters are selected, `_applyFilters` will output the list without removing any incidents.

`_renderFilteredCrimes()` has replaced previous logic for displaying markers.
This method has been adjusted to display markers using the list provided by _applyFilters. 

`_showCrimeFilterSheet()` handles the button and visual logic of the filter selection sheet. In addition to buttons a counter method is included to display the amount of incidents held by a crime category before choosing to display said category.

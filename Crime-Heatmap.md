## Overview

The crime heatmap renders translucent concentric circles in a radius where crimes have occured.
Circles are of a low opacity, and increase in opacity as they fold atop one another.

Visual emulate Crowdsource Heatmap logic, with brighter reds representing a higher compression of crime within an area. 

## Opacity / Red Color Scheme

For clarity's sake, only medium and high rated crimes will produce a heatmap circle. High severity crimes create a circle of 0.32 alpha opacity, and Medium severity crimes produce a circle of 0.16 

Some tuning may be needed for accuracy, but currently 1 high severity crime counts for 2 medium severity crimes.

## Circles

For each crime incident we create a heatmap circle. These circles are made up of 5 concentric circle layers. After an initial 120meter circle, 4 layers of circles are formed below, each with a 20 meter radius and 20% decrease in opacity from the initial crime circle. 

This data uses the same `_lastRenderedCrimes` value as the Crime Marker logic, allowing the heatmap to easily work with filter logic.

## Bucketing

Any instance of "Bucketing" in the code owes credit to ChatGPT. 

This feature slightly reduces lag that occurs when two circles form directly on top one another, looks more visually appealing when this does occur. 




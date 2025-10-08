## Overview

The crime heatmap renders translucent concentric circles in a radius where crimes have occured.
Circles are of a low opacity, and increase in opacity as they fold atop one another.

Visual emulate Crowdsource Heatmap logic, with brighter reds representing a higher compression of crime within an area. 

## Opacity / Red Color Scheme

As of writing, all crime incidents form a circle of the same size; 160 meters.
Their opacity is based on their crime's severity readings (see Crime Marker logic) 

Opacity ratios are as follows:
Low Severity - 0.08
Medium Severity - 0.16
High Severity - 0.32

Some tuning may be needed for accuracy, but currently 1 high severity crime counts for 4 low severity crimes. Medium is 2. 

## Circles

For each crime incident we create a heatmap circle. These circles are made up of 5 concentric circle layers. After an initial 120meter circle, 4 layers of circles are formed below, each with a 20 meter radius and 20% decrease in opacity from the initial crime circle. 

This data uses the same `_lastRenderedCrimes` value as the Crime Marker logic, allowing the heatmap to easily work with filter logic.

## Bucketing

Any instance of "Bucketing" in the code owes credit to ChatGPT. 

This feature slightly reduces lag that occurs when two circles form directly on top one another, looks more visually appealing when this does occur. 




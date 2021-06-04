# Information/Background:
* Watch: [Python Private Fields/Methods](https://www.youtube.com/watch?v=ALZmCy2u0jQ)

# Variable Naming:
* underscores to separate each word:
* i.e. generate_frame_lock or current_frame

# Classes:
## Class Name:
* all words in name must have capitals
* i.e. ConeDetector or VideoSource

## Private Fields:
* Same convention as Variable Naming, expect as a f in front
* i.e. fminimum_hull_size or fhsv_processor

## Public Methods (or non class methods):
* Camel Case naming
* i.e. getDepthFrame() or getMaxValue()

## Private Methods:
* Same as for Public Methods, except add "__" infront, to indicate it's a private method
* i.e. __processImg() or 

# Other
## Line Length:
* Limit line length to 120 characters

## Formatting
* USE TABS **NOT** SPACES

## Method/Function/Constructor Parameters
* **NEVER** pass in a boolean, create a enum to accomplish this functionality
* The use on an enum will make reading the significantly easier, as another develop won't need to guess what True or False means


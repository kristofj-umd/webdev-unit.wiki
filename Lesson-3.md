## Intro
This third assignment focuses on interactivity. You will create popups and learn how to handle events as your user manipulates the map.  
Name your branch and pull request for this assignment `webdev3`.

## Resources
* [Leaflet documentation](https://leafletjs.com/reference-1.5.0.html)

## Task   
### 1. Work your way through steps 3 & 4 of the tutorial
You should have a working web map (similar to the [example](http://duspviz.mit.edu/sessions/leaflet/leaflet-intro/map4.html)) at the end of step 4.

***
Do these last tasks by starting where you left off with `webdev1.html`. Create a copy of `webdev1.html` and name it `webdev3.html`
### 2. Change map focus to Duluth
* Update the latitude and longitude that sets the map's center
* Update the map zoom as necessary

### 3. Change the basemap
* Visit http://leaflet-extras.github.io/leaflet-providers/preview/
* Have fun playing around with different basemaps that are available to use in Leaflet

### 4. Create spatial features to represent locations in Duluth
* Add 3 spatial features to the map (similar to what you did in the tutorial)
* Create popups for each of them
  * Make sure at least one of these popups is formatted using HTML

### 5. Display the latitude and longitude coordinates of the mouse cursor as it moves around the map
* This will involve creating an HTML element, styling it with CSS, and generating the content for it with JavaScript
* 🤓 : You will need to capture a map interaction event. Look through https://leafletjs.com/reference-1.5.0.html#map-event for which events will prove helpful here.
* Remember, Google is your friend; try searching for "leaflet show coordinates on mouse move"

#### Your final map might look something [like this](https://kristofj-umd.github.io/webdev-f19/assignments/webdev3.html)

## BONUS: 10pts EXTRA CREDIT
Capture another user interaction: when the user clicks the map, search for what is at that location.
* You could use the [Mapbox Geocoding API](https://docs.mapbox.com/api/search/#geocoding) to run a request to their reverse geocoder.
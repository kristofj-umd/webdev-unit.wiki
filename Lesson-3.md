## Intro
This third assignment focuses on interactivity. You will create popups and learn how to handle events as your user manipulates the map. 💭   

## Resources
* [Leaflet documentation](https://leafletjs.com/reference-1.7.1.html)
* [Leaflet popup](https://leafletjs.com/reference-1.7.1.html#popup)
* [Leaflet map events](https://leafletjs.com/reference-1.7.1.html#map-event)

## Task - Tutorial
### 1. Work your way through sections [6.7 - Adding popups](https://geobgu.xyz/web-mapping2/leaflet.html#adding-popups) and [6.9 - Introducing map events](https://geobgu.xyz/web-mapping2/leaflet.html#introducing-map-events) of the tutorial. 
[6.8 - Adding a description](https://geobgu.xyz/web-mapping2/leaflet.html#adding-a-description) is worth a look through, but is optional.

## Task - Assignment  
This assignment will pick up where you left off with the previous one. So, to get started, fork the sandbox of your last web map. Don't forget to rename it.

### 2. Add popups for the point, line, and polygon
* at least one of the popups needs to include some HTML

### 3. Add popups for each of the school markers
* the popup should display the school name, address, and website
* format this information nicely
* 🦴 🇺🇸 ! include a thumbnail photo of a couple of the schools in their popup


### 5. Display the latitude and longitude coordinates of the mouse cursor as it moves around the map
* This will involve creating an HTML element, styling it with CSS, and generating the content for it with JavaScript
* 🤓 : You will need to capture a map interaction event. Look through https://leafletjs.com/reference-1.5.0.html#map-event for which events will prove helpful here.
* Remember, Google is your friend; try searching for "leaflet show coordinates on mouse move"

#### Your final map might look something [like this](https://kristofj-umd.github.io/webdev-f19/assignments/webdev3.html)

## BONUS: 10pts EXTRA CREDIT
Capture another user interaction: when the user clicks the map, search for what is at that location.
* You could use the [Mapbox Geocoding API](https://docs.mapbox.com/api/search/#geocoding) to run a request to their reverse geocoder.
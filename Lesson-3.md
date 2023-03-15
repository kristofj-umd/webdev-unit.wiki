## Intro
This third assignment focuses on interactivity. You will create popups and learn how to handle events as your user manipulates the map. 💭   

## Resources
* [Leaflet documentation](https://leafletjs.com/reference-1.7.1.html)
* [Leaflet popup](https://leafletjs.com/reference-1.7.1.html#popup)
* [Leaflet map events](https://leafletjs.com/reference-1.7.1.html#map-event)

## Tutorial
### 1. Work your way through sections [6.7 - Adding popups](https://geobgu.xyz/web-mapping2/leaflet.html#adding-popups) and [6.9 - Introducing map events](https://geobgu.xyz/web-mapping2/leaflet.html#introducing-map-events) of the tutorial. 
[6.8 - Adding a description](https://geobgu.xyz/web-mapping2/leaflet.html#adding-a-description) is worth a look through, but is optional.

## Task  
This assignment will pick up where you left off with the previous one. So, to get started, fork the Repl of your last web map. Don't forget to rename it.

### 2. Add popups for each of the school markers
* the popup should display the school name, address, and website
* format this information nicely
* 🦴 🇺🇸 ! include a thumbnail photo 🖼️ of a couple of the schools in their popup

### 3. Customize the icons for the schools
* search around the internet to find an icon you can download
  - [flaticons.com](flaticons.com), [pngtree.com](pngtree.com), or [freeicons.io](freeicons.io) might be good places to start
  - be sure to pay attention to details regarding licensing. You may be provided with some text or HTML that you should add to your map.
* create a new custom school icon using Leaflet
  - [This tutorial](https://leafletjs.com/examples/custom-icons/) may be a helpful reference
* use this new icon when rendering your Leaflet markers
* 🦴 🇺🇸 ! use a separate icon for elementary, middle, and high schools

### 4. Display the latitude and longitude coordinates of the mouse cursor as it moves around the map
* This is similar to what you did in [section 6.9 of the tutorial](https://geobgu.xyz/web-mapping2/leaflet.html#introducing-map-events). But rather than listening for the `click` event, you'll listen for the `mousemove` event.
* This will involve creating an HTML element, styling it with CSS, and generating the content for it with JavaScript
* Remember, Google is your friend; try searching for "leaflet show coordinates on mouse move"

### 5. Finishing up
* remove the point, line, and polygon you added in `Lesson 2`
* Update your description in your nav panel/header to better fit this map. Add something informing the user that they can click on each of the schools to find additional information.

#### Your final map might look something like this: ![](https://github.com/kristofj-umd/webdev-unit/blob/master/webdev3.png)

## BONUS: 10pts EXTRA CREDIT
Capture another user interaction: when the user clicks the map, search for what is at that location.
* You could use the [Mapbox Geocoding API](https://docs.mapbox.com/api/search/#geocoding) to run a request to their reverse geocoder.
## Intro
This fourth assignment introduces GeoJSON, the spatial data format of the web.  
Name your branch and pull request for this assignment `webdev4`.

## Resources
* [Leaflet documentation](https://leafletjs.com/reference-1.5.0.html)
* [GeoJSON specification](https://geojson.org)
* [GeoJSON data viewer](http://geojson.io)
* [GeoJSON data portal](http://geojson.xyz)

## Task   
### 1. Work your way through step 5 of the tutorial
You should have a working web map (similar to the [example](http://duspviz.mit.edu/sessions/leaflet/leaflet-intro/map5.html)) at the end of step 5.

***
Do these last tasks by starting where you left off with `webdev1.html`. Create a copy of `webdev1.html` and name it `webdev4.html`
### 2. Change map focus to Duluth
* Update the latitude and longitude that sets the map's center
* Update the map zoom as necessary

### 3. Load jQuery into web page
- Just like in the tutorial, we need an additional JavaScript library--[jQuery](https://jquery.com)--to help us here

### 4. Update existing code to fit your needs
* As mentioned before, much of web development (and programming in general) operates on the premise of finding existing code that does _most_ of what you need, copying it to your codebase, and then updating as you see fit.
- 3.2 To help you learn by way of example, copy-paste the JavaScript [code snippet here](https://github.com/gis4533-fall2019/webdev-unit/blob/master/precincts-geojson.js) into your `index.html` file
  - make sure you get this initial code up and running in Brackets before moving on
  - read through the code and the comments so you have an idea of how it is functioning
### 3. Symbolize Duluth Republican-Democratic voting results using diverging color scheme
* Remove the existing symbolization and create a diverging symbology based the democrat or republic vote as a percent of the total vote.
* Use Colorbrewer's 5-class Red-Blue colors for this
* http://colorbrewer2.org/#type=diverging&scheme=RdBu&n=5


### 3. Change the basemap
* Visit http://leaflet-extras.github.io/leaflet-providers/preview/
* Have fun playing around with different basemaps that are available to use in Leaflet
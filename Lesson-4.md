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
**Download the GeoJSON file you need for these tasks [here](https://github.com/gis4533-fall2019/webdev-unit/blob/master/duluth_precincts_WGS84.geojson)**

### 2. Change map focus to Duluth
* Update the latitude and longitude that sets the map's center
* Update the map zoom as necessary

### 3. Load jQuery into web page
- Just like in the tutorial, we need an additional JavaScript library--[jQuery](https://cdnjs.com/libraries/jquery/)--to help us here
    - 🤓 : hover over the top option and click `copy script tag`

### 4. Update existing code to fit your needs
* As mentioned before, much of web development ([and programming in general](https://pics.me.me/codeit-google-until-youfinda-stackoverflow-answerwith-code-to-copy-paste-34126823.png)) operates on the premise of finding existing code that does _most_ of what you need, copying it to your codebase, and then updating as you see fit.
* So, to help you learn by way of example, copy-paste the JavaScript [code snippet here](https://github.com/gis4533-fall2019/webdev-unit/blob/master/precincts-geojson.js) into your `webdev4.html` file
  - make sure you get this initial code up and running in Brackets before moving on
    - 🤓 : you will likely need to change the path to the GeoJSON file, unless your folder structure matches mine
  - read through the code and the comments so you have an idea of how it is functioning

### 5. Symbolize Duluth Republican-Democratic voting results using diverging color scheme
* Remove the existing symbolization and create a diverging symbology based the democrat or republic vote as a percent of the total vote.
* Use Colorbrewer's 5-class Red-Blue colors for this
* http://colorbrewer2.org/#type=diverging&scheme=RdBu&n=5

### 6. Update basemap and extent
* In case it wasn't already obvious, you've created a thematic map. That means you might need to update your basemap to something more plain and subdued (think _figure-ground_).
* Also update some of the other aspects of your map, such as the map extent (so you can see all of the precincts), your map title, etc.

#### Your final map might look something [like this](https://kristofj-umd.github.io/webdev-f19/assignments/webdev4.html)

## BONUS - 5pts EXTRA CREDIT
Add a legend for your precincts symbology
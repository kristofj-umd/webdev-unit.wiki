## Intro
This second assignment will get you working with the old familiar spatial data (ie. points, lines, and polygons) in a web mapping context.  📍 📌  You will also add data imported from a CSV spreadsheet to your map. 📋 

## Resources
* [Leaflet documentation](https://leafletjs.com/reference-1.7.1.html)
* [CSV - wikipedia](https://en.wikipedia.org/wiki/Comma-separated_values)

## Task - Tutorial   
### 1. Work your way through section 6.6 of the tutorial, [Adding vector layers](https://geobgu.xyz/web-mapping2/leaflet.html#adding-vector-layers).

## Task - Assignment  
This assignment will pick up where you left off with the previous one. So, to get started, fork the sandbox of your last web map.

### 2. Add your own point, line, and polygon to the map.
* It's up to you what these shapes represent. If you need ideas, look at the basemap for reference and trace a road or a building or a park. Or draw your route to school. These could be made up or real spatial features. 
* You can use a site like [latlong.net](https://www.latlong.net/) or [geojson.io](http://geojson.io) to help you get the right coordinates for your shapes. Just remember 🤓: Leaflet orders their coordinates, `lng-lat`, rather than `lat-lng`.

### 3. Load spreadsheet (CSV) data as Leaflet markers
* [Download `duluth_schools.csv` data here](https://raw.githubusercontent.com/kristofj-umd/webdev-unit/master/duluth_schools.csv) by right-clicking on the page > selecting `Save as...` > Comma Separated Values (CSV) file
  - Be sure to add  this file to your sandbox so your map can use it.
  - This is data that I downloaded from the [MN Geocommons](https://gisdata.mn.gov/dataset/struc-school-program-locs) and re-formatted to include a limited number of columns and only public schools in Duluth. The source for this data is the "Minnesota Department of Education".
* Try Googling "Leaflet csv" for a number of options
* One of the most basic of these is leaflet-omnivore (which handles much more than just CSV files)
* You can also add the CSV data on your own and then use a library like [papaparse](https://www.papaparse.com/) to put it into a format that can be used to create markers.

### 4. Finishing up
* Update your description in your nav panel/header to better fit this map; something like "Public schools in Duluth, MN"
* Update your map's attribution to include a citation for the school data

#### Your final map might look something like this:
![](https://github.com/kristofj-umd/webdev-unit/blob/master/webdev2.png)
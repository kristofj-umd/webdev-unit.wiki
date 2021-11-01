## Intro
This fourth assignment introduces GeoJSON, the spatial data format of the web.  

## Resources
* [Leaflet documentation](https://leafletjs.com/reference-1.7.1.html)
* [GeoJSON specification](https://geojson.org)
* [GeoJSON data viewer](http://geojson.io)
* [GeoJSON data portal](http://geojson.xyz)

## Tutorial   
### 1. Read through [Chapter 7: GeoJSON](https://web-mapping.surge.sh/geojson-1.html) in the tutorial.
Take your time as you go; there is a lot of good information packed into this reading.
* Follow along with [section 7.5: Adding GeoJSON to Leaflet map](https://web-mapping.surge.sh/geojson-1.html#adding-geojson-to-leaflet-map) to learn how to add GeoJSON to your map.
* [optional] [section 7.6](https://web-mapping.surge.sh/geojson-1.html#geojson-viewer) If you complete a working GeoJSON viewer, include the link to your codesandbox for it, and you'll get 5 points of extra credit
* Learn about asynchronous nature of JavaScript in [section 7.7](https://web-mapping.surge.sh/geojson-1.html#ajax)
* You can skip the remaining sections

### 2. Read through [Chapter 8: Symbology and Interactivity](https://web-mapping.surge.sh/symbology-and-interactivity.html) in the tutorial.
Read all the way through section 8.5. It is more hands-on and less conceptual, and will be helpful in completing the tasks below.
Sections 8.6 and 8.7 introduce some very interesting and powerful concepts but they are optional. 

## Task
This assignment will pick up where you left off with the previous one. So, to get started, fork the sandbox of your last web map. Don't forget to rename it.

### 3. Download and simplify School Attendance Area Boundaries
Similar to the school locations, I downloaded this data from the [MnGeoCommons](https://gisdata.mn.gov/dataset/bdry-school-attendance-areas). The source is the same ("Minnesota Department of Education"). The data has been filtered to the Duluth Public School District and re-projected to WGS 84 (EPSG:4326) to make it compatible with our Leaflet map.
* Download [the data](https://github.com/kristofj-umd/webdev-unit/raw/master/duluth_school_attendance_areas.zip)
* Load the zipped shapefile into [mapshaper](https://mapshaper.org/)
* Simplify the geometry. Play around with the simplification settings until you find one you like.
* Export the data as a GeoJSON
  * Further simplify the data by specifying a coordinate precision in the export options by typing in `precision=0.001`

### 4. Add GeoJSON of Attendance Areas to map
- Use [section 7.5: Adding GeoJSON to Leaflet map](https://web-mapping.surge.sh/geojson-1.html#adding-geojson-to-leaflet-map) tutorial and [the example provided by Leaflet](https://leafletjs.com/examples/geojson/) if you need help.
  - 🤓 : remember to cite your sources!

### 5. Update GeoJSON Styling
Create a `style` function to customize the styling for your Attendance Areas.
* To help distinguish the areas from one another consider using a random color generator. Lots of options are [listed here](https://stackoverflow.com/questions/1484506/random-color-generator)

### 6. Add Popups to GeoJSON
Add functionality so that when the user clicks on an attendance area, the schools for that area are listed in the popup.

### 7. Finishing Up
* Remove the map coordinates display
* In case it wasn't already obvious, you've created a thematic map. That means you might need to update your basemap to something more plain and subdued (think _figure-ground_).
* Also update some of the other aspects of your map, such as the map extent (so you can see all but the large northern attendance areas), your map title, etc.

#### Your final map might look something like this:
![](https://github.com/kristofj-umd/webdev-unit/blob/master/webdev4.png)

## BONUS - 10pts EXTRA CREDIT 
Integrate the `schools` and `attendance area` datasets by incorporating an interaction between them.  
Here are two possible ideas:
#### Clicking on a school displays the attendance area for that school
![](https://github.com/kristofj-umd/webdev-unit/blob/master/webdev4-bonus-schools.gif)
#### Clicking on an attendance area displays the schools for that area
![](https://github.com/kristofj-umd/webdev-unit/blob/master/webdev4-bonus-areas.gif)
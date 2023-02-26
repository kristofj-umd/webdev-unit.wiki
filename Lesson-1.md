## Intro
This first assignment will get you set up with a web page and your first map! 🗺 🙌  

## Resources
* [Web Dev Workflow](https://docs.google.com/document/d/1biN32LAFqw91E21Daa0YyvL7IR7R36uWMwCeAulpqhQ)
* [Leaflet documentation](https://leafletjs.com/reference-1.7.1.html)
* [Leaflet tutorial](https://geobgu.xyz/web-mapping2/leaflet.html#leaflet)

__*All credit for the tutorials used in this unit goes to Dorman, Michael. “Introduction to Web Mapping.” Michael Dorman, https://geobgu.xyz/web-mapping2/.*__

## Task - Tutorial
### 1.  Read through the first portion of chapter 6 (6.1 - 6.4) in the [Leaflet tutorial](https://geobgu.xyz/web-mapping2/leaflet.html#leaflet).  
There is a lot of good content and links to additional resources in there.  

### 2. Work your way through [section 6.5 Creating a basic web map](https://geobgu.xyz/web-mapping2/leaflet.html#creating-a-basic-web-map) of the tutorial
You should have a working web map (similar to the [example](https://geobgu.xyz/web-mapping2/examples/example-06-02.html)).

***
## Task - Assignment

### 3. Create your own leaflet map
* Create a new [Repl](https://replit.com), starting from the [HTML, CSS, JS template](https://replit.com/@replit/HTML-CSS-JS?v=1)
* Visit https://leafletjs.com/download.html to get the latest version of leaflet🍃 and add it to your `HTML` file.
  - You are welcome to use either a [hosted](https://unpkg.com/browse/leaflet@1.9.3/dist/) or local version
* Similar to the tutorial, create a basic leaflet map that:
  - has a basemap (`L.tileLayer`)
    * 🦴 🇺🇸 ! Check out the basemap options at [Leaflet-providers](http://leaflet-extras.github.io/leaflet-providers/preview/). Find one you like and use it in your map.
  - is centered on Duluth with an appropriate zoom level 👀 
  - is full-screen (or at least takes up an appropriate amount of space on the page).


### 4. Add info panel or header (`<nav>`) to the page
There are lots of options for going about this, such as a [header](https://kristofj-umd.github.io/webdev-f19/assignments/webdev1.html), [floating panel](https://kristofj-umd.github.io/webdev-f19/assignments/webdev1-floatingpanel.html), or [side panel](https://kristofj-umd.github.io/webdev-f19/assignments/webdev1-sidepanel.html)  
Style this item however you like but make sure to include at least the following items:  
* Map title  
* Course information (course name, your name, etc.)  
* A description of the map:
  - Use the text "I built this with Leaflet"
  - Link this text to the Leaflet homepage (https://leafletjs.com)
  - Or, even better, add the [Leaflet logo](https://leafletjs.com/docs/images/logo.png) as a link


#### Your final map might look something like this:
![](https://github.com/kristofj-umd/webdev-unit/blob/master/webdev1.png)


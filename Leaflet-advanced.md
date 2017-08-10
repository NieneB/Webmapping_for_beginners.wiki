# Adding a custom marker

### Creating a custom icon

Instead of a simple circleMarker we can define our own markers! 
Leaflet has a `L.icon()` function for this.

:arrow_forward: Download the [big_foot_orange.png](https://raw.githubusercontent.com/NieneB/Webmapping_for_beginners/gh-pages/workshop/big_foot_orange.png) file and place it in `yourDirectory` next to the index.html file.

:arrow_forward: Replace the previous code for the marker and GeoJSON layer with the following code: 

```js
var bigfootIcon = L.icon({
  iconUrl: 'big_foot_orange.png',
  iconSize:     [15, 25], // size of the icon
});

//create the geojson layer
var geojson = L.geoJson(null,{
  pointToLayer: function (geoJsonPoint, latlng) {
  return L.marker(latlng, {icon: bigfootIcon});
  }
  }).addTo(map);
```

First we define an icon with `L.icon()`. We have given the object a couple of options. Many options are available, but we just need two for now. The URL is the path to the image file, in this case the big_foot_orange.png file.  It is in the same directory as the HTML page.

See the [marker docs](http://leafletjs.com/reference-1.1.0.html#marker) and the [icon docs](http://leafletjs.com/reference-1.1.0.html#icon) for all the possibilities!

Then the GeoJSON layer gets an L.marker instead of a L.circleMarker and the icon is passed in this.

:arrow_forward: Find yourself another nice marker to pass to your map. It can be a .png file but also .gif files are possible! 

# Event pop up Interactivity

Dealing with events

Every time something happens in Leaflet, e.g. user clicks on a marker or map zoom changes, the corresponding object sends an event which you can subscribe to with a function. It allows you to react to user interaction:

```js
function onMapClick(e) {
  alert("You clicked the map at " + e.latlng);
}

map.on('click', onMapClick);
```

Each object has its own set of events — see documentation for details. The first argument of the listener function is an event object — it contains useful information about the event that happened. For example, map click event object (e in the example above) has latlng property which is a location at which the click occured.

Let’s improve our example by using a popup instead of an alert:

```js

var popup = L.popup();

function onMapClick(e) {
  popup
    .setLatLng(e.latlng)
    .setContent("You clicked the map at " + e.latlng.toString())
    .openOn(map);
}

map.on('click', onMapClick);
```
Try clicking on the map and you will see the coordinates in a popup.

# Multiple layers!

```js
var backgroundMap = L.tileLayer('http://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}.png', {
subdomains: 'abcd',
attribution: '<a href="http://openstreetmap.org">OpenStreetMap</a>contributors, <a href="http://creativecommons.org/licenses/by-sa/2.0/">CC-BY-SA</a>',
maxZoom: 19
});


var secondLayer = L.tileLayer(' http://{s}.tile.stamen.com/toner/{z}/{x}/{y}.png', {
subdomains: 'abcd',
maxZoom: 19
});


var layers = {
"basic" : backgroundMap,
"extra" : secondLayer
}

backgroundMap.addTo(map);

// map.layers = [backgroundMap, secondLayer]

L.control.layers(layers).addTo(map);
```

## Using JQuery to load GeoJSON

An alternative way to add your .geojson data to your page is using JQuery. Using jquery.getJSON follows the exact same pattern (asynchronous request with a callback function) and it is not fundamentally different then the XMLHttp request, it's just a convenience wrapper. There are tons of other libraries that provide such a helper function, jquery is just one (e.g. D3 provides one too). 

:arrow_forward: In the head add the JQuery library 

```html
<script src="http://code.jquery.com/jquery-2.1.0.min.js"></script>
```

:arrow_forward: Instead of the XMLHttp request we can use JQuery to request the JSON and immediately pass the data to our already created GeoJSON layer!

```js
$.getJSON("./All_BFRO_Reports_points.geojson", function(data) {
  geojson.addData(data);
});

```
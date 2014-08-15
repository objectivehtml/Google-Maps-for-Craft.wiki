# Template Tags

### Table of Content

It's important to realize that the majority of the these tags are merely generating JavaScript and adding it to the DOM. If additional customization is required that is outside the scope of these tags, you can always interact with your maps directly using JavaScript.

1. [Center](#center)
2. [Data](#data)
3. [Geocode](#geocode)
4. Map
5. Map Data Model
6. Marker
7. Polygon
8. Static Map
9. Zoom

## Center

`craft.googleMaps.center` allows you to center a map with a template tag after it has been initialized. The tag is polymorphic in that is allows you to pass a coordinate or an address string. If an address string is passed, the string is geocoded and the first returned result will be used to center the map.

`craft.googleMaps.center('yourMapId', 40, -86)`

`craft.googleMaps.center('yourMapId', 40, -86)`
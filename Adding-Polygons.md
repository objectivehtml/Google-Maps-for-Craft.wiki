### Overview

If you need to add a polygon to template without using the field type you should use the `craft.googleMaps.polygon()` method. The first argument must be a map id, the second is the polygon coordinates, and the third argument is an object of parameters. All the default parameters are supported by the [Google Maps API](https://developers.google.com/maps/documentation/javascript/reference#PolygonOptions).

### Example

	{% set options = {
		id: 'map', 
		width: '400px', 
		height: '300px',
		center: 'The Florida Keys',
		options: {
			disableDoubleClickZoom: true,
			maxZoom: 10
		}
	} %}

	{{ craft.googleMaps.map(options) }}

	{% set points = [
		[0, 0],
		[0, 10],
		[10, 10],
		[10, 0]
	] %}

	{{ craft.googleMaps.polygon('map', points, {strokeColor: 'red'}) }}
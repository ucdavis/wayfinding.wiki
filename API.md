## initialize

Call with:

    $('#myMaps').wayfinding();

The initialize call needs an object with at least `'maps'`, `'defaultMap'`, and `startpoint` set in order to be useful.

### maps

an array of objects with `path` and `id`

    'maps': [
      {'path': 'demo_map_1.svg', 'id': 'floor1'},
      {'path': 'demo_map_2.svg', 'id': 'floor2'}
    ],

### path

If not supplied with default to:

    'path': {
      color: 'red',
      radius: 10,
      speed: 8,
      width: 3
    },

### startpoint

either a string or a function that will return the identifier of the point to start the routing from

### endpoint

either a string or a function that will return the identifier of the destination

### accessibleRoute

a Boolean that defaults to false; which will allow the route returned to take stairs

### defaultMap

a function to return the id of the map that should be displayed by default

### loadMessage

The string to display in the target div while waiting for the maps to load.

### dataStoreCache

Sets the behavior for the use of dataStores.

- Defaults to null, which does not use datastores.
- An object if the datastore is being passed in.
- A string representing the base path from which datastores will be loaded.

### showLocation

Boolean. If set to true map pins will be shown for the startpoint and endpoint.

### LocationIndicator

Styling for the map pins if displayed:

```
{
	fill: 'red',
	height: 40
}
```

### zoomToRoute

Boolean that causes the map to be zoomed in to show just the region of travel.

### zoomPadding

integer

## routeTo

the function that will find the shortest route and display it

    $('#myMaps').wayfinding('routeTo', 'destinationId');

## animatePath

If there is an existing solution it will redraw the solution.

## startpoint

    $('#myMaps').wayfinding('startpoint', 'startingId');

## currentMap

    $('#myMaps').wayfinding('currentMap', 'targetMapId');

## accessibleRoute

to change to using accessible routes and avoiding stairs

    $('#myMaps').wayfinding('accessibleRoute', true);

## path

## getDataStore

will return a representation of the parsed collection of all loaded maps

    $('#myMaps').wayfinding('getDataStore');

## destroy
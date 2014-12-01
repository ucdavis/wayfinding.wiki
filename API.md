## initialize

Call with:

    $('#myMaps').wayfinding();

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

a function that will return the identifier of the point to start the routing from

### endpoint

### accessibleRoute

a boolean that defaults to false; which will allow the route returned to take stairs

### defaultMap

a function to return the id of the map that should be displayed by default

### dataStoreCache

### showLocation

### LocationIndicator

### wayFound

### zoomToRoute

### zoomPadding

### mapEvents

## routeTo

the function that will find the shortest route and display it

    $('#myMaps').wayfinding('routeTo', 'destinationId');

## animatePath

## startpoint

    $('#myMaps').wayfinding('startpoint', 'startingId');

## currentMap

    $('#myMaps').wayfinding('currentMap', 'targetMapId');

## accessibleRoute

to change to using accessible routes and avoiding stairs

    $('#myMaps').wayfinding('accessibleRoute', true);

## path

## checkMap

will return a report to the console showing detected errors in the map.

    $('#myMaps').wayfinding('checkMap');

## getDataStore

will return a representation of the parsed collection of all loaded maps

    $('#myMaps').wayfinding('getDataStore');

## getRoutes

when there is an active route this will return an object representing the route

    $('#myMaps').wayfinding('getRoutes');

If there is no route:

    {
      distance: Infinity
      endpoint: false
      solution: empty array
      startpoint: string
    }

If there is a route:

    {
      distance: unitless distance corresponding to SVG path distance
      endpoint: string
      solution: array of objects {floor, segment, type}
      startpoint: string
    }

## destroy
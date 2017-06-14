## First it is good to understand the basics of the [google maps api](https://developers.google.com/maps/documentation/javascript/tutorial#asynch). 
You'll need to get a API key. You can [dynamically load the key with javascript.](http://stackoverflow.com/questions/31342359/dynamically-set-googleapi-key)

## [Angular Google Maps](http://angular-ui.github.io/angular-google-maps/#!/) 
- The [quick start](http://angular-ui.github.io/angular-google-maps/#!/quickstart)
- Any tips for install...

## Markers
The angular google maps [documentation](https://angular-ui.github.io/angular-google-maps/#!/api/markers) for adding markers
has a nice example. The google api also has an [example](https://developers.google.com/maps/documentation/javascript/importing_data)

If you want to include options, then make an object and add it to the scope and then refer to it
in the markers tag:
```javascript
$scope.markerOptions = {draggable: true};
```
```html
<ui-gmap-markers models="randomMarkers" coords="'self'" icon="'icon'" options="markerOptions">
    </ui-gmap-markers>
```

## Streetview
This can be useful for adding information about the properties. Google maps has a [streetViewPanorama object](https://developers.google.com/maps/documentation/javascript/reference#StreetViewPanorama) that we could use. Here is 
a stack-exchange [post](http://stackoverflow.com/questions/3198415/using-google-street-view-with-a-marker-how-do-i-point-the-pov-at-a-marker) with a working example.

To get the location of the marker you can make http request: https://developers.google.com/maps/documentation/streetview/metadata
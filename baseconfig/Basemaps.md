### [Back to Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to Base Configuration page](https://github.com/CityOfPhiladelphia/mapboard/wiki/Base-Configuration)

### Basemaps

Your basemaps object includes objects for each map that you want to include.

Basemaps must be ArcGIS MapServers, hosted in ArcGIS Online (AGO) or a local instance of ArcGIS Server.

### Parameters
#### url: the URL for the MapServer
#### type: there are 3

* url: the URL for the MapServer
* type: there are 3
  * test
  * test2


Example:

      basemaps: {
        pwd: {
          url: '//tiles.arcgis.com/tiles/fLeGjb7u4uXqeF9q/arcgis/rest/services/CityBasemap/MapServer',
          tiledLayers: [
            'cityBasemapLabels'
          ],
          type: 'featuremap'
        },
        imagery2017: {
          url: '//tiles.arcgis.com/tiles/fLeGjb7u4uXqeF9q/arcgis/rest/services/CityImagery_2017_3in/MapServer',
          label: '2017',
          tiledLayers: [
            'imageryBasemapLabels',
            'parcels'
          ],
          type: 'imagery',
          year: 2017,
          attribution: 'Imagery 2017'
        } ...

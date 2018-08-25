### [Back to Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to Base Configuration page](https://github.com/CityOfPhiladelphia/mapboard/wiki/Base-Configuration)

### Basemaps

Your basemaps object includes objects for each map that you want to include.

Basemaps must be ArcGIS MapServers, hosted in ArcGIS Online (AGO) or a local instance of ArcGIS Server.

#### Parameters
* url: the URL for the MapServer
* type: there are 3 types
  * featuremap - a typical drawn basemap
  * imagery - an image
  * historic - a historic map
featuremaps correspond to different topics, and come on as their corresponding topics are activated
imagery and historic maps are incorporated automatically into the BasemapSelectControl

![](https://s3.amazonaws.com/mapboard-images/MapPanel/BasemapSelectControl.JPG)
![](https://s3.amazonaws.com/mapboard-images/MapPanel/BasemapSelectControl_02.JPG)

* tiledLayers:
* label:
* year:
* attribution:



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

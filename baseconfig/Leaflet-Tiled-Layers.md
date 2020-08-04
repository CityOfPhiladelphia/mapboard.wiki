### [Back To Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to Base Configuration page](https://github.com/CityOfPhiladelphia/mapboard/wiki/Base-Configuration)

### Leaflet Tiled Layers

Example:

      tiledLayers: {
        cityBasemapLabels: {
          url: '//tiles.arcgis.com/tiles/fLeGjb7u4uXqeF9q/arcgis/rest/services/CityBasemap_Labels/MapServer',
          zIndex: '3',
        },
        imageryBasemapLabels: {
          url: '//tiles.arcgis.com/tiles/fLeGjb7u4uXqeF9q/arcgis/rest/services/CityImagery_Labels/MapServer',
          zIndex: '3',
          attribution: 'overwrite',
        } ...

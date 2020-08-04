### [Back to Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to Base Configuration page](https://github.com/CityOfPhiladelphia/mapboard/wiki/Base-Configuration)

### Mapbox Sources and layers

If using a mapbox map, you add sources, which include both source and layer objects.

Example:

      basemapSources: {
        pwd: {
          source: {
            tiles: [
              'https://tiles.arcgis.com/tiles/fLeGjb7u4uXqeF9q/arcgis/rest/services/CityBasemap/MapServer/tile/{z}/{y}/{x}',
            ],
            type: 'raster',
            tileSize: 256,
          },
          layer: {
            id: 'pwd',
            type: 'raster',
          },
        }...

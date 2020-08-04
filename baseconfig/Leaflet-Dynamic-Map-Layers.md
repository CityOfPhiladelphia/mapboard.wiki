### [Back To Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to Base Configuration page](https://github.com/CityOfPhiladelphia/mapboard/wiki/Base-Configuration)

### Leaflet Dynamic Map Layers

Example:

      dynamicMapLayers: {
        zoning: {
          url: '//gis.phila.gov/arcgis/rest/services/PhilaGov/ZoningMap/MapServer',
          opacity: 1.0
        },
        regmaps: {
          url: '//gis.phila.gov/arcgis/rest/services/DOR_ParcelExplorer/rtt_basemap/MapServer/',
          opacity: 0.5
        } ...

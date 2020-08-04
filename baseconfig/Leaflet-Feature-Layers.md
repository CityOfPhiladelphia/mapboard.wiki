### [Back To Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to Base Configuration page](https://github.com/CityOfPhiladelphia/mapboard/wiki/Base-Configuration)

### Leaflet Feature Layers

Example:

      featureLayers: {
        pwdParcels: {
          url: '//gis.phila.gov/arcgis/rest/services/Water/pv_data_geodb2/MapServer/0',
        },
        vacantLand: {
          url: '//services.arcgis.com/fLeGjb7u4uXqeF9q/arcgis/rest/services/Vacant_Indicators_Land/FeatureServer/0',
          color: 'orange',
          fillColor: 'orange',
          fillOpacity: 0.5,
          weight: 1,
          minZoom: 16
        },

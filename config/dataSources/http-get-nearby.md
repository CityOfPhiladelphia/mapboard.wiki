### [Back to Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to main.js page](https://github.com/CityOfPhiladelphia/mapboard/wiki/main.js)
### [Back to dataSources page](https://github.com/CityOfPhiladelphia/mapboard/wiki/dataSources)

## http-get-nearby dataSources

'http-get-nearby' is for querying spatial data that is not stored in an ESRI product like ArcGIS Online or ArcGIS Server.  It works with Carto.

It finds the features of the dataset you are querying which are within a distance of the geocoded address.  If you do not put in a "distances" option, it uses 250 feet.

Example:

    dataSources: {
      id: 'crimeIncidents',
      type: 'http-get-nearby',
      url: 'https://phl.carto.com/api/v2/sql',
      options: {
        table: 'incidents_part1_part2',
        distances: 500,
        dateMinNum: 1,
        dateMinType: 'year',
        dateField: 'dispatch_date',
        params: {},
      }
    }

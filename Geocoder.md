### [Back To Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)

### Geocoder

Example:

    geocoder: {
      forward: {
        url: function (input) {
          var inputEncoded = encodeURIComponent(input);
          return '//api.phila.gov/ais/v1/search/' + inputEncoded;
        },
        params: {
          gatekeeperKey: GATEKEEPER_KEY,
          include_units: true
        }
      },
      reverse: {
        url: function (input) {
          return '//api.phila.gov/ais/v1/reverse_geocode/' + input;
        },
        params: {
          gatekeeperKey: GATEKEEPER_KEY,
          include_units: true
        }
      }
    }
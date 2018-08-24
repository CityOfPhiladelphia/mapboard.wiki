### [Back To Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)

### Geocoder

Example:

    geocoder: {
      url: function (input) {
        var inputEncoded = encodeURIComponent(input);
        return '//api.phila.gov/ais/v1/search/' + inputEncoded;
      },
      params: {
        gatekeeperKey: opts.gatekeeperKey,
        include_units: true,
      },
    },

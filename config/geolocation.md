### [Back to Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to main.js page](https://github.com/CityOfPhiladelphia/mapboard/wiki/main.js)

## geolocation Configuration

Used to enable geolocation for location of the person using the app.

    geolocation: {
      enabled: false,
      icon: ['far', 'dot-circle']
    },

This will place the [Location Control](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/LocationControl) in the bottomright control corner, and, if clicked, will put a [Circle Marker](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/CircleMarker) on the map which will follow the user's location.

![](https://s3.amazonaws.com/mapboard-images/MapPanel/LocationControl_02.JPG)

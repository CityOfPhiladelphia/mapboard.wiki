### [Back to Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to main.js page](https://github.com/CityOfPhiladelphia/mapboard/wiki/main.js)

## imageOverlayGroups Configuration

Used to set imageOverlayGroups.

    imageOverlayGroups: {
      regmaps: {
        items: function(state) {
          return state.sources.regmaps.data;
        }
      }
    },

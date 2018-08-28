### [Back to Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to main.js page](https://github.com/CityOfPhiladelphia/mapboard/wiki/main.js)

## imageOverlayGroups Configuration

If you want to include image overlay layers which are NOT included in the [BasemapSelectControl](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/BasemapSelectControl), but are instead called by buttons in the topics panel, use an imageOverlayGroup.

![](https://s3.amazonaws.com/mapboard-images/MapPanel/imageOverlayGroups.JPG)

Example:

    imageOverlayGroups: {
      regmaps: {
        items: function(state) {
          return state.sources.regmaps.data;
        }
      }
    },

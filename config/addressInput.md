### [Back to Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to main.js page](https://github.com/CityOfPhiladelphia/mapboard/wiki/main.js)

## addressInput Configuration

Used to set options for the addressInput.

By default, if the developer sets up the app to use both the topics and map panels, and both are open, the addressInput is placed on the map:

![](https://s3.amazonaws.com/mapboard-images/MapPanel/MapAddressInput_02.JPG)

If the developer uses Mapboard to create an app with only a topics panel, or if a users clicks the [FullScreenTopicsToggleTab](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki/FullScreenTopicsToggleTab), the addressInput is placed in the topics panel:

![](https://s3.amazonaws.com/mapboard-images/TopicPanel/AddressInput_03.JPG)

Note that some of which are only used if the map is not included or hidden:

|option|definition|
|---|---|
|width|sets the width|
|position|sets the position|
|autocompleteEnabled||
|autocompleteMax||
|placeholder||

Example:

    addressInput: {
      width: 415,
      position: 'right',
      autocompleteEnabled: false,
      autocompleteMax: 15,
      placeholder: 'Search the map',
    },

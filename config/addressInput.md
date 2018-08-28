### [Back to Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to main.js page](https://github.com/CityOfPhiladelphia/mapboard/wiki/main.js)

## addressInput Configuration

Used to set options for the addressInput:

|option|definition|
|---|---|
|width|sets the width|
|position|sets the position|

Some of which are only used if the map is not included or hidden.

![](https://s3.amazonaws.com/mapboard-images/MapPanel/MapAddressInput_02.JPG)
![](https://s3.amazonaws.com/mapboard-images/TopicPanel/AddressInput_03.JPG)

    addressInput: {
      width: 415,
      position: 'right',
      autocompleteEnabled: false,
      autocompleteMax: 15,
      placeholder: 'Search the map',
    },

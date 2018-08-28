### [Back to Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to main.js page](https://github.com/CityOfPhiladelphia/mapboard/wiki/main.js)

## legendControls Configuration

Used to set up legends for topics which include layers.

![](https://s3.amazonaws.com/mapboard-images/MapPanel/MapAddressInput_02.JPG)
![](https://s3.amazonaws.com/mapboard-images/TopicPanel/AddressInput_03.JPG)

    legendControls: {
      water: {
        options: {
          topics: ['water'],
          showWithBaseMapOnly: false
        },
        // TODO give these an id instead of using the label as a key
        data: {
          'Roof': {
            'background-color': '#FEFF7F',
          },
          'Other Impervious Surface': {
            'background-color': '#F2DCFF',
          }
        }
      },
    },

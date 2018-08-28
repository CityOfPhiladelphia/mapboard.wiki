### [Back to Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to main.js page](https://github.com/CityOfPhiladelphia/mapboard/wiki/main.js)

## legendControls Configuration

Used to set up [LegendControls](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/LegendControl) for topics which include overlay layers.

![](https://s3.amazonaws.com/mapboard-images/MapPanel/LegendControl_01.JPG)
![](https://s3.amazonaws.com/mapboard-images/MapPanel/LegendControl_02.JPG)

### Options

|options|definition|
|---|---|
|topics||
|showWithBaseMapOnly||


Example:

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

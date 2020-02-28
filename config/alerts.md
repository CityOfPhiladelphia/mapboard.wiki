### [Back to Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to main.js page](https://github.com/CityOfPhiladelphia/mapboard/wiki/main.js)

## alerts configuration

Used to set up add a [customComp](https://github.com/CityOfPhiladelphia/mapboard/wiki/customComps) alert to a site.

![](https://mapboard-images.s3.amazonaws.com/Framework/Alert.JPG)

Right now you can only add an alert to a [header](https://github.com/CityOfPhiladelphia/mapboard/wiki/header).

|param|definition|
|---|---|
|header|the name of the [customComp](https://github.com/CityOfPhiladelphia/mapboard/wiki/customComps)|

### Example

    import alertBanner from './components/AlertBanner.vue';

    const customComps = {
      'alertBanner': alertBanner,      
    };

    mapboard({
      customComps,
      header: {
        enabled: true,
        text: 'Site Name',
      },
      alerts: {
        header: 'alertBanner',
      },
      ...

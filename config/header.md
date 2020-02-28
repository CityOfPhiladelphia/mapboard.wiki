### [Back to Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to main.js page](https://github.com/CityOfPhiladelphia/mapboard/wiki/main.js)

## header configuration

The html for the header can be written out in the "public/index.html" file.

Adding it as the default mapboard header instead requires using this parameter.

The main advantage of doing so is that the default mapboard header is responsive to browser size changes.

![](https://mapboard-images.s3.amazonaws.com/Framework/Header_large.JPG)
![](https://mapboard-images.s3.amazonaws.com/Framework/Header_small.JPG)

Another advantage of doing so, is that you can add a [customComp](https://github.com/CityOfPhiladelphia/mapboard/wiki/customComps) [alert](https://github.com/CityOfPhiladelphia/mapboard/wiki/alerts) to a header if you use the default.

![](https://mapboard-images.s3.amazonaws.com/Framework/Alert.JPG)

|param|definition|
|---|---|
|enabled|true or false|
|text|the name of the website|

### Example

    header: {
      enabled: true,
      text: 'Real Estate Tax Balance Search',
    },

See [alert](https://github.com/CityOfPhiladelphia/mapboard/wiki/alerts) for an example with an alert.

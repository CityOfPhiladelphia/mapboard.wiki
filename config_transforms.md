### [Back to Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to main.js page](https://github.com/CityOfPhiladelphia/mapboard/wiki/main.js)

## transforms Configuration

Used to write transforms used by other components.

    transforms: {
      currency: {
        // a list of global objects this transform depends on
        globals: ['accounting'],
        // this is the function that gets called to perform the transform
        transform: function (value, globals) {
          return accounting.formatMoney(value);
        }
      },
      date: {
        globals: ['moment'],
        transform: function (value, globals) {
          return moment(value).format('MM/DD/YYYY');
        },
      },
      phoneNumber: {
        transform: function (value) {
          var s2 = (""+value).replace(/\D/g, '');
          var m = s2.match(/^(\d{3})(\d{3})(\d{4})$/);
          return (!m) ? null : "(" + m[1] + ") " + m[2] + "-" + m[3];
        }
      },
    },

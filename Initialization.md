### [Back To Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)

### Initialization

The code to make Initialization happen is in the main.js of Mapboard (as opposed to the main.js of the project that uses Mapboard):

    const vm = new Vue({
      el: config.el || '#mapboard',
      render: h => h(Mapboard),
      store
    });

Plugins:

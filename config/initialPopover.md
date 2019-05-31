### [Back to Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to main.js page](https://github.com/CityOfPhiladelphia/mapboard/wiki/main.js)

## initialPopover configuration

If you want to put a banner on a site, you can use an initialPopover in main.js.

You can design a modal component and include it in your project using [customComps](https://github.com/CityOfPhiladelphia/mapboard/wiki/customComps).

![](https://mapboard-images.s3.amazonaws.com/TopicPanel/initialPopover.JPG)

Example:

    import newSiteModal from './components/newSiteModal.vue';
    const customComps = {
      'newSiteModal': newSiteModal
    };

    mapboard({
    customComps,
    initialPopover: {
      options: {
        'height': '100%',
        'components': [
          {
            'type': 'newSiteModal',
          },
        ]
      },
    },
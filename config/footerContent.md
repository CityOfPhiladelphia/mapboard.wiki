### [Back To Home](https://github.com/CityOfPhiladelphia/layerboard/wiki)
### [Back to main.js page](https://github.com/CityOfPhiladelphia/layerboard/wiki/main.js)

## footerContent configuration

In order to make a site's footer able to call components such as Popovers, you can configure your footer in the site config.

![](https://mapboard-images.s3.amazonaws.com/Framework/footerContent.JPG)

Example:

    footerContent: {
      components: [
        {
          type: 'PopoverLink',
          options: {
            height: '92%',
            customStyle: { 'color': 'white', 'border-bottom': '0px' },
            components: [
              {
                type: 'about'
              }
            ]
          },
          slots: {
            shouldShowValue: false,
            value: 'Help'
          }
        },
        {
          type: 'Anchor',
          options: {
            text: 'Feedback',
            target: 'blank',
            customStyle: { 'color': 'white', 'border-bottom': '0px' },
            href: '//exampleurl.com'
          }
        }
      ]
    },

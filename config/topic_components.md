### [Back to Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to main.js page](https://github.com/CityOfPhiladelphia/mapboard/wiki/main.js)

## topic components Configuration

Topics are made up of *components* that can be configured to display data in various formats.

![](https://s3.amazonaws.com/mapboard-images/TopicPanel/Topic_02.JPG)

Some examples examples of components are:

* [horizontal-table](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki/Horizontal-Table): header at top, multiple rows below
* [vertical-table](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki/Vertical-Table): header on the left, single row of data on the right
* [callout](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki/Callout): static block of text, usually for explanation
* [image](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki/Image): static image
* [badge](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki/Badge): small text box for prominently displaying short codes/values

The basic pattern for components is:

    {
      type: 'callout',
      slots: {
        text: 'This is an sample callout.'
      }
    }

Each component contains named placeholders, called *slots*, that tell Mapboard how to source the actual data to be rendered. In the example above, there's just one slot with a static block of text. Slots can also be mapped to a function that receives the app state, which in turn provides access to API responses (see [dataSources](https://github.com/CityOfPhiladelphia/mapboard/wiki/dataSources)). For example, to show a badge with the property assessment account:

    {
      type: 'badge',
      slots: {
        value: function (state) {
          return state.topicData.opa.account_num;
        }
      }
    }

Example:

    topics: [
      {
        key: 'property-assessments',
        ...
        components: [

        ]
      }
    ]

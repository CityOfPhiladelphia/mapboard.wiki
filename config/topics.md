### [Back to Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to main.js page](https://github.com/CityOfPhiladelphia/mapboard/wiki/main.js)

## topics Configuration

Defines [Topics](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki/Topic) to be rendered in the topic panel. This takes an array of objects.

![](https://s3.amazonaws.com/mapboard-images/TopicPanel/Topic_01.JPG)

|param|definition|
|---|---|
|key||
|icon||
|label||
|dataSources||
|identifyFeature||
|parcels||
|components||

Example:
    topics: [
      {
        // a unique key for the topic
        key: 'property-assessments',
        // the icon displayed in the topic header. this can be any Font Awesome
        // class, minus the `fa-` prefix. see http://fontawesome.io/
        icon: 'map-marker',
        // the full name of the topic
        label: 'Property Assessments',
        // keys for all of the data sources required for this topic (see
        `dataSources` option above).
        dataSources: ['opa'],
        // the key for the basemap to show with this topic. basemaps are
        // usually defined in the base config file.
        basemap: 'pwd',
        // the type of map feature used to show the location of the address
        // e.g. address-marker, pwd-parcel, dor-parcel
        identifyFeature: 'address-marker',
        // the parcel (aka property boundary) layer to use with this topic
        parcels: 'pwd',
        // a list of components to display. see below for details.
        components: []
      }
    ]

Topics are made up of *components* that can be configured to display data in various formats. Some examples are:

* `horizontal-table`: header at top, multiple rows below
* `vertical-table`: header on the left, single row of data on the right
* `callout`: static block of text, usually for explanation
* `image`: static image
* `badge`: small text box for prominently displaying short codes/values

The basic pattern for components is:

    {
      type: 'callout',
      slots: {
        text: 'This is an sample callout.'
      }
    }

Each component contains named placeholders, called *slots*, that tell Mapboard how to source the actual data to be rendered. In the example above, there's just one slot with a static block of text. Slots can also be mapped to a function that receives the app state, which in turn provides access to API responses (see `dataSources` section above). For example, to show a badge with the property assessment account:

    {
      type: 'badge',
      slots: {
        value: function (state) {
          return state.topicData.opa.account_num;
        }
      }
    }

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

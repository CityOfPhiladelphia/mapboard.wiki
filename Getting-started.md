### [Back To Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)

This tutorial will walk you through the basic steps of adding a Mapboard component to an existing application.

## What is Mapboard?

Mapboard is a drop-in JavaScript component for visualizing and exploring data about addresses. It has two side-by-side elements: the *map panel* and *topic panel*. The map panel is an interactive map for 1) navigating to an address and 2) displaying features of interest such as the bounds of the property, nearby facilities, etc. The topic panel is used to display sections of data grouped by subject matter into "topics". A topic could be property ownership, building permits, nearby schools, or recent crime in the area.

## Setup

To get started, you'll need to add the following tags to your HTML file.

> Full working examples can be found in the `/examples` folder in the code base. The following snippets are provided for convenience but may not be as up-to-date as the code.

### CSS

    <link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/font-awesome/4.7.0/css/font-awesome.min.css">
    <link rel="stylesheet" href="//cityofphiladelphia.github.io/patterns/dist/1.4.1/css/patterns.css">
    <link rel="stylesheet" href="//cdnjs.cloudflare.com/ajax/libs/leaflet/1.0.3/leaflet.css">
    <link rel="stylesheet" href="//unpkg.com/Leaflet.vector-markers@0.0.6/dist/leaflet-vector-markers.css">

### JavaScript

> These are best added to the bottom of the HTML file, just before the closing `</body>` tag.
    
    <!-- JS: Patterns -->
    <script src="//ajax.googleapis.com/ajax/libs/jquery/2.2.0/jquery.min.js"></script>
    <script src="//cdnjs.cloudflare.com/ajax/libs/foundation/6.1.2/foundation.min.js"></script>
    <script src="//cityofphiladelphia.github.io/patterns/dist/1.4.1/js/patterns.min.js"></script>

    <!-- JS: Mapboard -->
    <script src="//unpkg.com/vue@2.3.3"></script>
    <script src="//code.jquery.com/ui/1.12.1/jquery-ui.min.js"></script>
    <script src="//unpkg.com/axios@0.16.2/dist/axios.min.js"></script>
    <script src="//cdnjs.cloudflare.com/ajax/libs/moment.js/2.18.1/moment.min.js"></script>
    <script src="//cdnjs.cloudflare.com/ajax/libs/leaflet/1.0.3/leaflet.js"></script>
    <script src="//unpkg.com/esri-leaflet@2.0.7"></script>
    <script src="//unpkg.com/turf@3.0.14/turf.min.js"></script>
    <script src="//cdnjs.cloudflare.com/ajax/libs/proj4js/2.4.4/proj4.js"></script>
    <script src="//unpkg.com/leaflet-easybutton@2.0.0/src/easy-button.js"></script>
    <script src="//unpkg.com/Leaflet.vector-markers@0.0.6"></script>
    <script src="//unpkg.com/leaflet-rotatedmarker@0.2.0"></script>
    <script src="//unpkg.com/leaflet-measure@2.1.7/dist/leaflet-measure.min.js"></script>

    <!-- JS: Cyclomedia (optional) -->
    <script type="text/javascript" src="//cdnjs.cloudflare.com/ajax/libs/react/15.3.0/react.min.js"></script>
    <script type="text/javascript" src="//cdnjs.cloudflare.com/ajax/libs/react/15.3.0/react-dom.min.js"></script>
    <script type="text/javascript" src="//cdnjs.cloudflare.com/ajax/libs/ol3/3.17.1/ol.js"></script>
    <script type="text/javascript" src="//streetsmart.cyclomedia.com/api/v16.1/Aperture.js"></script>
    <script type="text/javascript" src="//streetsmart.cyclomedia.com/api/v16.1/StreetSmartApi.js"></script>

    <!-- JS: Pictometry (optional) -->
    <script src="//unpkg.com/blueimp-md5@2.10.0/js/md5.min.js"></script>

    <!-- JS: Mapboard core -->
    <script src="//unpkg.com/@cityofphiladelphia/mapboard@1.2.21/dist/build.js"></script>

### Mapboard container

Before we start configuring a Mapboard, we'll need an empty DOM element for it to mount to. Add a tag like this wherever you'd like your Mapboard to appear:

    <div id="mapboard"></div>

> You can use a different `id` and specify it in the config. See below for details.

## Initialization

Now that we've added the Mapboard JavaScript library to our HTML, we have access to the `Mapboard` global variable which allows us to create and configure the Mapboard itself. The basic pattern is:

    Mapboard.default({
      // config options will go here
    });

You can add that to your existing JavaScript, or create a new file (e.g. `mapboard.js`) and reference it in your HTML. Note that Mapboard won't initialize without some required options, so if you run that code you might get a few errors at this point. See below for available options.

## Configuration

Mapboard provides a library of options and pre-built components for displaying your data.

### Basic options

#### `baseConfig`

Allows you to specify the URL of a "base" config file with common settings for your organization. Any settings you provide will override these. This removes the need to define basemaps, data sources, and other frequently-used options in every application.

    baseConfig: 'https://gist.githubusercontent.com/githubuser/09b4f35396f97499c4297e2fecaed8e7/raw/3c068090d544f3b6e0e31a94acea652a30621c7e/config.js',

#### `rootStyle`

Used to pass in CSS styles for the Mapboard container.

    rootStyle: {
      // give the mapboard a height of 600 pixels
      height: '600px'
    }

#### `dataSources`

Defines APIs used to pull data and related records for an address.

    dataSources: {
      // each source has a unique key, e.g. `opa`
      opa: {
        // the base url of the api
        url: 'https://data.phila.gov/resource/w7rb-qrn8.json',
        // query string parameters to be added to the url
        params: {
          // each param is mapped to a function that gets passed the current 
          // address feature. use attributes from this feature to form data queries. 
          // in this case, a param of `?parcel_number=<opa_account_num>` will be
          // appended to the url.
          parcel_number: function (feature) { return feature.properties.opa_account_num; }
        },
        // a callback that unpacks the desired record(s) from the api. this
        // data will be kept in state and made available in the topic panel.
        success: function (data) {
          return data[0];
        }
      }
    }

#### `topics`

Defines topics to be rendered in the topic panel. This takes an array of objects.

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

#### `defaultAddress`

Specifies which address to open Mapboard to after initialization.

    defaultAddress: '1234 MARKET ST'
### [Back To Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)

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
    <script src="//unpkg.com/@cityofphiladelphia/mapboard@1.2.29/dist/build.js"></script>

### Mapboard container

Before we start configuring a Mapboard, we'll need an empty DOM element for it to mount to. Add a tag like this wherever you'd like your Mapboard to appear:

    <div id="mapboard"></div>

> You can use a different `id` and specify it in the config. See below for details.

## Initialization

Now that we've added the Mapboard JavaScript library to our HTML, we have access to the `Mapboard` global variable which allows us to create and configure the Mapboard itself. The basic pattern is:

    Mapboard.default({
      // config options will go here
    });

You can add that to your existing JavaScript, or create a new file (e.g. `mapboard.js`) and reference it in your HTML. Note that Mapboard won't initialize without some required options, so if you run that code you might get a few errors at this point.
### [Back To Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)

## Setup

To get started, you'll need to add the following tags to your HTML file.

> A full working example can be found in the `/example` folder in the code base. The following snippets are provided for convenience but may not be as up-to-date as the code.

### CSS

    <link rel="stylesheet" href="//code.jquery.com/ui/1.12.1/themes/ui-lightness/jquery-ui.css">
    <link rel="stylesheet" href="//unpkg.com/phila-standards@0.12.0/dist/css/phila-app.min.css">
    <link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/font-awesome/4.5.0/css/font-awesome.min.css">
    <link rel="stylesheet" href="//unpkg.com/Leaflet.vector-markers@0.0.6/dist/leaflet-vector-markers.css">

### JavaScript

> These are best added to the bottom of the HTML file, just before the closing `</body>` tag.
    
    <!-- JS: Foundation -->
    <script src="//code.jquery.com/jquery-3.2.1.min.js"></script>
    <script src="//code.jquery.com/ui/1.12.1/jquery-ui.min.js"></script>

    <!-- JS: Mapboard dependencies -->
    <script src="//unpkg.com/axios@0.16.2/dist/axios.min.js"></script>
    <script src="https://unpkg.com/leaflet@1.3.1/dist/leaflet.js"
            integrity="sha512-/Nsx9X4HebavoBvEBuyp3I7od5tA0UzAxs+j83KgC8PU0kgB4XiK4Lfe4y4cgBtaRJQEIFCW+oC506aPT2L1zw=="
            crossorigin="">
    </script>

    <!-- JS: Cyclomedia (optional) -->
    <script src="//cdnjs.cloudflare.com/ajax/libs/react/15.6.1/react.min.js"></script>
    <script src="//cdnjs.cloudflare.com/ajax/libs/react/15.6.1/react-dom.min.js"></script>
    <script src="//cdnjs.cloudflare.com/ajax/libs/ol3/4.1.0/ol.js"></script>
    <script src="//streetsmart.cyclomedia.com/api/v18.4/StreetSmartApi.js"></script>

    <script src="vendor.js"></script>
    <script src="mapboard.js"></script>
    <script src="app.js"></script>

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
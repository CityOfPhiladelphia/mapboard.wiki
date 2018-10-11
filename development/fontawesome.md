### [Back To Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)

## Font Awesome

Mapboard brings in phila-vue-comps and phila-vue-mapping, which are full of fontawesome vue components:

    <font-awesome-icon icon="spinner" class="fa-lg spin" />

These libraries do not import fontawesome, so Mapboard does.  In package.json you see:

    "@fortawesome/fontawesome-pro": "^5.4.0",
    "@fortawesome/fontawesome-svg-core": "^1.2.5",
    "@fortawesome/vue-fontawesome": "^0.1.1",

The final Atlas index.html also has the CDN tag:

    <link rel="stylesheet" href="https://pro.fontawesome.com/releases/v5.3.1/css/all.css" integrity="..." crossorigin="anonymous">

This is so that the font-awesome needed by phila-standards works, for example, Checkboxes.

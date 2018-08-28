### [Back to Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to main.js page](https://github.com/CityOfPhiladelphia/mapboard/wiki/main.js)

## parcels Configuration

Parcels are the main interactive elements on the map in a Mapboard app - clicking on them triggers the app to identify which parcels have been clicked on, and geocode the results.

Most cities only have 1 parcel layer.  Philadelphia has 2: water (PWD) parcels, and records (DOR) parcels.  You don't have to use both.  But if you do use both, this part of the config includes a lot of specific options for helping Mapboard use them well.

|option|definition|
|---|---|
|multipleAllowed|DOR parcels can overlap each other, so clicking on multiple is possible, while it should never happen for PWD parcels|
|geocodeFailAttemptParcel||
|wipeOutOtherParcelOnReverseGeocodeOnly||
|geocodeField||
|parcelIdInGeocoder||
|getByLatLngIfIdFails||

Example:

    parcels: {
      pwd: {
        multipleAllowed: false,
        geocodeFailAttemptParcel: null,
        clearStateOnError: false,
        wipeOutOtherParcelsOnReverseGeocodeOnly: true,
        geocodeField: 'PARCELID',
        parcelIdInGeocoder: 'pwd_parcel_id',
        getByLatLngIfIdFails: false
      },
      dor: {
        multipleAllowed: true,
        geocodeFailAttemptParcel: 'pwd',
        clearStateOnError: true,
        wipeOutOtherParcelsOnReverseGeocodeOnly: false,
        geocodeField: 'MAPREG',
        parcelIdInGeocoder: 'dor_parcel_id',
        getByLatLngIfIdFails: true
      }
    },

## Further Research

Mapboard's handling of Philadelphia's multiple parcels is complicated:

![](https://s3.amazonaws.com/mapboard-images/Diagrams/MapboardGeocodeAndParcelFetching.JPG)

Download that PowerPoint from [here](https://s3.amazonaws.com/mapboard-images/PowerPoints/MapBoard_GeocodeAndParcelFetching.pptx) and print on a plotter.

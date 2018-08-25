### [Back to Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to main.js page](https://github.com/CityOfPhiladelphia/mapboard/wiki/main.js)

## parcels Configuration

Used to set which parcels the app uses.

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

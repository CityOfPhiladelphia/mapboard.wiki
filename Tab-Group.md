### [Back To Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)

### Tab Group

![](https://s3.amazonaws.com/mapboard-images/TopicPanel/TabGroup.JPG)

Example:

        {
          type: 'tab-group',
          options: {
            getKey: function(item) {
              return item.properties.OBJECTID;
            },
            getTitle: function(item) {
              return item.properties.MAPREG;
            },
            // components for the content pane.
            components: [
              {
                type: 'vertical-table',
                options: { ...

         ... ] // end parcel tab content comps
          }, // end parcel tab options
          slots: {
            items: function(state) {
              return state.dorParcels.data;
            }
          }
        }


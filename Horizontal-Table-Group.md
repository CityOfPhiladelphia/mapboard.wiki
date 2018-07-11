### [Back To Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)

### Horizontal Table Group

![](https://s3.amazonaws.com/mapboard-images/TopicPanel/horizontalTableGroup.JPG)

Example:

    {
      type: 'horizontal-table-group',
      options: {
        filters: [
          {
            type: 'data',
            getValue: function(item) {
              return item;
            },
            label: 'What nearby activity would you like to see?',
            values: [
              {
                label: '311 Requests',
                value: '311',
              },
              {
                label: 'Crime Incidents',
                value: 'crimeIncidents',
              },
              {
                label: 'Zoning Appeals',
                value: 'nearbyZoningAppeals',
              },
              {
                label: 'Vacant Properties',
                value: 'vacantIndicatorsPoints',
              }
            ]
          },
        ],
        // components for the content pane.
        tables: [
          {
            type: 'horizontal-table',
            options: {...

      ...   }, // end options
      slots: {
        // REVIEW should this go in options? maybe not, since it should be
        // reactive.
        items: function(state) {
          // return state.pwdParcel;
          return state.parcel.pwd
        }
      },
    }


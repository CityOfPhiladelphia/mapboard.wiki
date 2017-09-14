### [Back To Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)

### Table Group

![](https://s3.amazonaws.com/mapboard-images/TopicPanel/TableGroup.JPG)

Example:

        {
          type: 'table-group',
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
                  }
                ]
              },
            ],
            // components for the content pane.
            components: [
              {
                type: 'horizontal-table',
                options: {
                  topicKey: 'vacancy',
                  id: '311' ...

             ... }, // end of horizontal-table
            ], // end comps
          }, // end options
          slots: {
            items: function(state) {
              return state.pwdParcel;
            }
          },
        }
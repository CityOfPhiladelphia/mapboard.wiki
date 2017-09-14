### [Back To Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)

### List
![](https://s3.amazonaws.com/mapboard-images/TopicPanel/List.JPG)

Example:

        {
          type: 'list',
          slots: {
            relatedAddresses: function(state) {
              if (state.geocode.related.length > 0) {
                return state.geocode.related;
              } else {
                return false;
              }
            }
          }
        }


## Topic Components

### Badge
![](https://s3.amazonaws.com/mapboard-images/TopicPanel/Badge.JPG)

Example:

    {
      type: 'badge',
      options: {
        titleBackground: '#58c04d'
      },
      slots: {
        title: 'Base District',
        value: function(state) {
          return state.geocode.data.properties.zoning;
        },
        description: function(state) {
          var code = state.geocode.data.properties.zoning;
          return ZONING_CODE_MAP[code];
        },
      }
    }

***
### Callout
![](https://s3.amazonaws.com/mapboard-images/TopicPanel/Callout.JPG)

Example:

        {
          type: 'callout',
          slots: {
            text: 'The information shown includes records marked private by the public, as well as a "Description" field which can not be shared with the public for any record.'
          }
        }

***
### List
![](https://s3.amazonaws.com/mapboard-images/TopicPanel/List.JPG)

Example:

        {
          type: 'list',
          slots: {
            // text: 'test text in list',
            relatedAddresses: function(state) {
              if (state.geocode.related.length > 0) {
                return state.geocode.related;
              } else {
                return false;
              }
            }
          }
        }


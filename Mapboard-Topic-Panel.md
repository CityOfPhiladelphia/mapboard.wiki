
## Topic Components

### Badge
![](https://s3.amazonaws.com/mapboard-images/TopicPanel/Badge.JPG)

Example:
    `{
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
    }`

***
### Callout
![](https://s3.amazonaws.com/mapboard-images/TopicPanel/Callout.JPG)

***
### List
![](https://s3.amazonaws.com/mapboard-images/TopicPanel/List.JPG)


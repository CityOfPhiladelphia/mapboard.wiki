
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
            relatedAddresses: function(state) {
              if (state.geocode.related.length > 0) {
                return state.geocode.related;
              } else {
                return false;
              }
            }
          }
        }

***
### Vertical Table
![](https://s3.amazonaws.com/mapboard-images/TopicPanel/verticalTable.JPG)

Example:


        {
          type: 'vertical-table',
          slots: {
            // title: 'Account',
            fields: [
              {
                label: 'OPA Account #',
                value: function(state) {
                  return state.geocode.data.properties.opa_account_num;
                }
              },
              {
                label: 'OPA Address',
                value: function(state) {
                  return state.geocode.data.properties.opa_address;
                }
              },
              {
                label: 'Owners',
                value: function(state) {
                  var owners = state.geocode.data.properties.opa_owners;
                  var ownersJoined = owners.join(', ');
                  return ownersJoined;
                }
              },
              {
                label: 'Assessed Value ' + new Date().getFullYear(),
                value: function(state) {
                  var data = state.sources.opa.data;
                  return data.market_value;
                },
                transforms: [
                  'currency'
                ]
              },
              {
                label: 'Sale Date',
                value: function(state) {
                  var data = state.sources.opa.data;

                  return data.sale_date;
                },
                transforms: [
                  'date'
                ]
              },
              {
                label: 'Sale Price',
                value: function(state) {
                  var data = state.sources.opa.data;
                  return data.sale_price;
                },
                transforms: [
                  'currency'
                ]
              },
            ],
          },
          options: {
            externalLink: {
              action: function(count) {
                return 'See more';
              },
              name: 'Property Search',
              href: function(state) {
                var id = state.geocode.data.properties.opa_account_num;
                // var addressEncoded = encodeURIComponent(address);
                // return `//property.phila.gov/?p=${id}`;
                return '//property.phila.gov/?p=' + id;
              }
            }
          }
        }


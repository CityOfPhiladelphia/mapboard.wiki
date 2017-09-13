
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
                return '//property.phila.gov/?p=' + id;
              }
            }
          }
        }

***
### Horizontal Table
![](https://s3.amazonaws.com/mapboard-images/TopicPanel/horizontalTable.JPG)

Example:

        {
          type: 'horizontal-table',
          options: {
            topicKey: 'permits',
            id: 'liPermits',
            limit: 5,
            fields: [
              {
                label: 'Date',
                value: function(state, item){
                  return item.permitissuedate
                },
                nullValue: 'no date available',
                transforms: [
                  'date'
                ]
              },
              {
                label: 'ID',
                value: function(state, item){
                  return "<a target='_blank' href='//li.phila.gov/#details?entity=permits&eid="+item.permitnumber+"&key="+item.addresskey+"&address="+item.address+"'>"+item.permitnumber+" <i class='fa fa-external-link'></i></a>"
                }
              },
              {
                label: 'Description',
                value: function(state, item){
                  return item.permitdescription
                }
              },
              {
                label: 'Status',
                value: function(state, item){
                  return item.status
                }
              },
            ],
            sort: {
              // this should return the val to sort on
              getValue: function(item) {
                return item.permitissuedate;
              },
              // asc or desc
              order: 'desc'
            },
            externalLink: {
              action: function(count) {
                return 'See ' + count + ' older permits at L&I Property History';
              },
              name: 'L&I Property History',
              href: function(state) {
                var address = state.geocode.data.properties.street_address;
                var addressEncoded = encodeURIComponent(address);
                return '//li.phila.gov/#summary?address=' + addressEncoded;
              }
            }
          },
          slots: {
            title: 'Permits',
            items: function(state) {
              var data = state.sources['liPermits'].data.rows;
              var rows = data.map(function(row){
                var itemRow = row;
                return itemRow;
              });
              return rows;
            },
          },
        }

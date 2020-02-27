### [Back to Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to main.js page](https://github.com/CityOfPhiladelphia/mapboard/wiki/main.js)

## healthChecks Configuration

Used to set up conditions for an app to show a maintenance page.

    healthChecks: [
      {
        type: 'maintenanceHours',
        maintenanceHours: [
          {
            'day': 7,
            'startTime': '11:00',
            'endTime': '12:20',
          },
          {
            'day': 5,
            'startTime': '11:20',
            'endTime': '13:50',
          },
        ],
      },
      {
        type: 'maintenanceAPI',
        endpoint: 'https://real-estate-tax-monitors.s3.amazonaws.com/status_down.json',
      },
    ],

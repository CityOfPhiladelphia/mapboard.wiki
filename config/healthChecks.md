### [Back to Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back to main.js page](https://github.com/CityOfPhiladelphia/mapboard/wiki/main.js)

## healthChecks Configuration

Used to set up conditions for an app to show a maintenance page.

    healthChecks: {
      enabled: true,
      endpoint: 'http://api.phila.gov/tips/account/883309050',
      maintenanceHours: [
        {
          'day': 2,
          'startTime': '14:00',
          'endTime': '15:20',
        },
        {
          'day': 3,
          'startTime': '14:00',
          'endTime': '15:30',
        },
      ],
    },

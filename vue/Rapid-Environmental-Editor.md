### [Back To Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back To Vue Project Intro](https://github.com/CityOfPhiladelphia/mapboard/wiki/Vue-Project-Intro)

![](https://s3.amazonaws.com/mapboard-images/Installation/RapidEnvironmentalEditor.JPG)

This can be very useful if you:
1. work for the City of Philadelphia and are always using our web proxy while at work
2. use a laptop you take home from work in other places not on the proxy

A lot of the development process described here requires a lot of programs (node, git) talking to the web, and if you go on and off the proxy
a lot of the time, you have to change your environmental variables a lot so that they work.

When you are on the City of Philadelphia network, you need these 2 System Variables:

* http_proxy=http://proxy.phila.gov:8080
* https_proxy=http://proxy.phila.gov:8080

When you are on wifi, you need them to NOT be in your variables.

This program just makes it really easy to add and delete System Variables.

download here - https://www.rapidee.com/en/about

Note - any program that is giving you a network error (like ConEmu or SourceTree) has to be restarted after you change and save your variable settings.

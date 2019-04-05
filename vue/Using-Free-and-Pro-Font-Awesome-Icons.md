### [Back To Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back To Vue Project Intro](https://github.com/CityOfPhiladelphia/mapboard/wiki/Vue-Project-Intro)
### [Previous Step: How to Handle Passwords in a Vue Project](https://github.com/CityOfPhiladelphia/mapboard/wiki/How-to-Handle-Passwords-in-a-Vue-Project)

## Free Icons

Some @philly/vue-comps and @philly/vue-mapping components are build to include a Font Awesome icon.

For instance, the [Topic](https://github.com/CityOfPhiladelphia/phila-vue-comps/wiki/Topic) component takes an icon prop to show on the left of the Topic heading box:

![](https://s3.amazonaws.com/mapboard-images/VueProject/FontAwesome/topicIcons.JPG)

Also, the [VectorMarker](https://github.com/CityOfPhiladelphia/phila-vue-mapping/wiki/VectorMarker) component of @philly/vue-mapping can take an icon prop, and it will put that icon on the map:

![](https://s3.amazonaws.com/mapboard-images/VueProject/FontAwesome/vectorMarker.JPG)

This works because both of those libraries include the following as dependencies:
* @fortawesome/fontawesome-svg-core
* @fortawesome/free-regular-svg-icons
* @fortawesome/free-solid-svg-icons
* @fortawesome/vue-fontawesome

To use this infrastructure, you have to add the following line:

    import { library } from '@fortawesome/fontawesome-svg-core';

Then you can import as many icons from Font Awesome that you want.  The packages "free-regular-svg-icons" and "free-solid-svg-icons" are automatically available to you as dependencies of other packages you have imported.

    import { faDotCircle } from '@fortawesome/free-regular-svg-icons/faDotCircle';
    import { faHome } from '@fortawesome/free-solid-svg-icons/faHome';
    import { faBook } from '@fortawesome/free-solid-svg-icons/faBook';

Finally, you have to add the imported icons to the library as follows:

    library.add(faDotCircle, faHome, faBook);

## Pro Icons

If you work for the City of Philadelphia, you can use the city's Pro Font Awesome account to add pro icons to your project.

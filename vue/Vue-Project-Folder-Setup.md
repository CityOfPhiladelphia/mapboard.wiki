### [Back To Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back To Vue Project Intro](https://github.com/CityOfPhiladelphia/mapboard/wiki/Vue-Project-Intro)
### [Previous Step: Vue Project Package Setup](https://github.com/CityOfPhiladelphia/mapboard/wiki/Vue-Project-Package-Setup)


The basic setup of a mapboard project is different than the default project that Vue CLI sets up.

You can right away delete the following folders:
* src/assets
* src/components

You can also right away delete the following files:
* public/favicon.ico
* src/App.vue
* src/store.js




You are also going to completely replace everything in main.js - the part you can delete should look like this:

    import Vue from 'vue'
    import App from './App.vue'
    import store from './store'

    Vue.config.productionTip = false

    new Vue({
      store,
      render: h => h(App)
    }).$mount('#app')

All of that stuff is already done by mapboard (and layerboard), so our main.js just has to import one of those libraries and call the function it exports:

    import mapboard from '@philly/mapboard/src/main.js';

    mapboard({ ...

    })

OR

    import layerboard from '@philly/layerboard/src/main.js';

    layerboard({ ...

    })


For the rest of this, use the following [mapboard guide to main.js](https://github.com/CityOfPhiladelphia/mapboard/wiki/main.js) (or if you are using layerboard, use this [layerboard guide to main.js](https://github.com/CityOfPhiladelphia/layerboard/wiki/main.js))


### [Next Step: Creating a Vue Configuration File](https://github.com/CityOfPhiladelphia/mapboard/wiki/Creating-A-Vue-Configuration-File)

### [Back To Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back To Vue Project Intro](https://github.com/CityOfPhiladelphia/mapboard/wiki/Vue-Project-Intro)

### [Previous Step: Creating a Vue Configuration File](https://github.com/CityOfPhiladelphia/mapboard/wiki/Creating-A-Vue-Configuration-File)

If you work for the City of Philadelphia, you can add Cyclomedia and Pictometry widgets to your mapboard (or layerboard) app.

These widgets require passwords for those services to be passed within your code.  You can't put the City of Philadelphia's passwords for these services directly into your code and push it up to Github however.

The trick is to create a file at the base of your project called .env.local

If you check your .gitignore file, .env.local should already be in it automatically.  If it is not, add it to the .gitignore

In your .env.local file, add passwords like this (with no spaces, quotes, or semi-colons):

    VUE_APP_CYCLOMEDIA_API_KEY=*your-api-key*
    VUE_APP_CYCLOMEDIA_PASSWORD=*your-password*
    VUE_APP_CYCLOMEDIA_USERNAME=*your-username*
    VUE_APP_PICTOMETRY_API_KEY=*your-api-key*
    VUE_APP_PICTOMETRY_SECRET_KEY=*your-secret-key*

Vue's instructions for this are here: https://cli.vuejs.org/guide/mode-and-env.html#environment-variables

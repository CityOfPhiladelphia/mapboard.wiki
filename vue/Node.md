### [Back To Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back To Vue Project Intro](https://github.com/CityOfPhiladelphia/mapboard/wiki/Vue-Project-Intro)
### [Previous Step - Graphical User Interface (GUI) for Git and Github: SourceTree](https://github.com/CityOfPhiladelphia/mapboard/wiki/SourceTree)

download here - https://nodejs.org/en/

![](https://s3.amazonaws.com/mapboard-images/Installation/node.png)

Node is a program you have to install, but you never open a GUI and see a program - it is more like a service that runs in the background.  You can use it from the command line, but mostly you need it so that your other installations ([npm or Yarn](https://github.com/CityOfPhiladelphia/mapboard/wiki/npm-or-Yarn), [Vue CLI](https://github.com/CityOfPhiladelphia/mapboard/wiki/Vue-CLI)) can use it.

Node sets up a system within your project that allows you to import and use code "modules" or "packages" that other people wrote.

A good explanation of how all of this works is the Node Package Manager (NPM) [about section](https://docs.npmjs.com/about-npm/)

Briefly: a code "module" or "package" is a project that is on the web and that you can automatically download and use easily.  Every package has a file within it called "package.json."  That file lists all of the dependencies (which are just other modules) of the module.  So if you make a module a dependency of your project, all of the dependencies of that module automatically become dependencies of your project.

All of the dependencies (and dependencies of dependencies) of your project get stored in the folder "node_modules".

To "use" mapboard to make a website, you will run something which will put it into your package.json as a dependency (there are 2 ways to do this), and all of the code in mapboard (and all of its dependencies) will be downloaded to your "node_modules" folder automatically.

![](https://s3.amazonaws.com/mapboard-images/Installation/node_modules.JPG)

Note: if something is a dependency of @philly/mapboard (like @philly/vue-comps, @philly/vue-mapping, and @philly/vue-datafetch) then you do not have to make them dependencies of your project, since they will automatically be downloaded to your node_modules when you make @philly/mapboard a dependency of your project.

### [Next Step - Command line program for working with packages: npm or Yarn](https://github.com/CityOfPhiladelphia/mapboard/wiki/npm-or-Yarn)

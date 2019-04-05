### [Back To Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)
### [Back To Vue Project Intro](https://github.com/CityOfPhiladelphia/mapboard/wiki/Vue-Project-Intro)
### [Previous Step: Putting the Vue Project into Github](https://github.com/CityOfPhiladelphia/mapboard/wiki/Putting-The-Vue-Project-Into-Github)

After you have finished creating your project, you should have the same folder and file structure which you can see in
the picture below.  If you open the file "package.json", you will also see what is below:

![](https://s3.amazonaws.com/mapboard-images/VueProject/ProjectSetup/Vue-Project-Setup_002.JPG)

A brief description of what the "package.json" file is and what "node_modules" is in the [wiki page for Node](https://github.com/CityOfPhiladelphia/mapboard/wiki/Node), and a more complete intro is the Node Package Manager (NPM) [about section](https://docs.npmjs.com/about-npm/), if you need a review.

In your package.json "dependencies" you see "vue" and "vuex", and in the "devDependencies" you see "vue-template-compiler."  These are all packages that Node has already downloaded for you.  If you look in the node_modules folder that was created, among many other folders that have been brought in, you will find folders containing these packages:

![](https://s3.amazonaws.com/mapboard-images/VueProject/ProjectSetup/Vue-Project-Setup_03.JPG)

(the many other folders you see in node_modules are dependencies of dependencies)
<br>
<br>
<br>

When you look at the GUI, when you click on the "Dependencies" tab on the left you will see the same packages:

![](https://s3.amazonaws.com/mapboard-images/VueProject/ProjectSetup/Vue-Project-Setup_001.JPG)
<br>
<br>
<br>

You now have to add "mapboard" (or, if you working on a project using layerboard, you have to add "layerboard") as a dependency too.  You can do that in either of 2 ways:

* in ConEmu, write "yarn add @philly/mapboard" (or @philly/layerboard)

OR

* click the "+ Install dependency" button in the top right of the screenshot above

If you use the "+ Install dependency" button, you will get a menu where you can find a dependency.  If you start
typing "@philly/mapboard", it will filter the options to show you mapboard:

![](https://s3.amazonaws.com/mapboard-images/VueProject/ProjectSetup/Vue-Project-Setup_04.JPG)
<br>
<br>
<br>

If you are using layerboard instead of mapboard, all of this should work for layerboard too.

Whichever way you do it, after it has installed, you will see the @philly/mapboard package in both
package.json and the dependencies list of the GUI, and you will see mapboard in an @philly
folder in node_modules:

![](https://s3.amazonaws.com/mapboard-images/VueProject/ProjectSetup/Vue-Project-Setup_05.JPG)
![](https://s3.amazonaws.com/mapboard-images/VueProject/ProjectSetup/Vue-Project-Setup_06.JPG)

Note that in your node_modules/@philly folder, you will also see vue-comps, vue-mapping, and vue-datafetch:

![](https://s3.amazonaws.com/mapboard-images/VueProject/ProjectSetup/Vue-Project-Setup_07.JPG)

Even though you did not make them dependencies of your project, they have been downloaded for you because they are dependencies of mapboard (or layerboard).

### [Next Step: Vue Project Folder Setup](https://github.com/CityOfPhiladelphia/mapboard/wiki/Vue-Project-Folder-Setup)

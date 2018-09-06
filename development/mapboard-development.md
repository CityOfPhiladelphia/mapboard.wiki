### [Back To Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)

Development of mapboard is done using the [Git Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow).

Development of a site that uses mapboard (such as [Atlas](https://github.com/CityOfPhiladelphia/atlas)) sometimes requires making changes to mapboard and its City of Philadelphia dependencies ([phila-vue-comps](https://github.com/CityOfPhiladelphia/phila-vue-comps), [phila-vue-mapping](https://github.com/CityOfPhiladelphia/phila-vue-mapping), and [phila-vue-datafetch](https://github.com/CityOfPhiladelphia/phila-vue-datafetch)).  While developing Atlas you can link to those projects locally on your computer:

    yarn link @cityofphiladelphia/mapboard
    yarn link @cityofphiladelphia/phila-vue-comps
    yarn link @cityofphiladelphia/phila-vue-mapping
    yarn link @cityofphiladelphia/phila-vue-datafetch

Then, for instance, changes you make to files in the phila-vue-mapping library will run with the Atlas and mapboard projects on your computer in real time.

However, if you want to push these changes to a development site (such as atlas-dev.phila.gov) to show them to other people, you have to follow one of these processes:

### If the change is to mapboard

Using the development branch or a feature branch of mapboard:

1. Run `yarn build` to compile new files in the dist folder.
2. Commit all changes (including the files in the dist folder) to that branch of the mapboard Github repo.
3. Whatever way Atlas imports mapboard, change it to use the new mapboard commit:
    * if using a nonbundled project, in index.html use:

    <script src="//cdn.rawgit.com/CityOfPhiladelphia/mapboard/develop/dist/mapboard.js"></script>

or use the specfic commit:

    <script src="//cdn.rawgit.com/CityOfPhiladelphia/mapboard/1493903d1043ac16e83264fd3d349d02fef3c82b/dist/mapboard.js"></script>



    * if using a bundled project, in package.json use:

    "dependencies": {
      "@cityofphiladelphia/mapboard": "https://github.com/CityOfPhiladelphia/mapboard#1493903d1043ac16e83264fd3d349d02fef3c82b",


### If the change is to a City of Philadelphia dependency of mapboard


1.  * Release a new patch or version of the dependency (such as [@cityofphiladelphia/phila-vue-mapping](https://www.npmjs.com/package/@cityofphiladelphia/phila-vue-mapping)) in npmjs.com.
    * Set a mapboard branch (master, develop, or a feature branch) to use that release.


2.  * Run `yarn build` on the dependency library (such as phila-vue-mapping) to compile new files in the dist folder.
    * Commit all changes (including the files in the dist folder) to the the dependency's Github repo (such as [phila-vue-mapping](https://github.com/CityOfPhiladelphia/phila-vue-mapping))
    * Set a mapboard branch (develop or a feature branch only) to use that commit.  Note - never do this in the master branch of mapboard.

So the mapboard master branch `package.json` will always look like this:

    "dependencies": {
      "@cityofphiladelphia/phila-vue-comps": "1.0.4",
      "@cityofphiladelphia/phila-vue-datafetch": "0.0.10",
      "@cityofphiladelphia/phila-vue-mapping": "1.0.5",
      ...

But the mapboard develop branch `package.json` may look like this:

    "dependencies": {
      "@cityofphiladelphia/phila-vue-comps": "1.0.4",
      "@cityofphiladelphia/phila-vue-datafetch": "0.0.10",
      "@cityofphiladelphia/phila-vue-mapping": "https://github.com/CityOfPhiladelphia/phila-vue-mapping#6f4e26ea8136d8c931381958264c132bba73dd30",
      ...

This allows us to less frequently release patches and versions of the dependency libraries.

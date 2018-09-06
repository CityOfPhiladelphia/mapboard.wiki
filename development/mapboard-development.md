### [Back To Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)

Development of mapboard is done using the [Git Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow).

This is complicated by the fact that mapboard uses other currently evolving City of Philadelphia libraries as dependencies, such as [phila-vue-comps](https://github.com/CityOfPhiladelphia/phila-vue-comps) and [phila-vue-mapping](https://github.com/CityOfPhiladelphia/phila-vue-mapping).  While developing you can `yarn link` between the projects on your computer, and then changes you make to files in the phila-vue-mapping library will run with the mapboard project on your computer.

However, if you want to push these changes to a development site to show them to other people, you have to either:

1.  * Release a new patch or version of the dependency (such as [@cityofphiladelphia/phila-vue-mapping](https://www.npmjs.com/package/@cityofphiladelphia/phila-vue-mapping)) in npmjs.com.
    * Set a mapboard branch (master, develop, or a feature branch) to use that release.


2.  * Run `yarn build` on the dependency (such as phila-vue-mapping) to compile new files in the dist folder.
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

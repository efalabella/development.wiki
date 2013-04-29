* **TB**: Twitter Bootstrap
* **CTB**: Custom Twitter Bootstrap

# Introduction
The sharing strategy is a **Custom [Twitter Bootstrap](http://twitter.github.io/bootstrap/)** library. The TB library was forked and customised with:
* Brand colors and styles of BTR
* Fonts
* Custom components
* Reusable mixins

CTB allows to use the original TB components but also has its own custom components (e.g. [an Aside component](http://matiasalvarez87.github.io/bootstrap/custom-base-css.html#aside)).

Main benefits of using this approach:
* TB is an industry standard to create fresh UIs
* Extensively tested across modern browsers
* Clear and good documentation (with examples).
* TB has a well defined development process (unit testing, building, documentation, and so on). CTB make the most out of this development process.

## Client Applications
The less structure of each client application should be the following:
* **CTB library** (shared library)
* CTB customisation (project specific): Minor overrides of the CTB library. For example overrides a margin top property for a specific component.
* Project pages (project specific): Less file/s for a specific page.

## Documentation Page
The CTB project uses the same documentation mechanism as TB. The custom components have their own documentation and examples of how to use them.
The documentation is published in: [http://matiasalvarez87.github.io/bootstrap](http://matiasalvarez87.github.io/bootstrap)

## Install CTB
Any project can install the CTB library with [bower](http://twitter.github.io/bower/) (a package manager for the web). Bower allows to add any web dependency, targeting to a specific github project (only tagged versions).

### Steps to add the custom library
1. Install bower with npm (as global): **npm install -g bower**
1. Install the dependency with bower: **bower install -f git@github.com:matiasalvarez87/bootstrap.git#v0.0.2**

The last step should add the components folder with the 'bootstrap' and 'jquery' dependencies.

## Usage
Once the CTB library was installed, it's ready to be used. There is an example project that uses the library: https://github.com/matiasalvarez87/custom-bootstrap-test

The best approach is to add the bootstrap.less and responsive.less dependencies. This allows to the application to reuse less variables and mixins defined in the base and custom libraries.

```
    <!-- Bootstrap -->
    <link rel="stylesheet/less" type="text/css" href="components/bootstrap/less/bootstrap.less" />
    <link rel="stylesheet/less" type="text/css" href="components/bootstrap/less/responsive.less" />

    <!-- Less Compiler -->
    <script src="less-1.3.3.min.js" type="text/javascript"></script>
```



# Custom Twitter Bootstrap (CTB) Development

## Project Structure
The project structure and development process is defined on the original [TB repo](https://github.com/twitter/bootstrap).

In order to avoid many upgrade conflicts, all the library code changes are located in the less/custom folder.

* less-custom: Holds the custom less components developed for the Host Tools and BTR projects.
* less-custom/variables.less: Overrides some default variable values.
* bootstrap.less: Original file that has all the Bootstrap dependencies. All the custom less files are imported here.

```
    @import "variables.less";
    @import "custom/variables.less"; // Overrides variables in order to not change the previous file
```

Also some documentation files were created to demonstrate how the custom components are used. But this is a minor change only to use the documentation system that TB uses.

## CTB Development
When all the code changes are finished, these are the steps to publish the new version:

### How to publish the new version

1. In the root folder run command 'make'
1. Update the version number in the component.json file.
1. Commit and push the code.
1. Create the new tag version (see next entry).

(Optional to update the online documentation)

1. Copy all the contents of the documentation folder.
1. Switch to the gh-pages branch.
1. Paste the contents and push the changes.
1. (Online documentation should be updated in some minutes)

**NOTE: All this steps to update the gh-pages documentation were automatised using a bash script: https://github.com/matiasalvarez87/bootstrap/blob/master/CTB-update-gh-pages.sh**

Now, the new version is ready to be used in any project. Just install the new version or update the bower manifest file.

### Tagging versions
Git aliases created to ease the library tagging.
Using any text editor, edit the .gitconfig file (on MAC _nano ~/.gitconfig_) and add the following entries:

```
[alias]
        tag-remove = "!f() { git tag -d $1 && git push origin :refs/tags/$1; }; f"
        tag-add = "!f() { git tag -a $1 -m \\"$2\\" && git push origin $1; }; f"
```

* To create and push a new tag: **_git tag-add v0.0.0 "Comment"_** It follows the [SemVer](http://semver.org/) specification.
* To remove a specific tag on the repository: **_tag-remove v0.0.0_**

## Twitter Bootstrap Upgrade Strategy
To keep the CTB project updated with the lastest TB version, it's important to have the TB [Roadmap](https://github.com/twitter/bootstrap/wiki/Roadmap) in mind.

Any TB upgrade is not a simple task (even without using a custom build). Also is important to mention that if we have **several projects using TB**, when a new version is released **each project have to upgrade the library separately**. Which involves more work.

With the CTB this process is not avoided but is simplified.

* Evaluate if the upgrade makes sense. Which are the new components, improvements.
* Based on the TB changelog, evaluate if the client applications really need the new version.
* All the UI components should be tested on the CTB project.
* All the client code should be tested.



# BTR Refactor Strategy
To be defined...
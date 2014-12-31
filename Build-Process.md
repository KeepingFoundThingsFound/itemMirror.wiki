[Setup](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/Setup)
=====

In order to work on ItemMirror, you first need to install all of the necessary build tools. This process is (mostly) automated.

1. Clone the github repository using your tool of choice
2. Install NPM
3. Install grunt with `npm install -g grunt`
4. From the root directory of the repository execute `npm install`

This will allow you to immediately get started in developing ItemMirror.

# Working with [Grunt](gruntjs.com)
Grunt is a build tool that simplifies the process of developing the library by automating common tasks. Grunt uses all of the following tools in the build process:

## [JSHint](http://www.jshint.com/docs/)
JSHint is a javascript linting library. What it does is scans any written javascript code, and then reports back any problems with that code. The definition of "problem" can vary from project to project, but for ItemMirror, it enforces all of the following:
* non-optional semicolons
* Regular indentation
* Standardized naming conventions
* "use strict"

It's important to use a linting tool on javascript especially, because it's quite easy to introduce bugs in code with bad style habits. Before making any commits, be sure to lint the code first!

## [YUIDoc](http://yui.github.io/yuidoc/)
Not to be confused with YUI(https://yuilibrary.com/), YUIDoc is a part of YUI that acts as a documentation generator. YUIDoc allows us to write documentation directly within the code, and then parses that into publishable HTML. YUIDoc allows for easy to access documentation that's always up to date, because if any code changes, then the documentation for that code should change along with it. The latest API docs should be generated as HTML in the folder `./documentation`. Run `grunt document` just to make sure everything is up to date first.

## [Requirejs](http://requirejs.org/) and [Almond](https://github.com/jrburke/almond)
Requirejs is a necessary part of any large scale javascript application. Ordinary languages allow developers to define different functionality and organize it between files; but not javascipt. Requirejs allows javascript to be defined in separate modules, and then combined together in the end to create one publishable library. In ItemMirror, all of modules are located in `./scripts`.

However, Requirejs can also be quite difficult to learn to use. While it's certainly helpful for organizing ItemMirror, it forces client applications to use Requirejs. For that reason, we use Almond as a way to eliminate Requirejs for clients, but allow us to use it for organization. Almond is a self-contained AMD library that's used as part of the Requirejs optimizer to make ItemMirror dependency-free.

It makes ItemMirror act as an AMD module, or injects it into the global scope depending on whether an AMD loader is available. This ensures the best of both worlds, and is what many standard libraries (e.g. jQuery) do to ensure that a library is accessible and meets the needs of developers.

## [Uglify](http://lisperator.net/uglifyjs/)
Uglify is a minification library for javascript. It's the final part of the build process, that condenses the library into as few characters as possible in order to load faster for clients. The production library should never be used when debugging, or developing, use the dedicated development version for that.

# Running Grunt
Actually running grunt is very easy, which is precisely why it's used.

## Documentation
Running `grunt document` will perform linting with JSHint and then generate documents automatically with YUIDoc. All documentation can be found in the folder `./documentation`. To view the documentation, open up the folder, and then open up the index.html file with your web browser of choice.

Documentation can be published with another grunt task, gh-pages. This will take whatever current documentation is present in the documentation folder and publish it to gh-pages. Because it will be made public, ensure any sensitive or irrelevant information is removed before publishing.

## Building The Library
Running `grunt` will perform the above, and additionally will use require.js to combine all of the modules together, and finally call uglify to produce a minified production libary. The files produced are:
* `./build/ItemMirror.dev.js`
* `./bulid/ItemMirror.min.js`

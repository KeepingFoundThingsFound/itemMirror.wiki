In order to begin developing itemMirror you first need to get the code and install the tools to produce it. This page will go through all of the steps necessary on each platform.

# Retrieving the Source Code

## As an NPM Module
ItemMirror is a [CommonJS module](https://0fps.net/2013/01/22/commonjs-why-and-how/), so you can use gulp, webpack, browserify, etc and use it as a dependency by structuring your application as an NPM package. This means all you need to install ItemMirror in your project is `npm install -S keepingFoundThingsFound/itemMirror`. The latest and most stable version of the library will be pull here from github (eventually we will have an NPM package).

## As an all-in-one Script
Don't want to deal with dependencies and NodeJS tooling? No problem, just use `dist/item-mirror.(min.)js`. This is a version of ItemMirror that you can just stick in a `<script>` tag and it will work. Keep in mind that it may be less efficient if you are using external libraries (i.e. [lodash](https://lodash.com/)) because the dependencies will get loaded twice instead of once.

## Get Git
Install git for you're local machine if it's not installed
- For Windows: Install [Sourcetree](http://sourcetreeapp.com/), a powerful git GUI client
- For Macs: Git is typically installed by default, check by executing `git` in a terminal. If it isn't then [follow this guide](http://burnedpixel.com/blog/setting-up-git-and-github-on-your-mac/).
- For Linux: It is highly likely that git is already installed, but if not, then use the package manager to install it. For debian based distributions, this is `sudo apt-get install git`.

Once the client is installed clone the itemMirror repository for your machine. The URI is https://github.com/KeepingFoundThingsFound/itemMirror.git. Cloning will create a new directory called `itemMirror`.

# Node and NPM
1. Install [Nodejs](nodejs.org) for your machine
2. During the installation of node, make sure that it also changes the PATH environment variable. This makes it so that the `npm` and `node` commands can be run from the command line.
3. Test that npm and nodejs were both correctly installed by calling both commands from the command line.
4. Execute `npm -v` and you should get the version of npm installed on your machine, for instance `1.4.14`
5. Execute `node -v` and you should get the version of nodejs installed on your machine, for instance `v0.10.29`

# Install Local Utilities
From the command line, navigate to the git repository that you cloned earlier. On Windows, you can go to the directory in Windows Explorer, click on file, then open up a command prompt in that directory.

For Mac or Linux machines, just navigate to the directory in the terminal.

When you have navigated to the directory inside of your machine's terminal, you need to execute the following:

```
npm install
````

This causes npm to go and install everything that needed for the build and test process.

To run the tests, or any other scripts just execute the scripts

## test

```
npm run test
```

This will run all of the mocha tests. These should all pass on the master branch, but no guarantees anywhere else!

## build

```
npm run build
```

This builds the library so that it can be imported elsewhere. ItemMirror is written is ES6, and so babel is used to transpile it down into ES5 for compatability in browsers. This also compiles the self-bundled version.
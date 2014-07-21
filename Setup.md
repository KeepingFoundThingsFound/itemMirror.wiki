In order to begin developing itemMirror you first need to get the code and install the tools to produce it. This page will go through all of the steps necessary on each platform.

# Retrieving the Source Code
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

# Grunt
Grunt is used for the [build process](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/Build-Process) and works best if installed globally. Go to the command line and from there execute the following:

```
npm install -g grunt-cli
```

The `-g` flag installs grunt globally on your machine so that you can call it anywhere. It's not a part of node, but a completely independent program. Make sure that grunt installed correctly by executing `grunt -v` from the command line. It should output the version installed.

# Install Local Utilities
From the command line, navigate to the git repository that you cloned earlier. On Windows, you can go to the directory in Windows Explorer, click on file, then open up a command prompt in that directory.

For Mac or Linux machines, just navigate to the directory in the terminal.

When you have navigated to the directory inside of your machine's terminal, you need to execute the following:

```
npm install
````

This causes npm to go and install everything that needed for the [build process](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/Build-Process) in a new local directory called `node_modules`.

Finally from that same directory, execute `grunt`. This should output something like the following

```
Running "jshint:files" (jshint) task
>> 4 files lint free.

Running "yuidoc:compile" (yuidoc) task
Start YUIDoc compile...
Scanning: ./scripts
Output: ./documentation
YUIDoc compile completed in 0.57 seconds

Running "requirejs:compile" (requirejs) task

Running "uglify:my_target" (uglify) task
File ./build/ItemMirror.min.js created: 193.15 kB → 59.08 kB

Done, without errors.
```
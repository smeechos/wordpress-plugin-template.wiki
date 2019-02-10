These instructions will get you a copy of the project up and running on your local machine for development and testing purposes. 

If you're already familiar with this template and have used it in the past, then feel free to just download the files and continue with what works for you. For everyone else, reading the below may be helpful.

### Prerequisites

What things you need to install the software and how to install them:

```
NPM - Dependency Management
Gulp - Task Runner
Local WordPress Development Environment
```

I will not go over how to get NPM, Gulp, or a local WordPress environment setup on your machine. However, both NPM and Gulp have great documentation on how to install and use their tools:
* [Installing NPM](https://www.npmjs.com/get-npm)
* [Getting Started With Gulp](https://gulpjs.com/docs/en/getting-started/quick-start)

There are many options for local WordPress development for various reason, so any will do. Here are just a few popular options (there are plenty of resources and tutorials out there for setting up any of these):
* [Local By Flywheel](https://local.getflywheel.com/)
* [Lando](https://docs.devwithlando.io/tutorials/wordpress.html)
* [MAMP](https://www.mamp.info/en/)
* [VCCW](http://vccw.cc/)
* [XAMP](https://www.apachefriends.org/index.html)

### Installing

**Step One**

The first step is to get a copy of the files. You can put these files anywhere on your computer, but it should be somewhere you'll easily be able to access them (for this example we'll use the desktop). Open up the terminal, and execute the following commands:

```
1) cd ~/Desktop
2) git clone https://github.com/smeechos/wordpress-plugin-template.git
```
This will place a local copy of this repo on the desktop.

**Step Two**
Open up a new Finder window, and open the folder that was just cloned onto the desktop. You'll want to copy the set of files that are highlighted in blue on the image to the left, and move them to the plugins directory in your local WordPress environment. In this example, we'll be moving the necessary files into a new plugin directory called `my-plugin`:



End with an example of getting some data out of the system or using it for a little demo
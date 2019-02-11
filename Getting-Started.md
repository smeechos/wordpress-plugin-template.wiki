These instructions will get you a copy of the project up and running on your local machine for development and testing purposes. 

If you're already familiar with this template and have used it in the past, then feel free to just download the files and continue with what works for you. For everyone else, reading the below may be helpful.

# Prerequisites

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

# Installing

## Step One

The first step is to get a copy of the files. You can put these files anywhere on your computer, but it should be somewhere you'll easily be able to access them (for this example we'll use the desktop). Open up the terminal, and execute the following commands:

```
1) cd ~/Desktop
2) git clone https://github.com/smeechos/wordpress-plugin-template.git
```
This will place a local copy of this repo on the desktop.

## Step Two

Open up a new Finder window, and open the folder that was just cloned onto the desktop. You'll want to copy the set of files that are highlighted in blue on the left, and move them to the plugins directory in your local WordPress environment. In this example, we'll be moving the necessary files into a new plugin directory called `my-plugin`:

![](https://github.com/smeechos/wordpress-plugin-template/blob/master/images/plugin-directory-move.png)

As stated in the image above, only copy the highlighted files on the left to the plugin directory on the right. You definitely **do not** want to copy the `.git` directory or the `.gitignore` file, as they are specific to this repository, and in plugin development, it is very common to store a plugin in its own repository, and therefore would have its own `.git` directory and `.gitignore` file.

The `image` directory is there for images related to this repository for our documentation purposes. Your plugin can still of course use an `images` directory for its own purposes, I just wanted to make the distinction clear and why we aren't copying the directory in this example.

## Step Three

Now that you've got the plugin template in the right location, you'll need to bring in the plugin's dependencies for local development. Before we do that, you should update the `package.json` file included to cater to your plugin. The following properties should get updated:

| Property | Value |
| ----------------- | ----------------- |
| name | The name of your plugin (e.g. my-plugin). |
| version | The version will be 1.0.0 and it should only be updated after the first version changes. [Semantic Versioning](https://semver.org/) is a popular method of versioning software and is recommended. |
| description | A useful description of the plugin. |
| repository | If your plugin is stored in a repository, you should update these fields, otherwise you can just remove it. |
| author | The author of the plugin. |
| license | The license you choose for the plugin (most WordPress plugins are released under the GPL, which is the same license that WordPress itself uses). |
| bugs | A link to where bugs for your plugin can be found. Feel free to remove this if you're unsure. |
| homepage | A homepage for your plugin. Feel free to remove this if you're unsure. |

![](https://github.com/smeechos/wordpress-plugin-template/blob/master/images/package-json.png)

As stated in the above image, leave the `devDependencies` section alone, unless you have a solid understanding of this file, what it does, and you're comfortable modifying it.

You'll want to `cd` into the plugin's root (where the Gulp file is located - `gulpfile.js`), and run the following command:

```
npm install
```

This will bring in all the dependencies we need for our plugin development (Gulp).

## Step Four

Several things need to be renamed to be unique to your plugin. For each **Item To Change**, change all instances of it within the plugin files.

### Plugin Header

This section tells WordPress some basic information regarding your plugin. This can be found in the main plugin file, `/wordpress-plugin-template.php`. Each item in the below screenshot should be changed to what you feel works for your plugin. For more information about the plugin header, please refer to the [WordPress documentation](https://developer.wordpress.org/plugins/plugin-basics/header-requirements/).

![](https://github.com/smeechos/wordpress-plugin-template/blob/master/images/plugin-header.png)

### File: /wordpress-plugin-template.php

This is the main plugin file, and this should match the plugin directory name that you chose when moving the files (in this example, the directory was `/my-plugin`, so the file name is `my-plugin.php`.

**Item To Change**

The file name itself, `/wordpress-plugin-template.php`.

**New Value**

`/my-plugin.php`

### Class Attribute: $plugin_name

This is the text to be displayed in the title tags of the page when the menu is selected.

**Item To Change**

The `$plugin_name` property of the `WP_Plugin_Template_Admin_Settings` class.

**New Value**

Your plugin's name (e.g. 'My Plugin').

### Class Attribute: $plugin_menu

The text that will display in the sidebar for your plugin in the WordPress admin.

**Item To Change**

The `$plugin_menu` property of the `WP_Plugin_Template_Admin_Settings` class.

**New Value**

Your plugin's name (e.g. 'My Plugin').

### Class Name: `WP_Plugin_Template_Admin_Settings`

This is the class responsible for setting up the plugin settings. The `_Admin_Settings` part is fine, but the front should be unique to your plugin. In our example, it would be `My_Plugin_Admin_Settings. This can be found in `/my-plugin/includes/class-admin-settings.php`.

**Item To Change**

The class `WP_Plugin_Template_Admin_Settings`.

**New Value**

`Your_Plugin_Name_Admin Settings`.

### Class Name: `WP_Plugin_Template_Load_Assets`

This is the class that is responsible for loading the necessary assets for the plugin (CSS & JS).The `_Load_Assets` part is fine, but the front should be unique to your plugin. In our example, it would be `My_Plugin_Load_Assets. This can be found in `/my-plugin/includes/class-load-assets.php`.

**Item To Change**

The class `WP_Plugin_Template_Load_Assets`.

**New Value**

`Your_Plugin_Name_Load_Assets`

### Function Prefixes

Most of the functions are prefix with `wpplugintemplate_`, `wpplugintemplate_example_section_display()` for example. While this is fine, it is recommended that you update all functions' prefixes to something more custom. 

**Item To Change**

The `wpplugintemplate_` prefix for all functions that have it.

**New Value**

You should use the sam value that you are using in the `Text Domain` field in the plugin header (see the first item in step four). In our example, it would be `mypluginname`, and an example function could look like this: `mypluginname_example_section_display()`.

### Constant: `PLUGIN_ROOT_DIR`

Sets the plugin root directory. This is used throughout the plugin to help include files properly.

**Item to Change**

The constant name `PLUGIN_ROOT_DIR`.

**New Value**

I'd suggest prefixing this constant (e.g. `MY_PLUGIN_PLUGIN_ROOT_DIR`).

### Constant: `PLUGIN_BASE_NAME`

Sets the plugin base name. This is used to with a hook to add a link to the plugin settings page from WordPress' main plugin overview page within the admin.

**Item to Change**

The constant name `PLUGIN_BASE_NAME`.

**New Value**

I'd suggest prefixing this constant (e.g. `MY_PLUGIN_PLUGIN_BASE_NAME`).

### Constant: `PLUGIN_URL`

Sets the plugin root directory URL. This is used to help enqueue CSS and JS properly.

**Item to Change**

The constant name `PLUGIN_URL`.

**New Value**

I'd suggest prefixing this constant (e.g. `MY_PLUGIN_PLUGIN_URL`).

### Constant: `PLUGIN_SLUG_NAME`

This is used in many places throughout the plugin. Feel free to change anything if you feel you may need something more specific for your plugin.

**Item to Change**

The constant name `PLUGIN_SLUG_NAME`, and its value.

**New Value**

I'd suggest prefixing this constant (e.g. `MY_PLUGIN_PLUGIN_SLUG_NAME`). Remember to also change the value, which should match the value you put in the `Text Domain` field in the plugin header (see the first item in step four).

## Step Five

After following each of the above steps, everything should be working properly. To confirm, we'll test Gulp to make sure its installed and working, and we'll activate the plugin to see our basic settings page.

**Testing Gulp**

To test that it works correctly, you must `cd` into the directory that has the Gulp file (`gulpfile.js`). From there, run the `gulp` command, and if installed correctly, you should see the following output:

![](https://github.com/smeechos/wordpress-plugin-template/blob/master/images/gulp-test.png)

**Activating the Plugin**

We just want to confirm we can activate the plugin, view our settings page, and save a value.

![](https://github.com/smeechos/wordpress-plugin-template/blob/master/images/plugin-page.png)

![](https://github.com/smeechos/wordpress-plugin-template/blob/master/images/plugin-settings-page.png)

![](https://github.com/smeechos/wordpress-plugin-template/blob/master/images/plugin-settings-saved.png)

That's it! You should be free from here to begin customizing and build a great new plugin! For more information, please refer to the rest of the documentation.
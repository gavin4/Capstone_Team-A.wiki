**Note that this guide is targeted towards linux installations and may not apply to Windows/OSX.**

## Installation
1. Download the [open-source implementation for Qt Creator here](https://www.qt.io/download).
2. You may need to set the script to executable with `chmod +x qt-unified-linux-x64-3.0.5-online.run`. (Or whatever version you downloaded.)
3. Run the installation with `./qt-unified-linux-x64-3.0.5-online.run`.
4. When prompted to create an account, you can just press `Skip` at the bottom to continue without providing any details.
5. When prompted for components, feel free to "Deselect All" to avoid installing any Qt frameworks. This will allow you to install just the IDE.
6. Continue selecting default options to install Qt Creator.

## Project Import
1. Open Qt Creator. Select `New Project` on the welcome screen.
2. Choose `Import Project->Import Existing Project`
3. When asked for a location, choose the top-level mozilla-central directory. 
4. When selecting which files to add, I don't recommend going through the list (spoiler: it's *a lot of files*). Instead, it may just be helpful to add the following to your filter list: `*.build; *.idl; *.js; *.py; *.conf; *.ini`
5. Give it a name, press next a few more times, and your editor is set up to browse mozilla-central!

Take advantage of some of the great features of Qt Creator:
* Press `ctrl-k` to search through the entire list of source files to quickly jump around. 
* Press `F4` in any file to jump between the header file and source file for that class.
* Right click on any symbol, method, or class to jump to the implementation of definition, or to find all usages of that symbol.
* Take advantage of the robust refactoring features (right click on a symbol, select refactor, and it will intelligently walk you through a safe renaming procedure.)

**Note:** that it may be useful to disable clang static analysis, since it will generate quite a lot of warnings due to the ridiculous size of the project. This is found in "Help->Manage Plugins":

![Disable Clang Qt](https://i.imgur.com/Y5sscVW.png)

## Configuration with Mach to build mozilla-central.
1. Once your project is loaded, click on the wrench icon [Projects] in the left toolbar to set up the build and run settings.
2. Delete the existing step for building with make and add a custom step to use mach (in the top level directory) with the argument `build`, like so:

![Setting Up Qt to Build Mozilla](https://i.imgur.com/FMFPJvb.png)

3. Now press `ctrl-b`, or use the hammer button in the bottom left, and you will build (or rebuild) mozilla-central in the IDE. You can see the output of this in the Compile Output tab at the bottom of the screen.

## Running Tests
1. Just like above, modify the `Run` step (instead of the build step) in the same area of the settings, adding a custom target using `mach` with the `test filewatcher` argument like so:

![Running Tests](https://i.imgur.com/x9sFJiY.png)

2. Now all you have to do to run tests is press `ctrl-r`, or use the giant green arrow in the bottom left. You'll see the test results in the "Application Output" pane. 
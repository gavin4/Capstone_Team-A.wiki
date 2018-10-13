**Note that this guide is targeted towards linux installations and may not apply to Windows/OSX.**

## Installation
1. Download the [open-source implementation for Qt Creator here](https://www.qt.io/download).
2. You may need to set the script to executable with `chmod +x qt-unified-linux-x64-3.0.5-online.run`. (Or whatever version you downloaded.)
3. Run the installation with `./qt-unified-linux-x64-3.0.5-online.run`.
4. When prompted to create an account, you can just press `Skip` at the bottom to continue without providing any details.
5. When prompted for components, feel free to "Deselect All" to avoid installing any Qt frameworks. This will allow you to install just the IDE.
6. Continue selecting default options to install Qt Creator.

## Configuration with Mach to build mozilla-central.
1. todo (but you can also just type `./mach build` to build mozilla-central)

## Running Your Newly-Built Firefox
1. todo (but you can also just type `./mach run` in your built mozilla-central directory to run it!)

## Running Tests
1. todo (but you can also just type `./mach test filewatcher` in your built mozilla-central directory to run it!)

This page will explain how to build Miam-Player on a clean [Ubuntu](http://www.ubuntu.com/) 14.04 (64-bit).

## Clone the repository
On a perfectly clean Ubuntu, [git](http://en.wikipedia.org/wiki/Git_%28software%29) is not installed, so the first thing to do is:

`sudo apt-get install git`

Get the sources:

`git clone https://github.com/MBach/Miam-Player`

Download and install Qt : http://qt-project.org/downloads. 

* `cd Downloads/`
* `chmod +x qt-opensource-linux-x64-1.5.0-2-online.run`
* `./qt-opensource-linux-x64-1.5.0-2-online.run` (Next, Next, Next, you see? You can uncheck Android prebuilt components however)

Miam-Player has one external dependency: [TagLib](http://taglib.github.io/). Unlinke Windows environments, no precompiled library is provided in this repository. You will have to compile it manually or to install throught you favorite package manager.

## Requirements: Taglib
You have two options to set up this shared library. If you omit this step, the final linking after compiler Miam-Player will failed.

### 1. Installing dependency with Synaptic
Once again, Synaptic is not included by default:

`sudo apt-get install synaptic`

`sudo synaptic` (required to be able to commit changes to your system)

Search for `libtag1-dev`, `g++`, and `libglu1-mesa-dev` then apply changes.

### 2. Alternative: Compiling manually
Taglib sources are included in this repository but it might changes over time. To compile Taglib, you need to have an extra tool: [CMake](http://www.cmake.org/).

`sudo apt-get install cmake` and a nice graphical tool `sudo apt-get install cmake-qt-gui`

A compiler can be helpful: `sudo apt-get install g++`. **Warning:** the next package will be required too after compiling and before the final linking. So you should install it right now.

`sudo apt-get install libglu1-mesa-dev`

Get the sources: 

`git clone https://github.com/taglib/taglib`

Switch to the last stable release:

`cd taglib`

`git checkout tags/v1.9.1`

Next steps are pretty strait forward. Launch the GUI in sudo mode. Binairies will be built in `/usr/local/bin`. Type **Release** in the field CMAKE_BUILD_TYPE. Once you have generated the final Makefile, go in `/usr/local/bin`, build & install the library:

`sudo make` and `sudo make install`

## Set up Qt Creator

Open the MiamProject.pro file in `~/Miam-Player/code/MiamProject.pro`. Create and select the folder `~/Miam-Player-build-x64` for building.

Click on the green icon **Execute**. It should be quite simple now: the compiler should build, link and execute the player. _True story bro_

## It's not working!
Let's assume that Miam-Player is launching, and you could add folders to your library. Unfortunately, when you double click on every file in your current playlist, nothing is happening. You can see in the console the following message:

`Warning: "No decoder available for type 'audio/mpeg' « audio/mpeg, mpegversion=(int)1, mpegaudioversion=(int)1, layer=(int)3, rate=(int)44100, channels=(int)2, parsed=(boolean)true »." `

This is happening when you don't have installed a proper decoder. On a clean Ubuntu, it might happen if you didn't enable MP3 support during installation process. More over, you probably don't have any output in other audio players, not just for Miam-Player.

To fix it, in synaptic, you need to install `gstreamer0.10-fluendo-mp3`

This page will explain how to build Miam-Player on Windows with Qt Creator.

First, download and install Qt : http://qt-project.org/downloads. Choose a release built with MSVC 2013 because TagLib was built with it (the final software is way faster than MinGW, and lots of audio functionalities are not working (it might change in the future)).

Miam-Player has one external dependency: [TagLib](http://taglib.github.io/). When you have cloned this project, the taglib library was precompiled for both 32 and 64 bits releases of Windows.

You don't need to compile it. But you can if you want to.
## Set up Qt Creator

Open the MiamProject.pro file in _[PATH]\Miam-Player\code\MiamProject.pro_. Depending on what release of Qt you have downloaded, you should have an existing kit in the options → "Compile & Execute".

[Optionnal]

It's possible to add another one if you want to build for both 32 and 64 bits. 

To do so, you have to download another time Qt Framework (32 bit if you have previously installed the 64 bit ...). Then install it in another directory, copy / paste the folder "msvc2013" next to "C:\Qt\Qt5.3.0\5.3\msvc2013_64"

[/Optionnal]

If you have cloned Miam-Player to "C:\dev\Miam-Player", you can select the folder "C:\dev\Miam-Player-build-x64" for building.

Click on the green icon "Execute". It should be straitforward: the compiler should build, link and execute the player. _True story bro_
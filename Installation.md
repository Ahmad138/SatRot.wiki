# Installation
The following steps show how to install all the software and the packages required.
## Installing Qt
Download the source from [Qt Downloading](https://www.qt.io/download-open-source#section-2) for the offline source to which its better because it downloads all the packages with it, not like the online version

### Install
Then install the program and running it from the downloaded folder using the following command for the permission

    chmod +x qt-opensource-linux-x64-5.7.0.run
    ./qt-opensource-linux-x64-5.7.0.run

### Install g++
Now install g++

    sudo apt-get install build-essential

### Install configuration library 

    sudo apt-get install libfontconfig1

### Install the OpenGl libraries

    sudo apt-get install mesa-common-dev

The above command doesn't work with the recent Ubuntu versions. therefore an additional package needs to be installed using the following command:

    sudo apt-get install libglu1-mesa-dev -y
    
P.s. This step is not necessary if the ubuntu version is not recent.


## Installing qt5-qmake 

Qt 5 qmake Makefiles generation tool and this is how to install it:

First by run update command to update the package repositories

    `sudo apt-get update -y`

Then run the installation command with -y flag for quick installation for the packages

    sudo apt-get install -y qt5-qmake


### Installing QtWebEngine

To install QtWebEngine could follow the instructions on those sites it depends on ubuntu version

 1. [QtWebEngine](https://wiki.qt.io/QtWebEngine/How_to_Try)
 2. [QtWebEngine-2](https://ubuntu.pkgs.org/18.04/ubuntu-universe-amd64/qtwebengine5-dev_5.9.5+dfsg-0ubuntu2_amd64.deb.html)



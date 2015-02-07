To use the oxygine-framework in either an Ubuntu VM or on ix there are several things that need to be installed:

* SDL2 (libsdl2-2.0 libsdl2-dev)
* curl library (libcurl4-gnutls-dev)
* other oxygine dependencies (libjpeg8-dev zlib1g-dev libpng12-dev cmake)
* OpenGL (freeglut3)
* other useful tools (git curl)

If you want to work in a VM you need to download [Ubuntu Desktop](http://www.ubuntu.com/download) and [Virtualbox](https://www.virtualbox.org/wiki/Downloads). After the downloads complete, install Virtualbox, launch it, create a new VM, start it, and select the Ubuntu ISO you downloaded. Ubuntu will offer to let you run from the ISO, but I chose to install so I wouldn't have to set it up again every time.

Here are the commands I used to setup a fresh VM-based Ubuntu 14.04 Desktop install:

`sudo apt-get update`

`sudo apt-get upgrade`

`sudo apt-get install git vim curl cmake libsdl2-2.0 libsdl2-dev libcurl4-gnutls-dev libjpeg8-dev zlib1g-dev libpng12-dev freeglut3`

After installing all these dependencies, download the [oxygine-framework](http://oxygine.org/download.php). You can put it anywhere you want. Navigate to one of the demo projects, then to the proj.cmake directory. You have to modify the permissions on the run.sh file with `chmod 755 run.sh` to make it executable. Then `./run.sh` should get the project up and running.

To run the project on ix you first need to connect in a way that forwards any video dependent operations to your local machine. Fortunately, Apple includes XQuartz in Mac OS X by default. You only need to access ix using `ssh -X`. Then when you `./run.sh` the window should open on your local machine.
# Installation Guide
This page is designed to offer a full in-depth guide into the installation of the PawPulse software for your Raspberry Pi. This guide will cover the following:
* Prerequisites
* Cloning the PawPulse Repository
* Required Libraries
* Building PawPulse Executable Files
* Running the Software

## Prerequisites 
#### Operating System
The PawPulse software was designed using a Raspberry Pi 3 Model B, and has been optimized to perform on this platform. It is possible that the software can run on a different Raspberry Pi model, however no such testing has been done.

#### cmake
In order to use this software, this GitHub repository as well as several libraries must be installed on the Raspberry Pi. Both the ADS1*15 and Fir1 libraries will be installed using cmake. Instructions for installing cmake on the Raspberry Pi can be found [here](https://cmake.org/install/).

#### SSH
To make sure that you can access your RPi while the hardware is attached to your dog we recommend setting up SSH through your local network. This is not required for software installation however is required if you wish to use our software with the hardware mounted on your dog (unless you plan to plug a monitor and keyboard into your RPi while it is mounted on your dog or have another means of accessing the RPi remotely). An in-depth guide into accessing your RPi through your home network using SSH is available [here](https://medium.com/@jimip6c12/raspberry-pi-dummy-toturial-on-linux-server-ssh-and-tcp-ip-f9d966093e8d).  

#### Internet Access
To install and run the PawPulse software on your RPi you will need to have internet access.

## Cloning the PawPulse Repository
The first step is to clone the PawPulse repository to your Raspberry Pi. The method given in this section for cloning the PawPulse repository can also be used for cloning the required library repositories, more information on the required libraries is given below. 

To clone a GitHub repository click the green `Clone or Download` button on the main repository page.

![Git Clone](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/githubClone.PNG?raw=true)

Then copy the address that drops down.

![Git Address](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/githubLink.PNG?raw=true)

In your chosen directory on the Raspberry Pi terminal, type the following:
```
git clone *copied address*
```
**Note that the Github repositories of every library as well as PawPulse must be cloned in this way.**

## Required Libraries
### List of Libraries
* ADS1015  Library
* Fir1 Library
* PubNub c-core
* LSM6DS3 Library 
* WiringPi

### Installing Libraries

Clone the required library's repository into the "Libraries" folder (This is not required for "ADS1015" and "LSM6DS3" as they are already included with the PawPulse repository).

Change the directory on the RPi's terminal to the folder containing the library's "LibraryName.h" and "LibraryName.cpp" files and run the following code (This is not required for the PubNub c-core library):
```
cmake .
make
sudo make install
sudo ldconfig
```
#### ADS1015 Library
This library was adapted for C++ by [hallgrimur1471](https://github.com/hallgrimur1471/Adafruit_ADS1X15_RPi). It is used to allow the Raspberry Pi to process data received through the Analog to Digital converter from the microphone. It has been included in our repository for convenience. This library will be in the "ADS1015" folder when you clone the PawPulse repository, and therefore does not need to be cloned again.

#### Fir1 Library
The Fir1 library creates a Finite Impulse Response filter that is used to filter noise out of the heartbeat signal from the microphone. The library can be found on Bernd Porr's [Github Repository](https://github.com/berndporr/fir1).

#### LSM6DS3 Library 
This library was adapted for C++ from the SparkFun_LSM6DS3_Arduino_Library, which can be found [here](https://github.com/sparkfun/SparkFun_LSM6DS3_Arduino_Library). It is used to allow the Raspberry Pi to process data received from the accelerometer. This library will be in the "LSM6DS3" folder when you clone the PawPulse repository, and therefore does not need to be cloned in again.

#### PubNub c-core Library
The PubNub c-core library can be found on PubNub's [Github Repository](https://github.com/pubnub/c-core). To install this library navigate to the "Libraries" folder in the PawPulse repository. Clone the PubNub c-core repository into the "Libraries" folder using the same method as given in the "Cloning the PawPulse Repository" section. This library does not need to be installed, cloning is enough.

**The PubNub c-core must be cloned into the "Libraries" folder otherwise the makefile used to build the "pawpulseWebClient" executable will not be able to find the correct files** 

#### WiringPi
The WiringPi library is a way for the RPi to easily communicate with several devices and sensors. It should already be installed, however if it is not please visit the [WiringPi Website](http://wiringpi.com/download-and-install) for proper installation instructions.

## Building PawPulse Executable Files
### List of Files
With the correct libraries installed the PawPulse executable files can be made. The files that need to be made are:
* pawpulse.cpp
* pawpulseWebClient.cpp

### pawpulse.cpp
To build this file navigate to the "Software" folder. This folder should contain the following files:
* pawpulse.cpp
* CMakeLists.txt 
From the command line run the following code:
```
cmake .
make
```
A new executable file with the name "pawpulse" should now be available in the "Software" folder.

### pawpulseWebClient.cpp
To build this file navigate to the "Software" folder. This folder should contain the following files:
* pawpulseWebClient.cpp
* pawpulseWebClient.mk

From the command line run the following code:
```
make -f pawpulseWebClient.mk
```
A new executable file with the name "pawpulseWebClient" should now be available in the "Software" folder.

## Running the Software
Once the above steps have been completed, change the directory of your RPi terminal to the "Software" folder containing the "pawpulse" and "pawpulseWebClient" executable files. Then run both files in separate command lines, to do this use the following code:
```
./pawpulse
```
```
./pawpulseWebClient
```

A video demonstrating how the software should operate is available on the PawPulse youtube [channel](https://www.youtube.com/channel/UC-eADsYPdyjXFOSjoH-YVWg). A direct video link is given below:

Video Link - https://www.youtube.com/watch?v=mI9MpOQwHOM 
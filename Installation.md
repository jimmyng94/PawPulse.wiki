# Installation Guide
This page is designed to offer a full in-depth guide into the installation of the PawPulse software for your raspberry pi. This guide will cover the following:
* Prerequisites
* Cloning the PawPulse Repository
* Required Libraries
* Installing PawPulse
* Running the Software

## Prerequisites 
#### cmake
In order to use this software, this Github repository as well as several libraries must be installed on the Raspberry Pi. Both the ADS1*15 and Fir1 libraries will be installed using cmake. Instructions for installing cmake on the Raspberry Pi can be found [here](https://cmake.org/install/).

## Cloning the PawPulse Repository
The first step is to clone the PawPulse repository to your raspberry pi. To do this click the green "Clone or Download" button on the main repository page

![Git Clone](https://github.com/jimmyng94/PawPulse/blob/master/media/githubClone.PNG?raw=true)

Then copy the address that drops down 

![Git Address](https://github.com/jimmyng94/PawPulse/blob/master/media/githubLink.PNG?raw=true)

In your chosen directory on the Raspberry Pi terminal, type the following
```
git clone *copied address*
```
**Note that the Github repositories of every library as well as the PawPulse software must be installed in this way.**

## Required Libraries
### List of Libraries
* ADS1*15  Library
* Fir1 Library
* PubNub c-core
* SparkFun blah Library 
* WiringPi

### Installing Libraries
#### ADS1015 Library
This library was adapted for C++ from the [](). ??? 

#### Fir1 Library
The Fir1 library creates a Finite Impulse Response filter that is used to filter noise out of the heartbeat signal from the microphone. The library can be found on Bernd Porr's [Github Repository](https://github.com/berndporr/fir1).

#### SparkFun blah Library 
This library was adapted for C++ from ???

#### PubNub c-core Library
The PubNub c-core library can be found on PubNub's [Github Repository](https://github.com/pubnub/c-core). To install this library navigate to the webClient folder in the PawPulse repository, this should be cloned onto your pi _(If not follow the instructions given [here](#Cloning-the-PawPulse-Repository))_. Clone the PubNub c-core repository into the webClient folder using the same method as given in the "Cloning the PawPulse Repository" section.

**The PubNub c-core must be cloned into the webClient folder otherwise the makefile used to build the sendDataClient executable will not be able to find the correct files** 

#### WiringPi
The WiringPi library is a way for the RPi to easily communicate with several devices and sensors. It should already be installed, however if it is not please visit the [WiringPi Website](http://wiringpi.com/download-and-install) for proper installation instructions.

- Follow the above steps to clone the library's repository
- Change the directory on the RPi's terminal to the folder containing the `LibraryName.h` and `LibraryName.cpp` files
- Run the following code:

		cmake .
		make
		sudo make install
		sudo ldconfig

        
### Running the Software
Once the libraries have been installed, change the directory of your RPi terminal to folder containing the `processing.cpp` file. Then run the following code:

		cmake .
		make
		./ processing.cpp

## Required Packages
A list of required for running this software can be found [here](https://github.com/jimmyng94/PawPulse/wiki/Required-packages)
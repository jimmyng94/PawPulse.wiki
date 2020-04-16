# Required Packages

Detailed installation instructions for the Fir1 and ADS1*15 packages can be found [here](https://github.com/jimmyng94/PawPulse/wiki/Installation).

### WiringPi
The WiringPi library is a way for the RPi to easily communicate with several devices and sensors. It should already be installed, however, if it is not please visit the [WiringPi Website](http://wiringpi.com/download-and-install) for proper installation instructions.

### Fir1 Library - Bernd Porr
The Fir1 library creates a Finite Impulse Response filter that is used to filter noise out of the heartbeat signal from the microphone. The library can be found on Bernd Porr's [Github Repository](https://github.com/berndporr/fir1).

### ADS1*15  Library - 
This library was adapted for C++ from the []().

### SparkFun blah Library - 
This library was adapted for C++ from

### PubNub c-core - PubNub

### openSSL

# Installation Guide
In order to use this software, this Github repository as well as several libraries must be installed on the Raspberry Pi. Both the ADS1*15 and Fir1 libraries will be installed using CMake. Instructions for installing CMake on the Raspberry Pi can be found [here](https://cmake.org/install/).

After ensuring that CMake has been installed, each of the above libraries can be cloned and installed by doing the following:


### Cloning a Github Repository to the Raspberry Pi:
    
 - On the main repository page, click the green **Clone or Download** button
 - Copy the address that drops down
 - In your chosen directory on the Raspberry Pi terminal, type the following:
 
            git clone *copied address*
  
 **Note that the Github repositories of every library as well as the PawPulse software must be installed in this way.**
            
### Installing a Library from Github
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


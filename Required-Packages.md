# Required Packages

Detailed installation instructions for all packages can be found [here](https://github.com/jimmyng94/PawPulse/wiki/Installation-Guide).

#### WiringPi
The WiringPi library is a way for the RPi to easily communicate with several devices and sensors.

#### Fir1 Library - Bernd Porr
The Fir1 library creates a Finite Impulse Response filter that is used to filter noise out of the heartbeat signal from the microphone. The library can be found on Bernd Porr's [Github Repository](https://github.com/berndporr/fir1).

#### ADS1015 Library
This library was adapted for C++ by [hallgrimur1471](https://github.com/hallgrimur1471/Adafruit_ADS1X15_RPi). It is used to allow the Raspberry Pi to process data received through the Analog to Digital converter from the microphone. It has been included in our repository for convenience. This library can be found in the `ADS_Lib` folder of the PawPulse repository.

#### Fir1 Library
The Fir1 library creates a Finite Impulse Response filter that is used to filter noise out of the heartbeat signal from the microphone. The library can be found on Bernd Porr's [Github Repository](https://github.com/berndporr/fir1).

#### LSM6DS3 Library 
This library was adapted for C++ from the SparkFun_LSM6DS3_Arduino_Library, which can be found [here](https://github.com/sparkfun/SparkFun_LSM6DS3_Arduino_Library). It is used to allow the Raspberry Pi to process data received from the accelerometer. This library can be found in the `LSM6DS3_Lib` folder of the PawPulse repository.

#### PubNub c-core Library
The PubNub c-core library can be found on PubNub's [Github Repository](https://github.com/pubnub/c-core).

#### openSSL
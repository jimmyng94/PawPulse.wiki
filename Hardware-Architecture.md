# Hardware Architecture

Each component used in this device were selected for various reasons, which are listed below. Some components have alternatives, and an explanation is given as to why we made such a decision.
There are 2 main components in this project which are the heart rate sensor and pedometer. 

## Heart Rate Monitoring

To monitor the heart rate we have evaluated 3 choices:

|Type|Advantage| Disadvantage|
|------|-----|-----|
|Stethoscope and  Microphone|<ul><li>Can be used for listening to the heart beat.</li><li>Non-invasive and signal obtained would not be disrupted by fur.</li></ul>|<ul><li>No evidence found of previous attempts.</li><li> Only 1 digital stethoscope is found online. </li><li>Not sure if it would work on a dog.</li></ul>|
|ECG|<ul><li>Can easily obtain the electrode.</li><li>Similar to human using ECG</li></ul>|<ul><li>Requires a fairly hairless surface.</li><li>Surface would have to be kept moist over a long period to get data continuously</li></ul>|
|Optical|<ul><li>Sensor can be easily obtained and heart beat algorithm is built-in.</li><li>Most commonly used on smart devices</li></ul>| <ul><li>Need a hairless surface for the light to penetrate and reflect back.|

Finally, it was decided to use a stethoscope and microphone system since it seems to be the most reasonable choice that doesn't affect the dog in any way. However, there are some challenges that were identified early in the process. Our thought process in developing the hardware is listed below.

###### What to expect from the microphone?

Going with a sound-based heartbeat analysis meant that we did not know what we should expect. We assumed that we would be dealing with signals similar to an ECG in order to have a starting point for our software development. Once we were able to get an analog signal out of the microphone we were reasonably confident that this would work.

###### Analog or digital microphone?
Selecting a microphone was directly related to what kind of communication protocol we would be using. For example, most digital microphones output an I2S signal while an analog microphone requires an analog to digital converter (ADC) which could output either an I2C or SPI signal. This eventually led to the selection of an analog microphone as it is quite complicated to set up an I2S signal on the Raspberry Pi and we did not need such a high sampling rate.

###### ADS1014 Analog To Digital Converter
The ADS1014 from Texas Instruments was selected because of its features and simplicity to use. The ADC does not require any crystal oscillator and only requires a minimal amount of external circuits for it to be operational. It also comes with a Programmable Gain Amplifier(PGA) which proved to be useful later in our development. The feature that was most attractive to us was the variable sampling rate of 128Hz to  3300Hz. The spec sheet for this device can be found [here.](http://www.ti.com/lit/ds/symlink/ads1015.pdf) An ADS1015 could also be used but since we only needed a single-ended input the ADS1014 sufficed. 

###### Active Low Pass Filter in version 0?
Early in the development process, we assumed we would be receiving sounds at 20kHz but according to our research, the heartbeat sound is about 100-600Hz. Thus, the sampling rate according to the Nyquist sampling theorem is about 1200Hz and being able to remove all the unnecessary frequencies would be beneficial for signal processing. However, the active low pass filter seemed to be attenuating the entire signal causing the output from the ADC to be zero.

###### Solving the problem in Version 1.
Upon further testing, we discovered that we did not need a gain circuit as the ADC comes with a PGA. We decided to forgo the low pass filter (LPF) and connect the microphone directly to the ADC, using the PGA to obtain the desired results. This seemed to be the solution as we were able to process the signal from the microphone without any LPF. 

###### Protecting the ADC from reverse voltage protection.
As the ADC is a breakout board connected to the main board using ribbon cable, there is a chance that the connection will flip and will damage the ADS1014. To avoid damage, a diode has been added to connect the ground pin to the power pin which will protect it from reverse voltage. This should work in theory but it has not been tested due to the COVID-19 disruption.  

## Pedometer
###### Selecting an Inertial Measurement Unit (IMU).
Selecting an IMU was a relatively simple process as we were simply trying to get a step count using the device. We have selected an IMU which had an available breakout board and also had a pedometer step count function. With the given parameters, the [LSM6DS3](https://www.st.com/resource/en/datasheet/lsm6ds3.pdf) from ST was selected. However, we have chosen to process the steps using data from the component's accelerometer, as we were unable to get the pedometer data. 

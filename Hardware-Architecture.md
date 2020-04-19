# Hardware Architecture

the component selected for this project and the reason it is selected are listed below. Some of them do have alternatives and we will explain why we made such a decision.
There are 2 main component in this project which is the heart rate sensor and pedometer. 

## Heart Rate Monitoring

To monitor the heart rate we have evaluated 3 choices that are

|Type|Advantage| Disadvantage|
|------|-----|-----|
|Stethoscope and  Microphone|<ul><li>Could be used for listening the heart beat.</li><li>Non-invasive and signal obtained would not be disrupted by fur.</li></ul>|<ul><li>Never been attempted before.</li><li> Only 1 digital stethoscope is found online. </li><li>Not sure if it would work on a dog.</li></ul>|
|ECG|<ul><li>Could easily obtain the electrode.</li><li>Similar to human using ECG</li></ul>|<ul><li>Requires a fairly hairless surface.</li><li>Surface have to be kept moist over a long period to get data continuously</li></ul>|
|Optical|<ul><li>Sensor could be easily obtained. and heart beat algorithm is built-in.</li><li>Most commonly used on smart devices</li></ul>| <ul><li>Need a hairless surface fore the light to penetrate and reflected.|

Finally, we have decided to go with a stethoscope and microphone since it seems to be the most reasonable choice that doesn't affect the dog in any way. However, there are some challenges being identified early in the process. Our thought process in developing the hardware is listed below.

###### What to expect from the microphone?

Going with sound base heartbeat analysis means that we do not know what we can expect. So we assume that we will be dealing with signals similar to ECG to start our software development. Once we were able to get an analog signal out of the microphone we were reasonably confident that this would work.

###### Analog or digital microphone?
selecting a microphone is directly related to what kind of communication protocol we are using. For example, most digital microphones output an I2S signal while an analog microphone requires an analog to digital converter (ADC) which could output I2C or SPI signal. this eventually leads to the selection of an analog microphone as it is more complicated to set up an I2S on the Raspberry and we do not need such a high sampling rate.

###### ADS1014 Analog To Digital Converter
ADS1014 from Texas Instrument was selected because of the features and simplicity to use. The ADC does not requires any crystal oscillator and only requires a minimal amount of external circuits for it to be operational. It also comes with Programmable Gain Amplifier(PGA) which proves to be useful later in our development. the feature that is most attractive to us is the variable sampling rate of 128Hz to  3300Hz. The spec sheet could be found [here.](http://www.ti.com/lit/ds/symlink/ads1015.pdf) ADS1015 could also be used but since we only need a single-ended input the ADS1014 is sufficed. 

###### Active Low Pass Filter in version 0?
Early in the development process, we assume we are going to get sounds at 20kHz but according to our research, the heartbeat sound is about 100-600Hz. Thus, the sampling rate according to the Nyquist sampling theorem is about 1200Hz and being able to remove all the unnecessary frequencies would be beneficial for signal processing. However, the active low pass filter seems to be attenuating the entire signal causing the output from the ADC to be zero.

###### Solving the problem in Version 1.
Upon further testing, we discovered that we did not need a gain circuit as the ADC comes with a PGA. so we decided to forgo the LPF and connect the microphone directly to the ADC and using the PGA to obtained the desired result. This seems to be the solution as we were able to process the signal from the microphone without any LPF. 

###### Protecting the ADC from reverse voltage protection.
As the ADC is a breakout board connected to the mainboard using ribbon cable, there is a chance for flipping the connection and will damage the ADS1014. To avoid damaging the IC, a diode is added to connect the ground pin to the power pin to protect it from reverse voltage. This should work in theory but it has not been tested because of COVID-19 disruption.  

## Pedometer
###### Selecting an Inertial Measurement Unit (IMU).
Selecting an IMU was a relatively simple process as we are just trying to get the step count from the device. So we have selected an IMU which has a breakout board available and also had a pedometer step count function. With the given parameter, [LSM6DS3](https://www.st.com/resource/en/datasheet/lsm6ds3.pdf) from ST is selected. However, we have chosen to process the step using the accelerometer data as we were unable to get the pedometer data. 

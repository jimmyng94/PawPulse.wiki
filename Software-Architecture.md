# Software Architecture

#### Disclaimer
The software of this system has been created for two separate scenarios. It was initially designed for real-time processing of inputs, however, due to complications caused by the COVID-19 pandemic, testing and further development of the real-time software had to be halted and is incomplete at this time. To simulate the real-time processing of the inputs, data that has been previously recorded will be processed one value at a time in the same way the real data was intended to be processed.

## Main Programme

The PawPulse processing programme takes four inputs. The dog's heartbeat is recorded with a microphone, and the signal is converted to digital before being sent to the RPi using I2C. A gyroscope with x, y, and z channels is used to record the dog's step count. The `Functions` section describes how these inputs are measured and converted to become the outputs of BPM and Step Count.



## Functions

The step count and BPM calculations are done in two separate functions, and called from the main part of the programme using an interrupt.

### getBPM()

When the `getBPM()` function is called, it gets the next value of output from the microphone. If the data is not being simulated, this means that it gets the next available value from the ADC converter. If, however, the data is being simulated (as is the current case due to that being the only way it could be tested), the function gets the next available value from an array of pre-recorded ADC outputs. The pre-recorded data shown below was graphed using Python.

![initial data](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/Initial%20Data.png)

The data is then run through an FIR filter which removes any frequencies below 15 Hz. This filters out some of the noise in the signal, and allows the heartbeat to be visible. Below are graphs of the filtered data, where the second is zoomed in to show the heartbeat.

![filtered data](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/Filtered%20Data.png)

![filtered data zoom](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/Filtered_Zoom.png)

Next, the value is squared in order to remove all negative values. This also allows the peaks in the data (which is where a heartbeat is present) to be more apparent, as shown below.

![squared data](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/Squared.png)

Finally, to extract the instantaneous BPM value from this data, the `getBPM()` code uses a series of if-statements to identify if the current value is above a threshold (indicating a peak), to determine whether this peak has already been identified and the values have not yet dropped below the threshold, and to calculate the number of samples that have been processed since the last peak. All of this is used to calculate current BPM value with the equation `Fs/t*60`, where Fs is the ADC sampling frequency of 120 Hz, and t is the number of samples since the previous peak. An if-statement is used to determine if the calculated BPM value is above 30, since anything below that is most likely an accidental blip in the data. If it is above 30, this value is then sent to the website.

A graph of all of the BPM values calculated from the sample data is shown below.

![bpm graph](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/BPM.png)

### getStep()

When the `getStep()` function is called, it retrieves the next available value of x, y, and z from the accelerometer if the data is not being simulated. If, however, the data is being simulated (as is the current case due to that being the only way it could be tested), the function gets the next available values from three arrays of pre-recorded accelerometer x, y, and z outputs. 

The magnitude of the three values is calculated by summing their squares and taking the square root. A graph of the magnitudes was created in Python and is shown below, with a zoomed-in frame of the graph following.

![step magnitude](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/Step_Mag.png)

![step mag zoom](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/Step_Mag_Zoom.png)

To determine if a step has been taken, a series of if-statements is used to determine if the current value is above a threshold (indicating a peak in the data) and whether or not that peak has already been identified. If the peak is new, a step is added to the overall step count.

### writeBPM()

### writeStep()

### sendBPM()

### sendStep()

### startBPM()

### startStep()


# Software Architecture
The PawPulse software is divided into two main programs these are the:
- PawPulse Processing Program (pawpulse.cpp)
- PawPulse Web Client Program (pawpulseWebClient.cpp)
 
Information for heartrate (bpm) and step count is acquired using the **pawpulse.cpp** program. This information is then passed to web client using two named pipes. The **pawpulseWebClient.cpp** program utilises the PubNub c-core library to upload this information to the PawPulse website in real-time. Threading is utilised in both programs to ensure that multiple tasks can be completed at the same time. Below is a figure underlying the software architecture and the main functions.

![software Architecture](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/softwareArchitecture.png)  

#### Disclaimer
The software of this system has been created for two separate scenarios. It was initially designed for real-time processing of inputs, however, due to complications caused by the COVID-19 pandemic, testing and further development of the real-time software had to be halted and is not guaranteed to work at this time. To simulate the real-time processing of the inputs, data that has been previously recorded will be processed one value at a time in the same way the real data was intended to be processed.

## PawPulse Processing Program (pawpulse.cpp)
### Description
The PawPulse processing program takes four inputs. The dog's heartbeat is recorded with a microphone, and the signal is converted to digital before being sent to the RPi using I2C. A gyroscope with x, y, and z channels is used to record the dog's step count. The **Functions** section describes how these inputs are measured and converted to become the outputs of BPM and Step Count.

The main section of the program has two possible executions: One if the data is not being simulated and is being received in real-time from the hardware, and one if the data has been pre-recorded and saved in a file. 

If the data is not being simulated, the main program determines if a new value is available from the ADC connected to the microphone by using an interrupt on one of the ADC's channels. If the interrupt occurs, it begins executing the functions necessary to calculate the BPM. It was intended that a similar process would be used to record values and determine a step count from the accelerometer.

If the data is being simulated, the main program reads data values out of four files: one for the ADC and three for the accelerometer. It then creates four separate arrays of these values. To send the data to the appropriate processing functions as if it were sending in real-time, a while loop is used with a usleep function. The heartbeat data was recorded at 120 Hz and the step data was recorded at 26 Hz. So for every 5 heartbeat values sent, 1 step value is sent.

Threading is used in both the simulated and non-simulated scenarios to allow processing of both BPM and step count to occur simultaneously.


### Functions
The following functions will be detailed below:

- getBPM()
- getStep()
- writeBPM()
- writeStep()
- startBPM()
- startStep()
- sendBPM()
- sendStep()

#### getBPM()

When the getBPM() function is called, it gets the next value of output from the microphone. If the data is not being simulated, this means that it gets the next available value from the ADC converter. If, however, the data is being simulated (as is the current case due to that being the only way it could be tested), the function gets the next available value from an array of pre-recorded ADC outputs. The pre-recorded data shown below was graphed using Python.

![initial data](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/Initial%20Data.png)

The data is then run through an FIR filter which removes any frequencies below 15 Hz. This filters out some of the noise in the signal, and allows the heartbeat to be visible. Below are graphs of the filtered data, where the second is zoomed in to show the heartbeat.

![filtered data](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/Filtered%20Data.png)

![filtered data zoom](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/Filtered_Zoom.png)

Next, the value is squared in order to remove all negative values. This also allows the peaks in the data (which is where a heartbeat is present) to be more apparent, as shown below.

![squared data](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/Squared.png)

Finally, to extract the instantaneous BPM value from this data, the getBPM() code uses a series of if-statements to identify if the current value is above a threshold (indicating a peak), to determine whether this peak has already been identified and the values have not yet dropped below the threshold, and to calculate the number of samples that have been processed since the last peak. All of this is used to calculate current BPM value with the equation `Fs/t*60`, where Fs is the ADC sampling frequency of 120 Hz, and t is the number of samples since the previous peak. An if-statement is used to determine if the calculated BPM value is above 30, since anything below that is most likely an accidental blip in the data. If it is above 30, this value is then sent to the website.

A graph of all of the BPM values calculated from the sample data is shown below.

![bpm graph](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/BPM.png)

#### getStep()

When the getStep() function is called, it retrieves the next available value of x, y, and z from the accelerometer if the data is not being simulated. If, however, the data is being simulated (as is the current case due to that being the only way it could be tested), the function gets the next available values from three arrays of pre-recorded accelerometer x, y, and z outputs. 

The magnitude of the three values is calculated by summing their squares and taking the square root. A graph of the magnitudes was created in Python and is shown below, with a zoomed-in frame of the graph following.

![step magnitude](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/Step_Mag.png)

![step mag zoom](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/Step_Mag_Zoom.png)

To determine if a step has been taken, a series of if-statements is used to determine if the current value is above a threshold (indicating a peak in the data) and whether or not that peak has already been identified. If the peak is new, a step is added to the overall step count.

#### writeBPM()

#### writeStep()

#### sendBPM()

#### sendStep()

#### startBPM()

#### startStep()

## PawPulse Web Client Program (pawpulseWebClient.cpp)
### Description
The PawPulse web client reads inputs from two named pipes, these inputs are defined by the PawPulse processing program. Each input is stored in a message variable and then published to the corresponding PubNub channel using the PubNub API. 

The program is split into two main functions, one for handling the heartrate data and the other for handling the step count data. Both functions are run independently by utilising different threads.  

At the current development stage this program has been designed to run continuously and will wait for messages to appear in the pipes before sending them to the website.     

### Functions
As described above the program utilises two main functions, these are:
* bpm_publish()
* step_publish()

#### bpm_publish()
The bpm_publish() function has two main objectives, one is to read the data sent by the PawPulse processing program, the other is to then send this data to the PawPulse website. To achieve the first objective the pipe in which the data is to be expected must be defined as well as a message buffer. This is done using the following code:
```
char bpmMsg[1024]; 
const char * bpm_fifo = "bpm_fifo"; 
```
where bpm_fifo is the name of the pipe being used to send data by the PawPulse processing program. It is important that the name of the pipe and the location of the pipe matches in both programs.

As it is unsure which program will be run first the mkfifo command has been included into this program. This means if this program is run first it will create the named pipe. The following line of code achieves this:
```
mkfifo(bpm_fifo, 0666);
```

After this the pipe is opened and the data inside is read and stored in the variable bpmMsg. Once this has been completed the pipe is then closed. To achieve this the following code is used:
```
 fd = open(bpm_fifo, O_RDONLY); //blocking waits for fifo to be opened on the other end
 if (fd==-1) {
   perror("open error");
 }
 if (read(fd, bpmMsg, sizeof(bpmMsg))==-1) {
   perror("read error");
 }
 close(fd);
```
Error handling has been incorporated into this process by utilising the perror command. It is important to note that a pipe cannot be opened unless the other end of the pipe is also opened, hence the code may wait on the open command. This is known as blocking. This is perfectly fine as we want the program to wait until data is sent from the PawPulse processing program. It does however highlight that threads are required if we want to read from more than one pipe at the same time, especially if these pipes are opened at different intervals. We do not want to be stuck waiting for one pipe while there is a message available in the other.

Now that the message has been read and stored successfully it can be published to the PubNub channel. In order to use the PubNub API a PubNub instance must first be created. To do this the following code is used:
```
enum pubnub_res res;
const char *channel = "bpm";
pubnub::context pb("publish key", "subscribe key");
std::string uuid("RPI_BPM");
```     
where bpm is the name of the channel and RPI_BPM is the user id. The keys are obtained from the PawPulse PubNub account and function as passwords for defining the instance. All this information must match that being used by the website. 

With a PubNub instance created data can now be published to a channel. To do this we use the following format:
```
printf("Start publishing to bpm channel \n");
pubnub::futres fr = pb.publish(channel, bpmMsg);
printf("Await publish.to bpm channel.. \n");
res = fr.await();
if (res == PNR_STARTED) {
  std::cout << "await() returned unexpected: PNR_STARTED" << std::endl;
  return -1;
}
if (PNR_OK == res) {
  std::cout << "Published: " << bpmMsg << " Response from Pubnub: " << pb.last_publish_result() << std::endl;
}
else if (PNR_PUBLISH_FAILED == res) {
  std::cout << "Published: " << bpmMsg << " failed on Pubnub, description: " << pb.last_publish_result() << std::endl;
}
else {
  std::cout << "Publishing: " << bpmMsg << " failed with code: " << (int)res << std::endl;
}
```
Here we use the PubNub publish() function to send bpmMsg to the defined channel. The code then utilises the PubNub await infrastructure to wait for a reply from PubNub. The reply is then tested through a series of if statements to determine whether the message was successfully sent.

By nesting the sections of code that handle reading pipe data and publishing data, within a while true loop, a function is created that will continuously wait for a message to appear in the pipe and then publish it when it does so. This is exactly what the function is designed to do hence, a while true loop is used within the bpm_publish() function.       

#### step_publish()
The step_publish() function works in almost an identical way to the bpm_publish() function. The only differences are changes in variables that influences where the data is read from and where the data is being published to. As we want to deal with the step count data we substitute bpm with step, hence the code we use to define the pipe becomes:
```
char stepMsg[1024]; 
const char * step_fifo = "step_fifo"; 
```
and the mkfifo command becomes:
```
mkfifo(step_fifo, 0666);
```
Again it is important that the name of the pipe and the location of the pipe matches that used by the PawPulse processing program.

The section of code used for reading the data is now:
```
fd = open(step_fifo, O_RDONLY); //blocking waits for fifo to be opened on the other end
if (fd==-1) {
  perror("open error");
}
if (read(fd, stepMsg, sizeof(stepMsg))==-1) {
  perror("read error");
}
close(fd);
```
The step count data is now stored in a variable called stepMsg.

For creating the PubNub instance the same code as the bpm_publish() function can be used, however, the data is now to be sent to the steps channel instead of the bpm channel. A new user id is also defined so that we can distinguish between each function when monitoring network traffic. The code therefore becomes:
```
enum pubnub_res res;
const char *channel = "step";
pubnub::context pb_2("publish key", "subscribe");
std::string uuid("RPI_STEP");
``` 
Again this information must match that being used by the website.

The same format for publishing the data is used:
```
printf("Start publishing to step channel \n");
pubnub::futres fr_2 = pb_2.publish(channel, stepMsg);
printf("Await publish to step channel... \n");
res = fr_2.await();
if (res == PNR_STARTED) {
  std::cout << "await() returned unexpected: PNR_STARTED" << std::endl;
  return -1;
}
if (PNR_OK == res) {
  std::cout << "Published: " << stepMsg << " Response from Pubnub: " << pb_2.last_publish_result() << std::endl;
}
else if (PNR_PUBLISH_FAILED == res) {
  std::cout << "Published: " << stepMsg << " failed on Pubnub, description: " << pb_2.last_publish_result() << std::endl;
}
else {
  std::cout << "Publishing: " << stepMsg << " failed with code: " << (int)res << std::endl;
}
```
Here we also redefine pb and fr to pb_2 and fr_2 in order to not reuse variable names.

Finally a while true loop is also used to the same effect that it is used in bpm_publish().

## A Note on Threading 
As made evident from the function descriptions threads are needed to avoid the blocking introduced when waiting for pipes to be opened, therefore, the program runs each function in a separate thread. This will create a situation in which the program creates and uses two instances of PubNub with the same keys in different threads. This will create a timing issue within PubNub when we attempt to publish. To avoid the issue we must define the PubNub threadsafe mode. To do this the following code is used:
```
#define PUBNUB_THREADSAFE
``` 
For more information about threading with PubnNub please refer to the PubNub SDKs available on their website or follow the link below:
https://www.pubnub.com/docs/posix-c/pubnub-c-sdk


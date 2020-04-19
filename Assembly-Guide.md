Building a PawPulse device requires the following items:
| Part | Quantity|
|-----| :-----: |
|Raspberry Pi | 1|
|[ADC ADS1014](http://www.ti.com/lit/ds/symlink/ads1015.pdf)|1|
|[IMU LSM6DS3](https://www.st.com/resource/en/datasheet/lsm6ds3.pdf)|1|
|6mm Microphone|1|
|1206 0.1uf Capacitor |2|
|5K Resistor|4|
|1N4148 Diode|1|
|20-pin Female Header|1|
|6-way header Molex connector|2|
|6-way shell Molex connector|2|
|M2.5 Standoffs	|4|
|M2.5 Screws	|4|
|Dog Harness|1|
|Powerbank|1|
|Stethoscope|1|
|Velcro/ Hot Glue|

#### Instructions

1. Manufacture PCB base using the schematics found in the [hardware file](https://github.com/jimmyng94/PawPulse/tree/master/Hardware). The mask, schematic and board file is provided. 

|  |   |
|-----|------|
|![Web Image](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/image1.jpeg?raw=true)|![img7](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/image7.jpeg?raw=true)|

2. Solder wire to microphone and crimp on Molex connector to ribbon cable

|  |   |
|-----|------|
|![img0](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/image0.jpeg?raw=true)|![img4](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/image4.jpeg?raw=true)|

3. Cut stethoscope tube to about 3-5cm long so that the microphone can still fit and it is convenient for the stethoscope to be mounted. For best results, the diaphragm of the stethoscope should be gently pressing against the dog’s heart.    
![img3](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/image3.jpeg?raw=true)

4. Mount everything onto the harness using hot glue/ velcro in the desired position shown in the figure below.

|  |   |
|-----|------|
|![img8](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/image8.jpeg?raw=true)|![img9](https://github.com/jimmyng94/PawPulse/blob/master/Other/Media/image9.jpeg?raw=true)|

5. The hardware is ready for the [software](https://github.com/jimmyng94/PawPulse/tree/master/Software) to be run.

# Digital AC Watt Meter for Education and Experimental Purposes

## Overview:
**General description:**
*  This Digital AC Watt Meter is engineered for people who are curious about the energy consumed by home appliances such as TV’s, PC’s or even such small things like mobile phones which are connected to 230V/50Hz main network via charger.
* 	It is very easy to understand because it is made on very commonly used Arduino UNO board which is based on ATmega328P microcontroller. Actually the board has two ATmega328P ICs one is used for measurements and display and other is meant for your application.
* 	It can be used to determine and calculate all kinds of main electrical network measurements such as real power, apparent power, reactive power, phase and energy used by almost any home appliance.

##Working principle:
* Digital AC Watt Meter does not require an external power supply because it is powered from the 230V/50Hz main network. To make this Watt Meter work all we need is two measurements – voltage and current.
* To make it more accurate instead of using standard main voltage (230V) as a constant, the voltage is measured straight from the mains network, because 230V/50Hz has a 10% tolerance – 207V/253V.
* A resistor divider (R1; R2; R3) is used to measure the voltage and it is connected between the phase and neutral lines. Voltage divider scales down mains voltage to - 
R1/ (R1 + R2 + R3) = 1/201. Main network peak voltage Vpeak= 1,4 * Vrms = 1,4 * 230 = ±322 V is scaled down to 322/201 = ± 1,60 V. Then an upshifting voltage reference REF03 2.5V is used to remap the range to 0,90 V – 4,10 V which fits the desired operating voltage (0 -5 V).
* After scaling process is done, the voltage on R2 is read by MCP3202-BI/SN Dual Channel 12 Bit Analog to Digital Converter. After that, the information about voltage is read by the controller in a 12 Bit format over SPI interface.
* High speed optocouplers (HCPL-0630) are used to isolate microcontroller from the mains network.
* Second analog channel from ADC is used to read the REF03 2.5V voltage reference.
* ACS712-20A Hall Effect Current Sensor is used to measure current on the load. This sensor outputs 2,5 V at 0 A. When current flows between pins IP+ and IP-, sensor changes the output at rate 100mV/A. This sensor is capable of reading up to ±20 A.
* Output of the ACS712-20A sensor is read by another ADC and the signal is sent to microcontroller.
* The watt meter from main AC network is protected by 16A fuse.
* HR-E3013051 230V 1.5VA transformer is used to power the system. It has 2x6V outputs and each of them go through bridge rectifiers and linear voltage regulators.
* An 78L05 5V 0.1A Linear Voltage Regulator is used to obtain two isolated 5V sources to power the microcontroller.
* LED diodes D2 and D3 indicate the status of each 5V output.
* System is controlled by an ATmega328P microcontroller which reads the voltage and current to calculate real power, apparent power, reactive power, phase, energy and other parameters of different home appliances.
* After that the microcontroller interfaces with the 16 x 2 dot LCD display and shows all desired parameters.

**Precise voltage and current calculations:**
* Microcontroller reads voltage and current samples every 1 ms using voltage and current sensors. After collecting 40 samples, which means two periods for the 50 Hz, microcontroller calculates the RMS values and the average power. The RMS voltage is calculated by using the equation below.     
![RMS calculation formula](https://github.com/GekoTech/Digital-AC-watt-meter/blob/master/Images/Wiki/RMS%20calc.png)
The RMS current is also calculated by using the same equation.
The voltage and the current samples include the phase relation between the voltage and the current. So active (real) AC power which is V * I* cosβ can be achieved by calculating the average power by using the equation below.
![Average Power calculation](https://github.com/GekoTech/Digital-AC-watt-meter/blob/master/Images/Wiki/Average%20power%20calc.png)
 
Calculated RMS and power values are displayed on the LCD.

**Technical specifications and parts:**
* Microcontroller - ATmega328P;
* Voltage and current sensors;
* Powered from mains network by transformer 230V to 2x6V 1.5VA;
* Operating Voltage - 5V
* Input Voltage (recommended) - 7-12V
* Input Voltage (limit) - 6-20V
* Digital I/O Pins - 14 (of which 6 provide PWM output)
* PWM Digital I/O Pins - 6
* Analog Input Pins - 6

**Features:**
* Standard 16x2 dot LCD display with backlight;
* Options can be expanded using shield boards;
* Voltage and current sensors;
* Fully compatible with the Arduino IDE.

<img src="https://github.com/GekoTech/Digital-AC-watt-meter/blob/master/Images/Wiki/Danger%20sign.jpg" alt="Warnning" style="height: 2px;"/>
**WARNING: Using this wattmeter to measure on the mains grid or high voltage sources may kill you if you don’t know what you are doing!**

**Schematics:**
![Main schematic](https://github.com/GekoTech/Digital-AC-watt-meter/blob/master/Schematics/Main%20schematic.jpg) 
![Main schematic](https://github.com/GekoTech/Digital-AC-watt-meter/blob/master/Schematics/ATmega%20328P.jpg)
![Main schematic](https://github.com/GekoTech/Digital-AC-watt-meter/blob/master/Schematics/ICSP.jpg)
![Main schematic](https://github.com/GekoTech/Digital-AC-watt-meter/blob/master/Schematics/Auto%20-%20voltage%20selection%20circuit.jpg)
![Main schematic](https://github.com/GekoTech/Digital-AC-watt-meter/blob/master/Schematics/ATmega%20328P%20LCD.jpg)
![Main schematic](https://github.com/GekoTech/Digital-AC-watt-meter/blob/master/Schematics/LCD.jpg)
![Main schematic](https://github.com/GekoTech/Digital-AC-watt-meter/blob/master/Schematics/ICSP2.jpg)
![Main schematic](https://github.com/GekoTech/Digital-AC-watt-meter/blob/master/Schematics/Jumper%20connections.jpg)
![Main schematic](https://github.com/GekoTech/Digital-AC-watt-meter/blob/master/Schematics/Arduino%20UNO%20connectors.jpg)

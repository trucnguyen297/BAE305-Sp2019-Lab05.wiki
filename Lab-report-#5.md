# Lab 5 - Microcontrollers 

# By: Kayla Danicki and Truc Nguyen
# Summary
The goal of this lab was to learn the basics of microcontrollers and the basics of using them. Specifically, for this lab, we focused on the use of an Arduino, which is an open-source hardware platform. To do this, we utilized the Arduino website, www.arduino.cc, to complete the various tasks that are described below to assist us in learning the basics of the Arduino board.
# Materials
* Arduino Board 
* Micro USB Adapter Cord
* Connector Wires
* Bread Board 
* LED 
* Resistors with Values given below
* Potentiometer (x2)
* Button 
# Assembly Procedures
# Disclaimer!: All codes were generated from Arduino.cc and then edited for clarity. Also all electrical schematics came from Arduino.cc
* Blink 
1. Gather the Arduino Board, a LED, a 220 ohm resistor, connector wires, breadboard, a laptop with the arduino software, and a micro USB adapter cord. 
2. Wire the schematic below. Make sure that the D13 pin is wired in series to the 220 ohm resistor, the LED, and the Ground port. 

![](https://raw.githubusercontent.com/trucnguyen297/BAE305-Sp2019-Lab05/master/Blink.png)

3. Check that the wiring is correct.

![](https://raw.githubusercontent.com/trucnguyen297/BAE305-Sp2019-Lab05/master/1.jpg)

4. Open the arduino coding software. 
5. Either attempt to code the software described on the website or open the sample software for “Blink” in Arduino by clicking File > Examples > 0.1 Basics > Blink.

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab05/blob/master/Blink.png)

6. Verify that your code you generated works by clicking the check mark bubble in Arduino. 
7. Plug the Arduino board into the computer via the micro usb cord. 
8. Upload the Arduino code to the Arduino Board by clicking the right arrow bubble. 
9. Verify that the board is doing the task of Blinking.  

* Analog Read Serial 
1. Gather the Arduino Board, a 10k ohm potentiometer, connector wires, breadboard, a laptop with the arduino software, and a micro USB adapter cord. 
2. Wire the schematic below. Make sure that the 5V power source is wired in parallel to the potentiometer which is wired to the A0 pin and the ground. 

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab05/blob/master/AnalogRead.png)

3. Check that the wiring is correct. 

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab05/blob/master/2.jpg)

4. Open the arduino coding software. 
5. Either attempt to code the software described on the website or open the sample software for “Analog Read Serial” in Arduino by clicking File > Examples > 0.1 Basics > AnalogReadSerial

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab05/blob/master/Analog.png)

6. Verify that your code you generated works by clicking the check mark bubble in Arduino.
7. Plug the Arduino Board into the computer via the micro usb cord. 
8. Upload the Arduino Code to the Arduino Board by clicking the right arrow bubble. 
9. Verify that the board is doing the task of Analog Read Serial.

* Analog Read Serial Modify 
1. Changing the output to voltage:

Follow the steps previously described in the Analog Read Serial Section. Change the coding by modifying the values of your analog read. In order to get the output as voltage, change the sensorValue to a float instead of an integer. Also multiply the analog read by the total number of volts and divide by the count range. For example, a 5V source and a range of 0 to 1023 (1024 count. Ie. float sensorValue0 = analogRead(A0)*(5.0/1024.0)

2. Reading A1 instead of A0: 

A. Gather another potentiometer and some more connector wires. 
B. The first potentiometer is wired to A0, the second potentiometer needs to be wired to A1. When doing so, parallel out the 5V source and the ground so that both potentiometers are wired to the source and ground. 
C. Within the code, code a sensorValue0 and a sensorValue1. Also Serial.println both values with A1 being the last print. 
D. Complete testing by verifying that A1 is outputed in volts. 

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab05/blob/master/Analog_Modified.png)

* Digital Read Serial 
1. Gather the Arduino Board, a 10k ohm resistor, a button, connector wires, breadboard, a laptop with the arduino software, and a micro USB adapter cord. 
2. Wire the schematic below. Make sure that the 5V power source is wired in series to the button which is wired in parallel to the D2 pin and the 10k ohm resistor which is in series to the ground.  

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab05/blob/master/Digital%20Read.png)

3. Check that the wiring is correct. 

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab05/blob/master/4.jpg)

4. Open the arduino coding software. 
5. Either attempt to code the software described on the website or open the sample software for “Analog Read Serial” in Arduino by clicking File > Examples > 0.1 Basics > DigitalReadSerial

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab05/blob/master/DigitalReadSerial.png)

6. Verify that your code you generated works by clicking the check mark bubble in Arduino.
7. Plug the Arduino Board into the computer via the micro usb cord. 
8. Upload the Arduino Code to the Arduino Board by clicking the right arrow bubble. 
9. Verify that the board is doing the task of Digital Read Serial.

* Digital Read Serial to Control LED 
1. Gather the Arduino Board, a 10k ohm resistor, a button, connector wires, a LED, breadboard, a laptop with the arduino software, and a micro USB adapter cord. 
2. Wire a setup where the button will run the LED. (HINT: you will need to wire setups, one for the button and one for the LED)
3. Check that the wiring is correct. 

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab05/blob/master/5.jpg)

4. Open the arduino coding software. 
5. Create a code to run the LED by the button. 

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab05/blob/master/Blink_button.png)

6. Verify that your code you generated works by clicking the check mark bubble in Arduino. 
7. Plug the Arduino Board into the computer via the micro usb cord. 
8. Upload the Arduino Code to the Arduino Board by clicking the right arrow bubble. 
9. Verify that the Arduino board is working by seeing if you can control the LED via the button.  

* Analog In Out Serial
1. Gather the Arduino Board, a 10k ohm potentiometer, a LED, a 220 ohm resistor, connector wires, breadboard, a laptop with the arduino software, and a micro USB adapter cord. 
2. Wire the schematic below. Make sure that the D9 pin is in series with the 220 ohm resistor, LED, and ground. Also, make sure that the 5V source is in series with the potentiometer which is in parallel with the A0 pin and the ground.  

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab05/blob/master/AnalogInOutSerialCircuit.png)

3. Check that the wiring is correct. 

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab05/blob/master/6.jpg)

4. Open the arduino coding software. 
5. Code the software described on the website so that analog in out serial runs. 

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab05/blob/master/AnalogInOutSerial.png)

6. Verify that your code you generated works by clicking the check mark bubble in Arduino.
7. Plug the Arduino Board into the computer via the micro usb cord. 
8. Upload the Arduino Code to the Arduino Board by clicking the right arrow bubble. 
9. Verify that the board is doing the task of Analog In Out Serial.
# Test Equipment
No test equipment was needed. All testing was verification that the code made the Arduino complete the task attempted. 
# Test Procedures
All the testing was verification that the code and wiring met the task set.
# Test Results
What are your results?
# Discussion
Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?


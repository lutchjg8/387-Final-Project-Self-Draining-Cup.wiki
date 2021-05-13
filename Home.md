Welcome to the 387-Final-Project-Self-Draining-Cup wiki!

Steps for this project:
1. Determine how the sensors work.
2. Use sample code to test that the sensors work
3. Interface both sensors with the arduino to accomplish goal
4. Build the working model of self-draining reservoir using cup
5. Demo of self-draining cup working

**Materials Used**

Wooden pencils/eraser to make the plug
Solo cup to model the reservoir
tape
Servo motor
Water level sensor
Arduino microcontroller

**How They Work:**

Water Level Sensor - The water level sensor works as a variable resistor, much like a potentiometer. The ten exposed copper traces are composed of 5 ground and 5 sense traces. The sense traces are pulled-up from a pull-up resistor when no water is in contact with the sensor, but when the sensor is dipped in water, the sense traces are shorted to the ground traces and form a variable resistor. This value changes as the water level rises on the sensor and they are used to calculate a voltage which is the output of this sensor. These voltage values can be used to set thresholds to determine the water level. These output voltages can be observed on the serial monitor from the arduino IDE software and values can be determined for when the water level is low, midway or high on the sensor. 

Servo Motor - A servo motor is an electromechanical device that produces velocity and torque based off a supplied current and voltage. The servo has an output shaft that can be positioned at specific angular positions between 0 and 180 degrees by sending the servo a coded signal. In this project, the signal sent to the servo is based off of the voltage output from the water level sensor. Based off of thresholds set from the water level sensor, the servo motor will be closed at 17 degrees, and open to 30 degrees when the water level gets higher. A potentiometer is attached to the output shaft to monitor the current angle of the servo motor.

**Interfacing with Arduino:**

Three separate arduino IDE files are provided for this project. Two are used to do simple tests that show if the servo motor and water level sensor are working properly, and one is the main code for the project that utilizes both sensors to create the self draining reservoir. The test for the servo motor will just have it rotate to a certain degree, and the test for the water level sensor will output values to the serial monitor to show that it is working.

In the README file, you can find schematics that show how these two sensors are hooked up to the arduino. The water level sensor consists of power, ground and signal pins. The signal for this sensor is an analog signal and is hooked up to the A0 pin of the arduino, this will allow for the output values to be viewed on the serial monitor. The servo motor consists of power, ground and signal pins similar to the water level sensor, the only difference is the servo is controlled through a pulse signal, so it is connected to digital pin 9 which sends pulses to tell the servo to change angles. Again, these descriptions can be observed in the README file, where schematics are provided to provide clarification. 

Below is a demo of the finished project!

**Challenges**

The two biggest challenges I faced in this project were calibrating the water level sensor to have the servo change angles appropriately, and constructing the actual apparatus for this project. Determining the right values to use for the thresholds was difficult because the sensor had different output values depending on the water and what level I wanted the water to be at. Mentioned in the demo, this was done off of virtually no budget, so some things I would improve on would be the container that modeled the reservoir, and the plug used to control the water level. Preferably, I would've liked to have used a larger container and use a larger plug as well, perhaps a cork, to more closely model a real world application for this project. However, using my materials may be beneficial because most people have the components, aside from the sensors, already at their home.

**Demo**

https://youtu.be/2RZf97Jk8Xc

**References**

The two references listed below provided the schematics and sample codes for testing the two sensors, the main code, for this project was written from scratch.

https://www.arduino.cc/en/Tutorial/LibraryExamples/Sweep

https://lastminuteengineers.com/water-level-sensor-arduino-tutorial/



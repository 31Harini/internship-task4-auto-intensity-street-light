Auto Intensity Street Light

Intern ID: CITS4962

Project Overview

The Auto Intensity Street Light is an Arduino-based automation project that controls street lights according to the surrounding light conditions. The system uses a Light Dependent Resistor (LDR) to detect ambient light intensity. When the environment becomes dark, the street light automatically increases its brightness. When sufficient light is available, the brightness decreases. This helps reduce energy consumption and improves efficiency.

Components Used

* Arduino UNO
* LDR (Light Dependent Resistor)
* LED
* 10kΩ Resistor
* 220Ω Resistor
* Breadboard
* Jumper Wires

Circuit Connections

LDR Sensor:

* One leg of LDR connected to 5V
* Other leg of LDR connected to A0
* 10kΩ resistor connected between A0 and GND

LED:

* Positive leg connected to Arduino Digital Pin 9 through a 220Ω resistor
* Negative leg connected to GND

Working Principle

1. The LDR senses the intensity of light in the surroundings.
2. The Arduino reads the LDR value through analog pin A0.
3. When the surrounding light decreases, the LED brightness increases automatically.
4. When the surrounding light increases, the LED brightness decreases.
5. The system continuously adjusts the LED intensity according to ambient light conditions.

Features

* Automatic light intensity control
* Energy-efficient operation
* Simple and low-cost design
* Easy implementation using Arduino
* Suitable for smart lighting applications

Applications

* Street Lighting Systems
* Smart Cities
* Parking Areas
* Residential Complexes
* Industrial Campuses

Output

The LED automatically adjusts its brightness according to the surrounding light intensity. In darker conditions, the LED glows brighter, and in brighter conditions, the LED becomes dimmer. This demonstrates an automatic street light system that helps save energy.

Conclusion

This project demonstrates the use of an LDR sensor and Arduino for automatic light intensity control. The system improves energy efficiency by adjusting lighting levels according to environmental conditions and serves as a practical example of smart automation using embedded systems.

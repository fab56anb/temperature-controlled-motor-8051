# Temperature Controlled DC Motor Using AT89C51

## Project Overview

This project presents a microcontroller-based temperature-controlled DC motor/fan system developed using the **AT89C51 (8051) microcontroller**.

The system monitors temperature using an LM35 sensor and adjusts the speed of a DC motor according to predefined temperature thresholds. It incorporates multiple operating modes, PWM-based motor speed control, LCD monitoring, and overheat protection.

The project was developed as part of the EEE 4706: Microcontroller Based System Design Lab at the Islamic University of Technology (IUT).

## Key Features

- **Binary Mode:** Operates the motor at minimum or maximum speed depending on the measured temperature.
- **Gradual Mode:** Adjusts motor speed progressively using linear interpolation between two temperature thresholds.
- **Manual Mode:** Provides manual motor speed control through a potentiometer input.
- **Overheat Protection:** Activates an alarm and forces the motor to maximum speed when the critical temperature is reached.
- **Sleep Mode:** Turns off the motor when the temperature drops below 15°C.
- **LCD Monitoring:** Displays temperature, motor speed (duty cycle), and the active operating mode.

## Hardware Components

| Component | Purpose |
|---|---|
| AT89C51 Microcontroller | Main controller |
| LM35 Temperature Sensor | Temperature measurement |
| ADC0804 | Analog-to-digital conversion |
| L293D Motor Driver | DC motor interfacing |
| DC Fan (12V) | Motor output |
| 10k Potentiometer | Manual speed control |
| 16×2 LCD | System monitoring |
| 4×4 Keypad | User input and mode selection |
| Buzzer | Overheat alert |

## System Implementation

The firmware was developed in **8051 Assembly Language**.

The system allows users to configure minimum and maximum temperature thresholds through a keypad before selecting an operating mode.

An 8-step software PWM technique is used to control the motor speed through the enable pin of the L293D motor driver.

In gradual mode, the duty cycle is calculated using:

`DUTY = 2 + ((T - TMIN) × 6) / (TMAX - TMIN)`

This provides a speed range from 25% to 100%.

## Simulation and Hardware Implementation

The circuit was designed and functionally validated using Proteus simulation. The project also included hardware implementation and testing with an 8051 microcontroller development board.

During integration, several challenges involving motor driver connections, ADC reference scaling, sensor interfacing, and LCD display formatting were addressed.

**Note:** The report documents limitations in the physical sensor and ADC testing. Keypad-based temperature adjustment was used as an alternative during testing.

## Tools and Technologies

- AT89C51 / 8051 Microcontroller
- 8051 Assembly Language
- Proteus Design Suite
- ADC0804
- LM35 Temperature Sensor
- PWM Motor Speed Control
- Embedded Systems Design

## Project Information

- **Course:** EEE 4706 – Microcontroller Based System Design Lab
- **Institution:** Islamic University of Technology (IUT)
- **Section:** B2
- **Group:** 05
- **Project Type:** Academic Group Project

## Contributors

- Mohd. Abdullah Abrar
- Md. Tousif Hasnat Mugdho
- Fabiha Anbar Orpa
- Tashfia Islam
- Mbinkar Salifu Mbinbony

---

*This project demonstrates the application of microcontroller programming, sensor interfacing, PWM-based motor control, and embedded system integration.*

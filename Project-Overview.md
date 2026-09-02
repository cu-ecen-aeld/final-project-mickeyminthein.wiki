## Overview
This project implements a home environment monitoring system using the BME680 environmental sensor. The system continuously measures temperature, pressure, humidity, and indoor air quality (IAQ) to help residents understand and verify the performance of their home HVAC or thermostat system.

The monitoring system updates these parameters in real time on a 7‑inch touch display, providing a clear and accessible dashboard for household environmental conditions.

The system consists of the following hardware components:

BME680 sensor module

Arduino Uno R3

Raspberry Pi 3 Model B

The BME680 connects to the Arduino Uno R3 using an SPI interface, where the Arduino continuously reads sensor data. The Arduino then sends the processed 
sensor values to the Raspberry Pi 3B through a USB serial connection. The Raspberry Pi receives the data, processes it, and displays the environmental information on the 7‑inch touch screen.

This architecture provides a simple, reliable, and safe communication path between the microcontroller and the embedded Linux system, while enabling a responsive and user‑friendly monitoring interface.

<img width="712" height="557" alt="SYSTEM-OVERVIEW" src="https://github.com/user-attachments/assets/82757923-fae7-43d7-815f-ea80fced672c" />

7‑inch touch screen display
## Target Build System
Yocto
## Hardware Platform
Raspberry Pi 3B
## Open Source Projects Used
Yocto
Qt
BME680 libraries
## Previous Discussed Content
char driver
## Source Code Organization
Yocto Repository will be hosted at[TBD]
## Team project members:
Min Min Thein
## Schedule Page
[Schedule Page]https://github.com/users/mickeyminthein/projects/6



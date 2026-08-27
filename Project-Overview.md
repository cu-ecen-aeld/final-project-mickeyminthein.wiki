## Overview
This project implements a home environment monitoring system using the BME680 environmental sensor. The system continuously measures temperature, pressure, humidity, and indoor air quality (IAQ) to help residents understand and verify the performance of their home HVAC or thermostat system.

The monitoring system updates these parameters in real time on a 7‑inch touch display, providing a clear and accessible dashboard for household environmental conditions.

The system consists of the following hardware components:

BME680 sensor module

Arduino Uno R3

Raspberry Pi 3 Model B

7‑inch touch screen display

The BME680 connects to the Arduino Uno R3 using an SPI interface, where the Arduino continuously reads sensor data. The Arduino then sends the processed 
sensor values to the Raspberry Pi 3B through a USB serial connection. The Raspberry Pi receives the data, processes it, and displays the environmental information on the 7‑inch touch screen.

This architecture provides a simple, reliable, and safe communication path between the microcontroller and the embedded Linux system, while enabling a responsive and user‑friendly monitoring interface.

<img width="571" height="637" alt="Screenshot 2026-08-26 233225" src="https://github.com/user-attachments/assets/9239dcb8-b7b7-4754-88aa-3079f7289fa3" />

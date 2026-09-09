## Overview
This project implements a home environment monitoring system using the BME680 environmental sensor to measure temperature, pressure, humidity, and indoor air quality (IAQ). The system provides residents with real‑time insight into their home’s environmental conditions, helping them verify and better understand the performance of their HVAC system. All sensor values are updated every second and displayed on a 7‑inch touch screen, offering a clear and intuitive dashboard for continuous monitoring.

The hardware architecture consists of a BME680 sensor, an Arduino Uno R3, and a Raspberry Pi 3B. The BME680 communicates with the Arduino via an SPI interface, where the Arduino continuously acquires and formats the sensor data. This data is then transmitted to the Raspberry Pi through a USB serial connection. The Raspberry Pi receives the incoming data stream, processes it, and presents the environmental information through a responsive Qt‑based graphical interface running on a custom Yocto‑built Linux image.

This design provides a simple, reliable, and safe communication pathway between the microcontroller and the embedded Linux system. By combining real‑time sensor acquisition, serial data handling, and a modern graphical interface, the system delivers a user‑friendly and efficient home environment monitoring solution.
## Goal
The goal of this project is to develop a complete embedded system that collects environmental data from a BME680 sensor, transfers it to a Raspberry Pi, and displays the readings on a Qt‑based graphical interface running on a custom Yocto‑built Linux image. A key objective is to implement a custom embedded Linux driver capable of reading and parsing serial data from the sensor, exposing the values cleanly to user space through a character device interface. The system will update the displayed temperature, humidity, pressure, and gas readings every second, demonstrating real‑time data flow from microcontroller firmware to kernel‑level processing and finally to a responsive Qt application. This project showcases end‑to‑end embedded development, including firmware design, kernel driver implementation, OS customization, and UI integration.

## Motivation
The motivation behind this project is to design a minimal, purpose‑built embedded Linux system using the Yocto Project. Instead of relying on a full desktop distribution, the goal is to build a lean operating system image that includes only the essential components required for a responsive graphical interface. By integrating Qt into this custom image, the system can present home environment data on a touch display with smooth, real‑time updates. This project demonstrates how a tailored Yocto build can support modern UI frameworks while remaining lightweight, efficient, and optimized for embedded hardware.

## Block Diagram
<img width="712" height="557" alt="SYSTEM-OVERVIEW" src="https://github.com/user-attachments/assets/82757923-fae7-43d7-815f-ea80fced672c" />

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
## New Content
I am going to implement the BME sensor data reading through serial communication.
I am going to build a custom yocto image which supports the GUI application using Qt library
## Source Code Organization
Yocto Repository will be hosted at(https://github.com/cu-ecen-aeld/final-project-mickeyminthein)
## Team project members:
Min Min Thein
## Schedule Page
[Schedule Page](https://github.com/users/mickeyminthein/projects/6)
## Student Video Demo
Student video demo will be host at[TBD]



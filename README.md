# Smart Thermostat System - CS 350

## Project Overview

This project involves the creation of a smart thermostat system based on a Raspberry Pi. This system monitors temperature data, shows information on an LCD screen, responds to user actions with buttons, and controls LEDs depending on the state of the thermostat.

The goal of this project was to design an embedded system that would be able to interact with hardware components while implementing software logic that would control the thermostat's actions.

## Hardware Components

- Raspberry Pi 4
- AHT20 Temperature and Humidity Sensor
- 16x2 LCD Display
- Red and Blue LEDs
- Push Buttons
- Breadboard and GPIO connections

## Features

- Three thermostat states:
  - Off
  - Heat
  - Cool
- Adjustable temperature set point
- LCD display showing time, temperature, and thermostat status
- LED indicators showing heating and cooling activities
- User interface using buttons

## Project Artifacts

- [7-1 Final Project - Thermostat.py - Joshua Kelly.py](7-1%20Final%20Project%20-%20Thermostat.py%20-%20Joshua%20Kelly.py) - Main thermostat application
- [7-1 Final Project - State Machine - Joshua Kelly.pdf](7-1%20Final%20Project%20-%20State%20Machine%20-%20Joshua%20Kelly.pdf) - State machine design
- [7-1 Final Project - Thermostat Lab - Joshua Kelly.docx](7-1%20Final%20Project%20-%20Thermostat%20Lab%20-%20Joshua%20Kelly.docx) - Thermostat lab report

# Project Reflection

## Project Summary

In this project, I implemented a smart thermostat system that is able to monitor temperature data, respond to user actions, and control hardware components based on the software states that I created. This project helped me solve the issue of designing an embedded system that can connect software logic with hardware components.

## What I Did Well

I think I was particularly successful in combining all hardware components into one working system. This project involved communication between the sensor, buttons, LEDs, and the LCD display, and I was able to properly implement each of these components while maintaining the system functionality.

## Areas for Improvement

An area where I could improve would be acquiring better knowledge about embedded debugging. Although I was able to fix any issues that occurred in the process of development, more knowledge about hardware debugging and communication would enable me to detect issues more efficiently.

## Tools and Resources

As a part of this project, I got experience with Raspberry Pi, GPIO programming, Python, Linux terminal commands, and hardware interfaces such as I2C and UART. This project provided me with tools that I can use for future embedded systems or software development projects.

## Transferable Skills

Transferable skills from this project are understanding system architecture, writing software that interacts with hardware, debugging, and designing maintainable code. These skills can be applied in future software engineering projects that may involve APIs, hardware interfaces, or other complex software systems.

## Maintainability, Readability, and Adaptability

By dividing the functionality into methods and using descriptive names, as well as implementing state machine design, I increased the maintainability of the project. Such an approach allows for easy modification and further extension of the system with new features.

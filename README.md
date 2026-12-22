# THE SMART CARE – Patient Emergency Alert System

## About the Project
SmartCare is an ESP32-based patient emergency alert system designed to help patients contact nurses during emergency situations.

## Problem Statement
Patients may find it difficult to call nurses during medical emergencies.

## Proposed Solution
SmartCare uses a push button, voice recognition module, and MAX30102 pulse sensor to detect emergencies and send wireless alerts to nurses.

## Features
- Emergency push button alert
- Voice-controlled emergency alert
- Continuous pulse monitoring
- Automatic low-pulse alert
- Wireless communication using ESP32
- Nurse-side buzzer notification
- OLED display for patient information

## Hardware Components
- ESP32 DevKit Board (2)
- MAX30102 Pulse Sensor
- Voice Recognition Module V202
- Microphone
- OLED Display (2)
- Push Button
- Red LED
- Green LED
- Active Buzzer
- Resistors
- Breadboard and Jumper Wires

## Software Requirements
- Arduino IDE
- ESP32 Board Package
- Embedded C/C++
- MAX30102 Library
- OLED Display Library

## Working Principle
1. Patient presses the emergency button or speaks a voice command.
2. Patient-side ESP32 detects the emergency.
3. MAX30102 monitors the patient's pulse.
4. ESP32 sends an emergency alert wirelessly.
5. Nurse-side ESP32 receives the alert.
6. Buzzer activates to notify the nurse.

## Applications
- Hospitals
- ICU
- Patient Monitoring Rooms
- Elderly Care Centres
- Home Healthcare

## Advantages
- Quick emergency communication
- Easy to use
- Wireless alert transmission
- Continuous pulse monitoring
- Faster nurse notification

## Future Scope
- Mobile application integration
- Cloud-based monitoring
- Multiple patient monitoring
- SMS notifications

## Project Domain
Healthcare & Assistive Technology

## Team Name
Neural Ninjas

## Team Members
1. Vishal M
2. Nivasri S
3. Devashree P
4. Harini A
5. Suruthika K

## Conclusion
SmartCare provides an easy and smart way for patients to communicate with nurses during emergency situations.

**Making Patient Care Smarter and Safer!**

# Smart Blind Stick for Visually Impaired

## Project Overview
The Smart Blind Stick is an embedded systems project designed to assist visually impaired people in detecting obstacles while walking. The system uses an ultrasonic sensor to measure the distance between the user and nearby objects. When an obstacle is detected within a certain range, a buzzer alerts the user.

## Components Used
- Arduino Uno
- HC-SR04 Ultrasonic Sensor
- Piezo Buzzer
- Jumper Wires

## Circuit Connections

### Ultrasonic Sensor
- VCC → 5V
- GND → GND
- TRIG → Pin 9
- ECHO → Pin 10

### Buzzer
- Positive (+) → Pin 8
- Negative (-) → GND

## Working Principle
1. The ultrasonic sensor sends ultrasonic waves.
2. The waves reflect back when they hit an obstacle.
3. Arduino calculates the distance using the echo signal.
4. If the obstacle is closer than 20 cm, the buzzer turns ON.
5. If the obstacle is farther than 20 cm, the buzzer remains OFF.

## Features
- Obstacle Detection
- Audio Alert System
- Easy to Build
- Low Cost
- Real-Time Monitoring

## Applications
- Assistance for visually impaired people
- Smart navigation systems
- Safety devices
- Educational embedded system projects

## Expected Output
- Buzzer turns ON when an obstacle is detected within 20 cm.
- Buzzer turns OFF when no obstacle is nearby.

## Learning Outcomes
- Arduino Programming
- Sensor Interfacing
- Embedded System Design
- Distance Measurement using Ultrasonic Sensors

## Conclusion
This project demonstrates how embedded systems can be used to develop socially beneficial assistive technology. The Smart Blind Stick improves safety and mobility for visually impaired individuals by providing obstacle detection and warning alerts.

## Author:Swapna Kapa
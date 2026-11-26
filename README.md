
📌 Project Overview

The Smart Cleaning Robot is an ESP32-based robotic system programmed in C++ using the Arduino framework. It is designed to perform both dry and wet floor cleaning using a brush mechanism and a water pump.

The robot uses an HC-SR04 ultrasonic sensor mounted on a servo motor. The servo motor rotates the sensor left and right to scan the surrounding area and detect obstacles. The ESP32 acts as the main controller and manages the robot's hardware components.

⚙️ Hardware Components Used

Component

Function

ESP32

Main controller of the robot

L298N Motor Driver

Controls the gear motors

Relay Module

Switches the water pump ON/OFF

Gear Motors

Provide movement to the robot

Water Pump Motor

Supplies water for wet cleaning

Cleaning Brush

Removes dust and dirt from the floor

Servo Motor

Rotates the ultrasonic sensor left and right

HC-SR04 Ultrasonic Sensor

Measures distance and detects obstacles

Chassis

Supports and holds all components

5 Batteries

Supplies power to the robot (3 for gear motors and 2 for the water pump)

🔄 Working Principle

The ESP32 controls the overall operation of the cleaning robot through C++ programming.

The L298N motor driver controls the gear motors, allowing the robot to move.

The cleaning brush performs dry cleaning by removing dust and dirt from the floor.

The HC-SR04 ultrasonic sensor measures the distance between the robot and nearby objects.

The servo motor rotates the ultrasonic sensor left and right to scan different directions for obstacles.

Based on the sensor readings, the ESP32 can execute the programmed obstacle-response mechanism.

For wet cleaning, the ESP32 controls a relay module to switch the water pump ON or OFF.

The water pump supplies water for wet floor cleaning.

🛠️ Technologies Used

Programming Language: C++

Development Framework: Arduino Framework

Microcontroller: ESP32

Robotics and Embedded Systems

Ultrasonic Sensor Integration

Servo Motor Control

Motor Driver and Relay Control

💻 Software and Programming

The robot is programmed in C++ using the Arduino framework. The program handles:

Gear motor movement.

Ultrasonic distance measurement.

Servo motor rotation for obstacle scanning.

Relay-based water pump control.

Coordinated operation of cleaning mechanisms.

🚀 Future Improvements

Automatic navigation and path planning.

Improved obstacle avoidance using sensor scanning.

Automatic water flow control.

Mobile application control using Wi-Fi.

Improved battery management and cleaning efficiency.


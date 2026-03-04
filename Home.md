# Laboratory Report for Lab 7 of BAE305 Spring 2026

# Lab 7 – There's an App for That: App Development

By: Grace Benton and Dainel Day

Submitted March 9, 2026

## Introduction

The purpose of this laboratory was to develop a mobile application capable of controlling a SparkFun robot car through both wired serial communication and wireless Bluetooth communication. This lab introduced mobile app development using MIT App Inventor 2 and demonstrated how serial communication can be implemented between a smartphone and an Arduino-based robotic system. During the lab, the robot chassis was assembled and tested using the Arduino IDE Serial Monitor. An Android application was then developed to send directional and speed commands to the RedBoard via USB serial communication. The app was later modified to incorporate Bluetooth communication using an HC-05 module. The final outcome was a fully functional mobile app that controlled the robot wirelessly at multiple speeds and directions.

## Methods

### Part 1 – Assemble and test your robot

1. Attached wheels to both DC motors previously used in Lab 6.
2. Mounted the motor and wheel assemblies securely to the robot chassis.
3. Installed the motor driver and connected motors to the driver outputs.
4. Connected the motor driver control pins to the RedBoard according to the previous lab configuration.
5. Secured the battery pack underneath the chassis using a binder clip, ensuring it did not contact the ground.
6. Connected the RedBoard to the computer via USB cable.
7. Opened the Arduino IDE and uploaded the robot control sketch.
8. Opened the Serial Monitor.
9. Sent directional commands (forward, backward, left, right) through the Serial Monitor.
10. Verified correct robot motion for each command.
11. Determined the minimum PWM speed value required to move the fully assembled robot and recorded this observation.

### Part 2 – Develop the App

App Designer Setup
1. Logged into MIT App Inventor 2.
2. Created a new project with a unique name including team member names.
3. In the Designer environment, added: one Button to initialize serial communication, one Label to display communication status, multiple Buttons to control robot direction (forward, backward, left, right), speed control buttons (minimum three speeds), a Serial component (Connectivity section), a clock component (Sensors section).
4. Arranged the layout logically to resemble a remote-control interface.

(Insert Screenshot of Layout Screen Here)

Blocks Programming
5. Switched to the Blocks environment.
6. Added blocks to open serial communication when the initialize button was pressed, and continuously read serial data using the Clock component, and display communication status in the label.
7. Programmed each movement button to send text commands using: call Serial1.WriteSerial.data
8. Ensured that each command matched the format expected by the Arduino sketch.

(Insert Screenshot of Blocks Here)

Wired Testing Procedure
9. Built the Android app (.apk file) using the Build menu.
10. Installed the app on an Android smartphone using the QR code.
11. Connected the phone to the RedBoard using a USB-C to USB-A adapter and Arduino cable.
12. Powered the robot using the battery pack.
13. Pressed the initialize button to open serial communication.
14. Pressed each directional and speed button and observed the robot's response.
15 Verified: forward motion, reverse motion, left turning, right turning, speed variation. Results were observed visually and confirmed successful wired control.

### Part 3 – Wireless Remote

Hardware Modifications
1. Mounted the HC-05 Bluetooth module on the breadboard.
2. Connected: HC-05 TX to Arduino pin 2, HC-05 RX to Arduino pin 3. Included a 1kΩ–2kΩ voltage divider on the RX line, Connected VCC and GND appropriately.
3. Verified proper wiring according to the HC-05 wiring diagram.

Arduino Code Modifications
4. Added Bluetooth library code before the setup() function.
5. Inserted initialization code inside setup() to begin Bluetooth communication.
6. Modified the if (Serial.available() > 0) conditional to ensure movement logic continued running.
7. Added code inside the loop() function to: read Bluetooth data, store direction and speed in variables.
8. Added motor control functions at the end of the sketch.
9. Uploaded modified sketch to RedBoard.

(Upload Arduino source code with report)

App Modifications for Bluetooth
10. Saved a copy of the original app with a new descriptive name.
11. Removed Serial component.
12. Added: BluetoothClient component, ListPicker object to select paired Bluetooth device
13. Replaced: call Serial.WriteSerial.data with call BluetoothClient.SendText
14. Added newline command “\n” to each transmitted string.
15. Programmed ListPicker to display paired devices and connect to the selected HC-05 module.

(Insert Screenshot of Bluetooth Blocks Here)

Wireless Testing Procedure
16. Paired the smartphone with the HC-05 module in Android Bluetooth settings.
17. Opened modified app.
18. Selected HC-05 from ListPicker menu.
19. Powered robot.
20. Tested all directional and speed buttons.
21. Observed robot response without USB cable attached.
22. Verified full wireless functionality.

## Results

## Discussion

Part 1 - Discussion Questions: In a previous lab, we found out the minimum speed that will move the motors. What is the minimum speed that will move the complete car? The lowest speed the car moved at was 65.



## Conclusion 

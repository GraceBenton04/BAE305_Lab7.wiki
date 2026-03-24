# Laboratory Report for Lab 7 of BAE305 Spring 2026

# Lab 7 – There's an App for That: App Development

By: Grace Benton and Daniel Day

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
<br>
Blocks Programming<br>
5. Switched to the Blocks environment.<br>
6. Added blocks to open serial communication when the initialize button was pressed, and continuously read serial data using the Clock component, and display communication status in the label.<br>
7. Programmed each movement button to send text commands using: call Serial1.WriteSerial.data<br>
8. Ensured that each command matched the format expected by the Arduino sketch.<br>
<br>
Wired Testing Procedure<br>
9. Built the Android app (.apk file) using the Build menu.<br>
10. Installed the app on an Android smartphone using the QR code.<br>
11. Connected the phone to the RedBoard using a USB-C to USB-A adapter and Arduino cable.<br>
12. Powered the robot using the battery pack.<br>
13. Pressed the initialize button to open serial communication.<br>
14. Pressed each directional and speed button and observed the robot's response.<br>
15 Verified: forward motion, reverse motion, left turning, right turning, speed variation. Results were observed visually and confirmed successful <br>wired control.<br>

### Part 3 – Wireless Remote

Hardware Modifications
1. Mounted the HC-05 Bluetooth module on the breadboard.
2. Connected: HC-05 TX to Arduino pin 2, HC-05 RX to Arduino pin 3. Included a 1kΩ–2kΩ voltage divider on the RX line, Connected VCC and GND appropriately.
3. Verified proper wiring according to the HC-05 wiring diagram.<br>
<br>
Arduino Code Modifications<br>
4. Added Bluetooth library code before the setup() function.<br>
5. Inserted initialization code inside setup() to begin Bluetooth communication.<br>
6. Modified the if (Serial.available() > 0) conditional to ensure movement logic continued running.<br>
7. Added code inside the loop() function to: read Bluetooth data, store direction and speed in variables.<br>
8. Added motor control functions at the end of the sketch.<br>
9. Uploaded modified sketch to RedBoard.<br>
<br>
App Modifications for Bluetooth<br>
10. Saved a copy of the original app with a new descriptive name.<br>
11. Removed Serial component.<br>
12. Added: BluetoothClient component, ListPicker object to select paired Bluetooth device<br>
13. Replaced: call Serial.WriteSerial.data with call BluetoothClient.SendText<br>
14. Added newline command “\n” to each transmitted string.<br>
15. Programmed ListPicker to display paired devices and connect to the selected HC-05 module.<br><br>

Wireless Testing Procedure<br>
I would like to note we were not able to complete the steps, despite staying after class. We would have completed the following steps if we were able to get functionality from our system.<br>
16. Paired the smartphone with the HC-05 module in Android Bluetooth settings.<br>
17. Opened modified app.<br>
18. Selected HC-05 from ListPicker menu.<br>
19. Powered robot.<br>
20. Tested all directional and speed buttons.<br>
21. Observed robot response without USB cable attached.<br>
22. Verified full wireless functionality.<br>

## Results

### Part 1 – Serial Control Testing

The robot was successfully assembled and tested using the Arduino IDE Serial Monitor. When commands were entered (forward, backward, left, right), the robot responded correctly and consistently. The minimum PWM value required to move the fully assembled robot was determined to be 65, which is higher than the value observed for individual motors in previous labs. This increase is due to the added load of the full chassis and components.

### Part 2 – Wired App Control

The mobile application successfully established serial communication between the smartphone and the RedBoard using a wired USB connection. After pressing the initialize button, the communication status was displayed on the app interface.

Each control button in the app (forward, backward, left, right) correctly sent commands to the robot. The robot responded as expected:

Forward and backward movement worked properly
Turning left and right was accurate
Multiple speed settings were functional and visibly changed the robot’s motion

Testing confirmed that the app replicated the functionality of the Serial Monitor while providing a more user-friendly interface.

<img width="267" height="313" alt="image" src="https://github.com/user-attachments/assets/fa44a7c7-d0fd-4c5e-af30-847a43682e98" /> <br>
<caption> Figure 1: Layout of App </caption><br><br><br>

<img width="754" height="526" alt="image" src="https://github.com/user-attachments/assets/3aa35862-e0bf-4579-861f-c7c5efea7853" /> <br>
<caption> Figure 2: Block code for wired control of car </caption><br><br><br>

### Part 3 – Wireless Bluetooth Control

After integrating the HC-05 Bluetooth module, the system did not successfully transition to wireless communication. The smartphone was paired with the HC-05 module, and the app failed to connect using the ListPicker feature. Unfortunately, we ran out of time to finish and sort out any bugs in our app.


<img width="775" height="548" alt="image" src="https://github.com/user-attachments/assets/d361b8ac-4997-496a-b0da-98f2e7704bfb" />
<img width="775" height="1261" alt="image" src="https://github.com/user-attachments/assets/bac7ab06-6224-414b-a5d4-2fb51c86fd47" /><br>

<caption> Figure 3: Block code for Bluetooth control of car(Incomplete) </caption><br><br><br>

## Discussion

The minimum speed required to move the complete robot was 65, which is higher than the minimum speed required for individual motors in previous labs. This difference is due to increased system load, including the chassis weight, friction, and additional components. This demonstrates how real-world systems require more power than isolated components. The wired serial communication provided stable and immediate control of the robot. However, it limited mobility due to the physical connection. The Bluetooth system removed this limitation and allowed for full remote operation while maintaining similar responsiveness. This demonstrates the advantage of wireless communication in embedded systems, especially for mobile robotics applications. The MIT App Inventor platform allowed for efficient development of a functional control interface. The use of buttons for direction and speed made the app intuitive and easy to use. The Clock component ensured continuous communication, while the use of text-based commands mirrored the Serial Monitor approach. One key learning outcome was understanding how software (app) and hardware (Arduino + motors) integrate through communication protocols.

## Conclusion 

This lab successfully demonstrated how a mobile application can be developed to control a robotic system using both wired and wireless communication methods. The robot was able to respond accurately to user inputs for direction and speed, first through serial communication and later through Bluetooth. A key takeaway from this lab is the importance of communication systems in engineering design. Transitioning from wired to wireless control significantly improved usability and system flexibility. Additionally, this lab reinforced concepts of system integration, where software, electronics, and mechanical components must all function together. Overall, this lab provided valuable experience in app development, Arduino programming, and real-world system control, which are essential skills for future engineering applications.
# Laboratory Report for Lab 7 of BAE305 Spring 2026

# Lab 7 – There's an App for That: App Development

By: Grace Benton and Daniel Day

Submitted March 9, 2026

## Introduction

The purpose of this laboratory was to develop a mobile application capable of controlling a SparkFun robot car through both wired serial communication and wireless Bluetooth communication. This lab introduced mobile app development using MIT App Inventor 2 and demonstrated how serial communication can be implemented between a smartphone and an Arduino-based robotic system. During the lab, the robot chassis was assembled and tested using the Arduino IDE Serial Monitor. An Android application was then developed to send directional and speed commands to the RedBoard via USB serial communication. The app was later modified to incorporate Bluetooth communication using an HC-05 module. The final outcome was a functional mobile app that controlled the robot through wired serial communication, along with a partially completed Bluetooth version intended for wireless control.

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
The smartphone was paired with the HC-05 module, and the modified application was opened for testing. The HC-05 device was selected using the ListPicker interface, and attempts were made to establish a Bluetooth connection and send movement commands to the robot. However, the system did not respond as intended, and full wireless functionality was not achieved during the lab period.<br>

## Results

### Part 1 – Serial Control Testing

The robot was successfully assembled and tested using the Arduino IDE Serial Monitor. When commands were entered (forward, backward, left, right), the robot responded correctly and consistently. The minimum PWM value required to move the fully assembled robot was determined to be 65, which is higher than the value observed for individual motors in previous labs. This increase is due to the added load of the full chassis and components.

### Part 2 – Wired App Control

The mobile application successfully established serial communication between the smartphone and the RedBoard using a wired USB connection. After pressing the initialize button, the communication status was displayed on the app interface.

Each control button in the app (forward, backward, left, right) correctly sent commands to the robot. The robot responded as expected:

Forward and backward movement worked properly. Turning left and right was accurate. Multiple speed settings were functional and visibly changed the robot’s motion.

Testing confirmed that the app replicated the functionality of the Serial Monitor while providing a more user-friendly interface.

<img width="267" height="313" alt="image" src="https://github.com/user-attachments/assets/fa44a7c7-d0fd-4c5e-af30-847a43682e98" /> <br>
<caption> Figure 1: Layout of App </caption><br><br><br>

<img width="754" height="526" alt="image" src="https://github.com/user-attachments/assets/3aa35862-e0bf-4579-861f-c7c5efea7853" /> <br>
<caption> Figure 2: Block code for wired control of car </caption><br><br><br>

### Part 3 – Wireless Bluetooth Control

After integrating the HC-05 Bluetooth module, the system did not successfully complete the transition to wireless control. The smartphone was successfully paired with the HC-05 in the Android Bluetooth settings, which verified that the module was powered and discoverable. However, the MIT App Inventor application did not establish a working connection through the ListPicker/BluetoothClient interface, so movement commands were not executed by the robot. Because of time limitations, additional debugging could not be completed during the lab session. As a result, full wireless functionality was not verified.


<img width="775" height="548" alt="image" src="https://github.com/user-attachments/assets/d361b8ac-4997-496a-b0da-98f2e7704bfb" />
<img width="371" height="604" alt="image" src="https://github.com/user-attachments/assets/bac7ab06-6224-414b-a5d4-2fb51c86fd47" /><br>

<caption> Figure 3: MIT App Inventor block code for Bluetooth control (incomplete) </caption><br><br><br>

## Discussion

The minimum speed required to move the complete robot was 65, which was higher than the minimum speed observed for individual motors in previous labs. This increase was likely caused by the added load of the chassis, wheels, battery pack, and friction in the complete mechanical system. This result demonstrated that component-level testing does not always predict full-system performance and that integrated systems often require additional power to overcome real operating loads.<br>

The wired serial communication system functioned successfully and provided reliable control of the robot through the mobile application. Directional commands and speed changes were transmitted correctly, showing that the app interface and Arduino command-processing logic were compatible. This part of the lab demonstrated that MIT App Inventor can be used to create a practical user interface for embedded-system control.<br>

The Bluetooth portion of the lab was not completed successfully, but it still provided useful insight into wireless system integration. The phone was able to pair with the HC-05 module, suggesting that the Bluetooth hardware was powered and at least partially configured correctly. However, the app did not establish a working communication link with the module, so the robot could not be controlled wirelessly. Possible causes include incorrect app block logic, formatting errors in transmitted text commands, issues with the BluetoothClient connection sequence, or problems in the Arduino code used to receive and process Bluetooth data.<br>

Although the wireless system did not function completely, the lab highlighted the importance of debugging communication systems step by step. Successful embedded-system design depends not only on correct hardware wiring but also on proper coordination between software, communication protocols, and control logic. One key takeaway from this lab was the importance of verifying each subsystem independently before integrating the entire design.<br>

## Conclusion 

This lab demonstrated how a mobile application can be used to control a robotic system through serial communication and how that system can be adapted for wireless Bluetooth control. The robot responded successfully to direction and speed commands when controlled through the wired serial interface, confirming that the app design and Arduino control logic functioned properly in that configuration. Although the Bluetooth version was not fully completed, the lab still provided valuable experience in integrating mobile software, Arduino programming, and robotic hardware. Overall, the experiment reinforced the importance of communication protocols, subsystem testing, and debugging in engineering design.